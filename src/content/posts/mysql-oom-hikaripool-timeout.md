---
title: "调度平台接口超时排查经过"
description: "一次从 HikariPool 连接超时追到 MySQL 容器被 OOMKill、再追到文件页缓存与内核参数的排查。隔了一夜换个时段复测，又翻出数据库连接泄漏这第二个问题。按时间线记下当时看到的证据，以及几度推翻自己的判断。"
pubDatetime: 2026-12-03T19:53:00+08:00
modDatetime: 2026-12-04T07:19:00+08:00
tags:
  - "MySQL"
  - "K8s"
  - "OOM"
  - "HikariPool"
  - "连接泄漏"
  - "排障"
---

17:13 左右接口开始超时。网关上 `/dispatch-center/vehicle/task/status` 的请求量没变，转给后端就卡住。我打开 mine-dispatch 的日志，里面反复刷 `HikariPool-1 - Connection is not available, request timed out after 30000ms`，堆栈落在 `VehicleMapper.selectList`。十分钟里两个正常副本一个报了 758 次，一个报了 2448 次。

我第一反应是去看数据库，不是改代码。两个副本一起报错，不像单实例抽风。`Connection is not available` 这句话本身挺滑头——连接泄漏、数据库变慢、数据库进程没了，都能报这个。我得先确认数据库还在不在。

排查范围是 master-01/02/03（10.10.10.51~53）、srs（10.10.10.54）和大屏（10.10.10.55），涉及 mine-prod、middlewares-system、logging-system 和 rook-ceph。

## 翻日志

`kubectl get pod mysql-0` 一拉出来，LASTSTATE 是 OOMKilled，restartCount 2，最近一次启动是 17:17:36。dmesg 里 17:16:17 那行写着 `ib_srv_lock_to invoked oom-killer`，紧接着 `Killed process 2187 (mysqld) anon-rss:8284600kB`。再往前翻，11 月 25 日 17:06:54 也杀过一次，进程号不同，数字差不多。

到这儿我基本认定是数据库被 OOM 杀了。重启那几十秒 JDBC 连接全断，Hikari 池里剩下的连接要么失效要么还没建好，请求拿不到连接就干等 30 秒。应用日志只是结果，不是原因。

同一时间 Ceph 也不健康：`HEALTH_ERR`，mon b/c 各剩 21% 空间，2 个 scrub errors，PG 1.a 和 1.18 inconsistent。它上面挂着 MySQL、Kafka、Redis、ES 的 PVC，肯定会让 IO 更难看。但 OOM 的调用栈指向的是内存申请，不是 IO 超时，所以我把 Ceph 归到“加剧”那一边，没顺着它查下去。

顺手还看到 mine-system 在 CrashLoopBackOff，重启 75/82 次。它跟这次不是一回事：数据库一断，它 30 秒内 HikariPool 起不来，liveness 探针 timeout 只有 5 秒，就被反复杀掉。另外还有两个 27 天前的 xxljob-clean 遗留 Error 任务，和几个长期累积重启的中间件 Pod。都记下了，没让它们岔开主线。

## 第一次判断

17:17:36 MySQL 被拉起来，我马上验了一下：health 返回 200，业务接口 200、0.029 秒。看着像好了。

当时我说得很朴素：limit 8Gi，buffer pool 4G，`max_connections` 600 但峰值才 86，内存打满了，要么加配额，要么降占用。想把 limit 提到 12~16Gi，同时把 buffer pool 降到 2~3G，给连接和临时表留点空间。

也想过把 Hikari 的 `connectionTimeout` 从 30 秒改成 5~10 秒，让失败快一点。转念一想，数据库不在了还是不在了，改这个只是让报错来得早一点，就放下了。

让我犹豫的是 master-01：48 核、62G 内存，已用 33G，节点 memory limit 超分 87%（55528Mi/64000Mi）。MySQL 的 limit 再往上抬，等于把锅甩给宿主机。我不太想这么收尾。

## 自愈那回事

还有一次我什么都没动，接口自己通了。后来才反应过来，那是 K8s 按 `restartPolicy: Always` 把 OOMKill 的容器重新拉起来了。重启清空内存，接口自然就通了。

17:33 再采样，mysql-0 的 cgroup 内存又回到 8.57G，limit 是 8Gi，99.8% 已经用掉，只剩十几 MB。其中 cache 5.95G，rss 2.52G。隔几分钟再采还是这个数。不是尖峰，是卡在那儿了。

看到 cache 5.95G 我才反应过来，自己一直盯着 OOM 日志里的 `anon-rss` 看，那行数字很容易把人带偏，好像内存全被进程自己吃了。cgroup 里的 cache 是文件页缓存，一样算在 8Gi 里面。所以 MySQL 不是泄漏，是读文件读出来的页缓存把额度占满了。

## 页缓存这条线

dmesg 里那串调用栈其实写得很清楚：`mem_cgroup_try_charge → add_to_page_cache_lru → iomap_readpages → xfs_filemap_fault → __do_page_fault`。这是在读 `.ibd` 文件缺页、申请页缓存时失败。我之前只看了 `oom-killer` 前半行，后面那串没细读，漏得挺亏的。

再看数据规模：`/opt/mysql/data` 88GB，`.ibd` 文件 2357 个，还有 136 个 `mine_ids_map_engine_xxx` 动态库，每个约 17MB、17 张表。buffer pool 只有 4G。数据比缓冲池大这么多，查询不停从磁盘搬页进来，页缓存就在 cgroup 里堆着，直到撞上 8Gi。

谁在搬？performance_schema 里 `weigh_record` 执行 1211 次，累计扫了 96,281,766 行，单次约 8 万行；`xxl_job_log` 的告警扫描执行 86 次，累计扫了 80,063,935 行，慢查询日志里实测 `Query_time 11.8s，Rows_examined 937423`。再加上 1 秒级的 FIX_RATE 任务和当天 3.1 万次失败重试，扫描和写入互相推。

至于两次都赶在 17 点附近，我查了定时快照（在凌晨 2 点）和 xxl-job 的 cron（没有 17 点的任务），都没对上。大概就是内存一直贴着上限，某个大查询刚好在那会儿多读了一点，越了过去。所谓 8 天间隔，回头看就是巧合。

## 又推翻一次

这时候我又翻回自己最早那句“buffer pool 4G 偏大”。查了一下，`Innodb_buffer_pool_reads` 94635，`Innodb_buffer_pool_read_requests` 2.57 亿，算下来命中率 99.96%，free pages 还有 61%。它干得好好的，降它只会让命中率掉、磁盘读变多。那句判断就这么作废了。

其实同一份数据存了两遍：InnoDB buffer pool 里一份，OS page cache 里还有一份。这才是问题。

再往下就不能只盯数据库了。页缓存为什么收不回去？`vm.swappiness` 宿主机是 0，cgroup 的 `memory.swappiness` 也跟着是 0。cgroup v1 下这个值会压着内核不去回收文件页，哪怕快到 limit 了也宁愿直接 OOM，不去动那 4.4G 的 active_file。本机 Swap 是 0，调到 10~30 不会引入换页，只是让内核肯把缓存丢掉。

`innodb_flush_method=fsync` 是另一处。buffered I/O，数据同时留在 buffer pool 和 page cache。改成 `O_DIRECT` 之后 InnoDB 绕过页缓存直接读写 `/dev/rbd0` 上的 XFS，容器里的 cache 应该能从 5.5G 掉到几百 MB。写性能得盯一下，`io_capacity` 现在是 200，偏低，可能要往上调。

THP 也开着。`/sys/kernel/mm/transparent_hugepage/enabled` 是 `[always]`，mysqld 的 `rss_huge` 有 1.38GB。关掉能省大约 1.3G，MySQL 本来也不建议开这个。

至于删数据，我算过：`dispatch_command` 4.6G 数据加 2.5G 索引，`dispatch_flow` 1.7G 加 2.5G，都是业务数据，不能随手删；136 个动态库加起来约 2.3G。清完也就几个 G，跟前面几件事不是一个量级。

## 隔了一夜，再看一遍

第二天早上 07:16 我又把同样的指标拉了一遍。想法很朴素：前一天所有判断都建立在下午那一次采样上，换个时段看，结论还站不站得住。

总量几乎没动。usage 还是 8.574G / 8Gi，99.8%，跟下午一模一样。但里面翻了个个儿：cache 从 5.95G 降到 3.17G，rss 从 2.52G 涨到 5.27G，active_file 从 4.9G 掉到 2.02G。

光看总量，我会说跟昨天一样、还是卡死在 limit 上。可这两组数字摆一起看，含义就变了。下午是页缓存撑着，早上是匿名内存撑着。我把“内存顶满”当成一件事，其实它是个恒态，里面一直在换人。

这先把我第三轮那句“调 swappiness 就能解决”打了个折。内核确实把页缓存收回去了，少了 2.8G，腾出来的空间立刻被 rss 吃掉，总量还是 8.574G。收回来的内存去了哪儿，得顺着 rss 查。

还有个变化：HikariPool 报错从 758 + 2448 次变成 0 + 0，接口 0.056 秒，`Threads_connected` 从 136（Max 137）涨到 353（Max 421）。Ceph 还是 `HEALTH_ERR`，那两个 inconsistent PG 挂了 14 小时没自愈。swappiness、THP、flush_method 我都还没动，跟昨天一样。

## 353 个连接

`Threads_connected` 353 这个数我盯了一会儿。前一天峰值才 86，现在翻倍还多，偏偏一次报错都没有——说明这些连接没在干活。

`show processlist` 里大多是 Sleep，最长的空闲了 7411 秒，两个小时。来源集中在几台机器上：192.168.33.44（mine-map-engine）一堆 4000~6500 秒的，192.168.44.182 和 .147 也是 4000~7000 秒，192.168.44.185（mine-dispatch）、192.168.44.150（mine-system）各一片 3500~7400 秒，还有 nacos 和前端那两台。

再看 `wait_timeout` 和 `interactive_timeout`，都是 28800 秒，8 小时。连接建了不关，服务端又肯等 8 小时，就一直挂在那儿。每个空闲连接要占 thread_stack 1M，加 THD 和缓冲，353 个堆起来 1G 多。这就是 rss 从 2.52G 涨到 5.27G 的地方，也是页缓存回收后空间被吃掉的去处。

我之前把“连接泄漏”排得很靠后，因为 HikariPool 报的是拿不到连接，不是连接太多。报的是短缺，我就没往多了想。现在才看清，短缺和堆积是同一件事的两面：池子里的连接被占着不放，新请求只能干等。

## “必然复发”说早了

前一天我在结论里写过“根因未消除，必然复发”。隔了 14 小时，MySQL 的 restartCount 还是 2，Uptime 13.9h，一次都没再 OOM。

这句话得改。OOM 要同时满足内存顶满和突发大分配。现在稳态是 8.574G，余量 16MB，但顶满不等于马上掉下去。下午那次是高扫描 SQL 集中灌页缓存，active_file 到 4.9G，某个突发分配触发缺页，越了线。早上负载轻，页缓存被回收到 3.17G，rss 虽然涨了但涨得平缓，没有那一下突发的申请。

我把它改口了：一直在悬崖边，什么时候掉下去，看有没有突发大查询。11-25 和 12-03 两次都赶在下午业务高峰，跟这个能对上。我原先说“必然”，是把条件具备当成了一定会发生。

## 整改顺序得重排

原来那套方案里压根没有连接治理这一项，补上，而且得排在前面。

`wait_timeout` 和 `interactive_timeout` 从 28800 改成 600，空闲连接 10 分钟自动断。应用侧去查 HikariCP 的 `maximumPoolSize` 是不是开太大、`minimumIdle` 是不是太高、连接有没有正确关闭。按 12 个业务 Pod 算，每个 Pod 10~20 个连接，总数控制在 150~250 以内。这样 rss 能从 5.27G 回落到 3~4G，直接腾出 1~2G。

做这一步之后 8Gi 大概率够用：buffer pool 4.19G，连接 1G，页缓存 2~3G，加起来正好。加 limit 从唯一兜底降成最后再评估，得连接治理完还顶不顶得住再说。

之前那几条还留着，只是分了个场景：swappiness 调到 10 和关 THP 都继续有效；O_DIRECT 在页缓存主导的时段收益明显，关 THP 对 rss 主导的时段更划算。高扫描 SQL 那条不能删——它是突发分配的触发源，连接治理做得再好，大查询一来还是能把页缓存灌满。Ceph 那两个 inconsistent PG 挂了 14 小时没自愈，得找窗口做 pg repair。

## 收尾

那两三个小时里我改过三次结论，隔了一夜又改了一次。前一天晚上我觉得自己把内存那条线理清了，早上才发现只看到了一半——总量没变，里面换了个主角。

下次再看到 `Connection is not available`，先问数据库还在不在，再数一下连接到底有多少。报错说“拿不到”的时候，也可能是连接堆着不放。至于把 `connectionTimeout` 调小这种事，还是别急。

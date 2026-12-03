---
title: "调度平台接口超时排查经过"
description: "一次从 HikariPool 连接超时追到 MySQL 容器被 OOMKill、再追到文件页缓存与内核参数的排查经过。按时间线记录当时看到的证据、做过的判断，以及几度推翻自己的过程。"
pubDatetime: 2026-12-03T19:53:00+08:00
modDatetime: 2026-12-03T20:33:00+08:00
tags:
  - "MySQL"
  - "K8s"
  - "OOM"
  - "HikariPool"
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

后来我发现，自己什么都没做，接口也恢复过一次。反应过来时才明白，那次就是 K8s 按 `restartPolicy: Always` 把容器重新拉起来了。重启清空内存，接口自然就通了。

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

## 收尾

17:17:36 之后业务一直正常，health 0.011~0.226 秒，接口 0.029 秒，`Threads_connected` 86 / 600。

那两三个小时里我改过三次结论。下次再看到 `Connection is not available`，我先问数据库还在不在，不会再去动连接池参数了。

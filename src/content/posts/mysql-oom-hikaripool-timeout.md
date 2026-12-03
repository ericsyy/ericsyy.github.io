---
title: "调度平台接口超时排查经过"
description: "一次从 HikariPool 连接超时追到 MySQL 容器被 OOMKill、再追到文件页缓存与内核参数的排查经过。按时间线记录当时看到的证据、做过的判断，以及几度推翻自己的过程。"
pubDatetime: 2026-12-03T19:53:00+08:00
modDatetime: 2026-12-03T20:08:00+08:00
tags:
  - "MySQL"
  - "K8s"
  - "OOM"
  - "HikariPool"
  - "排障"
---

17:13 左右，调度平台的接口开始报错。网关上 `/dispatch-center/vehicle/task/status` 的请求一直在进来，但转发到后端之后就卡住。我先看的是 mine-dispatch 的日志，里面反复出现 `HikariPool-1 - Connection is not available, request timed out after 30000ms`，堆栈落在 `VehicleMapper.selectList`。十分钟里，两个正常副本分别报了 758 次和 2448 次同样的错。

我第一反应不是去翻业务代码。因为两个副本同时报连接池超时，说明这不像某个实例自身的问题，更像是它们共同依赖的那个东西出了问题。对 Java 服务来说，`Connection is not available` 只说明“拿不到数据库连接”，它本身不区分是连接泄漏、数据库变慢，还是数据库进程已经不在了。所以我没急着改 Hikari 参数，而是先去看数据库还活着没有。

排查范围是 master-01/02/03（10.10.10.51~53）、srs（10.10.10.54）和大屏（10.10.10.55），涉及 mine-prod、middlewares-system、logging-system 和 rook-ceph 几个命名空间。

## 先看应用，再越过应用

我把 `kubectl get pod mysql-0` 拉出来时，LASTSTATE 已经是 OOMKilled，restartCount 是 2，最近一次启动时间是 17:17:36。dmesg 里对应着一行：`17:16:17 ib_srv_lock_to invoked oom-killer`，随后 `Memory cgroup out of memory: Killed process 2187 (mysqld) anon-rss:8284600kB`。再往前翻，11 月 25 日 17:06:54 也有过一次几乎一模一样的记录，被杀的是另一个 mysqld 进程。

证据链到这里已经闭合了：MySQL 被 cgroup 杀掉，重启的那几十秒里 JDBC 连接全部断开，Hikari 池里剩下的连接要么失效要么还没建好，请求拿不到连接就一直等到 30 秒超时。应用侧的报错是结果，不是原因。

同一时间我还看到 Ceph 处于 `HEALTH_ERR`：mon b/c 各剩 21% 空间，有 2 个 scrub errors，PG 1.a 和 1.18 inconsistent。Ceph 承载着 MySQL、Kafka、Redis、ES 的 PVC，我把它记成了加剧因素——存储抖动会放大 InnoDB 的锁等待，而 OOM 的触发点恰好是 `ib_srv_lock_to`。但我没有把它当成主因，因为 OOM 的调用栈最终指向的是内存申请，不是 IO 超时。这个区分后来证明是重要的。

顺手还看到 mine-system 在 CrashLoopBackOff，已经重启了 75/82 次。它和这次超时不是一回事：数据库不可用时，它启动 30 秒内 HikariPool 起不来，liveness 探针 timeout 只有 5 秒，于是被反复杀掉。还有两个 27 天前的 xxljob-clean 遗留 Error 任务，以及几个长期累积重启的中间件 Pod。这些我都记下了，但没让它们干扰主线。

## 第一次以为找到了答案

17:17:36 MySQL 被自动拉起后，我马上验了一下：`/actuator/health` 返回 200，业务接口也返回 200、0.029 秒。看起来恢复了。

当时我给出的结论很直接：memory limit 只有 8Gi，而 `innodb_buffer_pool_size` 配了 4G，`max_connections` 600，实际连接峰值才 86。于是我想了两件事——把 limit 提到 12~16Gi，同时把 buffer pool 降到 2~3G，给连接和临时表留空间。这个判断在当时的信息下是顺理成章的：内存打满了，不是加配额就是降占用。

我还想过把 Hikari 的 `connectionTimeout` 从 30 秒改成 5~10 秒，让故障发生时快速失败。但想了想，这只是让超时来得更快，数据库不在了还是不在了，它没有解决任何根因，所以先放下了。

真正让我对这个结论产生怀疑的，是 master-01 的内存状况：48 核、62G 内存，已用 33G，节点 memory limit 已经超分 87%（55528Mi/64000Mi）。把 MySQL 的 limit 再往上抬，只是把压力从容器转移给宿主机。我不太愿意把这个当成答案。

## 自愈是假象

后来你反馈说，什么都没做接口也自己恢复了。这句话让我回头重新看了一遍。

恢复不是因为问题消失，而是因为 K8s 的 `restartPolicy: Always` 把被 OOMKill 的容器重新拉了起来。重启清空了内存，接口自然就通了。但 17:33 再采样时，mysql-0 的 cgroup 内存又回到了 8.57G——limit 是 8Gi，99.8% 已经用掉，只剩约 16MB。其中 cache 5.95G，rss 2.52G。两次采样间隔几分钟都稳定在这个高位，说明这不是一个瞬时尖峰，而是一个稳态。

看到这组数字，我才发现自己前面盯着 `anon-rss` 看是有盲区的。OOM 日志里写的是 `anon-rss:8284600kB`，容易让人以为内存都被进程自己吃掉了；但 cgroup 的 `cache` 有 5.95G，那是文件页缓存。它们同样计入容器的内存限额。换句话说，MySQL 并不是“内存泄漏”，是它读文件产生的页缓存把限额撑爆了。

## 重新看内存：被忽略的页缓存

dmesg 里的调用栈其实早就写明白了：`mem_cgroup_try_charge → add_to_page_cache_lru → iomap_readpages → xfs_filemap_fault → __do_page_fault`。这是在读取 `.ibd` 数据文件发生缺页、申请页缓存时失败，不是常规意义上的堆内存增长。我之前只看了 `oom-killer` 那行，没细看括号里的路径，这是这次排查里最实在的一个失误。

再看数据规模：`/opt/mysql/data` 有 88GB，`.ibd` 文件 2357 个，还有 136 个 `mine_ids_map_engine_xxx` 动态库，每个约 17MB、17 张表。buffer pool 只有 4G。数据远大于缓冲池，查询不断地从磁盘把文件页读进来，页缓存就在 cgroup 里累积，直到撞上 8Gi。

那到底是谁在把这些页读进来的？performance_schema 的 digest 给了答案：`weigh_record` 被执行 1211 次，累计扫描 96,281,766 行，单次约 8 万行；`xxl_job_log` 的告警扫描执行 86 次，累计扫描 80,063,935 行，慢查询日志里实测 `Query_time 11.8s，Rows_examined 937423`。这两类大扫描就是持续往页缓存里灌数据的推手。再加上 1 秒级的 FIX_RATE 任务和当天 3.1 万次失败重试，写入和扫描互相放大。

至于为什么两次都在 17 点附近，我查了定时快照（在凌晨 2 点）和 xxl-job 的 cron（没有 17 点的任务），都排除了。现在想起来，这更像是内存长期贴着上限走，恰好在某个大查询触发缺页时越过了临界点。“间隔 8 天”只是表象，不是规律。

## 第二次推翻自己：buffer pool 不是问题

到这里我又回头看了一眼自己最早那个“降 buffer pool”的判断，发现它站不住。

我查了 `Innodb_buffer_pool_reads` 是 94635，`Innodb_buffer_pool_read_requests` 是 2.57 亿，算下来命中率 99.96%，free pages 还有 61%。也就是说，buffer pool 根本不是“太小导致大量读盘”，它工作得很好。真正的问题是同一份数据被缓存了两遍：InnoDB buffer pool 里一份，OS page cache 里还有一份。

既然如此，降 buffer pool 反而会降低命中率、增加磁盘 IO，方向是错的。我第一次给出的“4G 偏大，降到 2~3G”就这样作废了。唯一保留下来的前提是：如果先改成绕过页缓存的 IO 方式，再适度降低 buffer pool 才可能有意义——但那是另一套前提，不能混为一谈。

## 顺着页缓存继续往下挖

既然矛盾在“页缓存只增不减”，下一个问题自然就是：内核为什么没把它回收掉？

答案在 `vm.swappiness`。宿主机全局是 0，cgroup 的 `memory.swappiness` 也跟着是 0。在 cgroup v1 里这个值会抑制内核回收文件页，即使 cgroup 内存逼近 limit，也倾向于直接 OOM 而不是去回收那 4.4G 的 active_file。这不是 MySQL 的配置问题，是系统级设置不当。把 swappiness 调到 10~30，内核就会在紧张时主动丢掉可回收的文件缓存。本机 Swap 是 0，所以不用担心换页带来的副作用。

再往下看，是 `innodb_flush_method=fsync`。它意味着 InnoDB 走 buffered I/O，数据同时留在 buffer pool 和 OS page cache 里。改成 `O_DIRECT` 之后，InnoDB 绕过页缓存直接读写裸设备，容器里的 cache 应该能从 5.5G 降到几百 MB 级。底层是 `/dev/rbd0` 加 XFS，Ceph RBD 对 O_DIRECT 是兼容的，只是改完要观察写性能，当前 `io_capacity=200` 偏低，可能要往上调。

还有一处是 THP。`/sys/kernel/mm/transparent_hugepage/enabled` 是 `[always]`，mysqld 的 `rss_huge` 有 1.38GB。这部分内存被透明大页占着，会带来内存膨胀和分配延迟。MySQL 官方本来就不建议开 THP，关掉能省下大约 1.3G。

这三点加在一起，才让我觉得找到了不靠扩容的路子：先让内核愿意回收缓存，再别让数据库制造重复缓存，最后把透明大页关掉。SQL 那边的高扫描也要治，但那属于触发源，不是内存本身为什么收不回来。至于删历史数据，我算了一下，`dispatch_command` 4.6G 数据加 2.5G 索引，`dispatch_flow` 1.7G 加 2.5G，都是业务数据，不能随手删；136 个动态库加起来约 2.3G，最多也就释放几个 G，和前面几项不是一个量级。

## 收尾

业务在 17:17:36 之后就恢复了，Health check 0.011~0.226 秒，业务接口 0.029 秒，Threads_connected 86 / 600。但写下这些不是为了记住某条命令，也不是为了给这个现场留一份配置档案。

这次我几次把表象当成了根因：看到连接池超时，先怀疑应用；看到 OOM 日志里的 `anon-rss`，以为都是进程自己吃的；看到 buffer pool 4G，觉得它太大。每一次判断在当时都合理，但都只在某一层信息下成立。真正让我往前走一步的，不是换了工具，而是逼自己多问一句——我看到的是结果，还是原因？

换成任何一套系统，连接池超时都只是结果。真正该问的是：上游为什么断。写下这次经过，是希望下次再看到类似报错时，我能更早一点问出这个问题。

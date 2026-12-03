---
title: "调度平台接口超时排查经过"
description: "一次从 HikariPool 连接超时追到 MySQL 容器被 OOMKill、再追到文件页缓存与内核参数的排查经过。按时间线记录当时看到的证据、做过的判断，以及几度推翻自己的过程。"
pubDatetime: 2026-12-03T19:53:00+08:00
modDatetime: 2026-12-03T20:25:00+08:00
tags:
  - "MySQL"
  - "K8s"
  - "OOM"
  - "HikariPool"
  - "排障"
---

17:13 左右，调度平台的接口开始报错。网关上 `/dispatch-center/vehicle/task/status` 的请求还在进来，转给后端之后就卡住。我先看 mine-dispatch 的日志，里面反复刷 `HikariPool-1 - Connection is not available, request timed out after 30000ms`，堆栈落在 `VehicleMapper.selectList`。十分钟里两个正常副本分别报了 758 次和 2448 次。

我没先去翻业务代码。两个副本一起报连接池超时，不像某一个实例自己的毛病，八成是它们共同依赖的东西出事了。可 `Connection is not available` 这句话本身很含糊——连接泄漏、数据库变慢、数据库进程没了，都能报这个。所以先别急着改 Hikari，我去看数据库还在不在。

排查范围是 master-01/02/03（10.10.10.51~53）、srs（10.10.10.54）和大屏（10.10.10.55），涉及 mine-prod、middlewares-system、logging-system 和 rook-ceph 几个命名空间。

## 越过应用看数据库

`kubectl get pod mysql-0` 拉出来，LASTSTATE 已经是 OOMKilled，restartCount 2，最近一次启动 17:17:36。dmesg 里对得上：`17:16:17 ib_srv_lock_to invoked oom-killer`，紧接着 `Memory cgroup out of memory: Killed process 2187 (mysqld) anon-rss:8284600kB`。再往前翻，11 月 25 日 17:06:54 还有一次，几乎一模一样，只是进程号不同。

到这儿基本能说通了：MySQL 被 cgroup 杀掉，重启那几十秒 JDBC 连接全断，Hikari 池里剩下的要么失效要么还没建好，请求拿不到连接就一直等到 30 秒超时。应用侧那些报错只是结果。

同一时间 Ceph 也是 `HEALTH_ERR`：mon b/c 各剩 21% 空间，2 个 scrub errors，PG 1.a 和 1.18 inconsistent。Ceph 上挂着 MySQL、Kafka、Redis、ES 的 PVC。我把它算成加剧因素，没算主因——存储抖动确实会放大锁等待，OOM 的触发点也正好是 `ib_srv_lock_to`，但调用栈最后落在内存申请上，不是 IO 超时。

顺带还看到 mine-system 在 CrashLoopBackOff，重启了 75/82 次。那是另一回事：数据库挂的时候它 30 秒内 HikariPool 起不来，liveness 探针 timeout 只有 5 秒，就被反复杀。还有两个 27 天前的 xxljob-clean Error 任务，几个中间件 Pod 也累积重启了几十次。都先放一边。

## 第一次判断

17:17:36 MySQL 被拉起来，我马上验了一下，health 返回 200，业务接口 200、0.029 秒。看着是恢复了。

当时想得挺简单：memory limit 才 8Gi，`innodb_buffer_pool_size` 配了 4G，`max_connections` 600 而峰值只有 86。那就两条路，limit 提到 12~16Gi，buffer pool 降到 2~3G，给连接和临时表腾地方。那会儿就是这么想的，没觉得有什么问题。

Hikari 的 `connectionTimeout` 也动过念头，30 秒改 5~10 秒，故障时至少能快点失败。但想了想，数据库不在了还是不在了，改这个只是让报错来得更快，先搁着。

让我犹豫的是 master-01：48 核、62G 内存，已经用了 33G，节点 memory limit 超分 87%（55528Mi/64000Mi）。MySQL 的 limit 再往上抬，压力就从容器挪到宿主机了。这个账我算不过来。

## 其实没有自愈

你说你什么都没动，接口自己又通了。我盯着这句话看了几秒，第一反应是：不对。

哪有什么自愈，就是 `restartPolicy: Always` 把 OOMKill 的容器重新拉起来了。重启把内存清空，接口自然就通了。17:33 再采样，mysql-0 的 cgroup 又回到 8.57G——limit 8Gi，99.8% 用满，剩下约 16MB。其中 cache 5.95G，rss 2.52G。两次采样隔着几分钟，都卡在这个数上，不是尖峰，是常态。

我前面光盯着 OOM 日志里的 `anon-rss:8284600kB`，以为内存都是进程自己吃掉的。cgroup 里那 5.95G 的 cache 被我漏了。那是文件页缓存，一样占容器的内存额度。所以 MySQL 不是泄漏，是读文件读出来的页缓存把 8Gi 顶满了。

## 重新看那组内存数字

dmesg 的调用栈其实写得很清楚：`mem_cgroup_try_charge → add_to_page_cache_lru → iomap_readpages → xfs_filemap_fault → __do_page_fault`。这是在读 `.ibd` 文件时缺页、申请页缓存失败，不是常规的堆内存上涨。我之前只看 `oom-killer` 那一行，括号里的路径没细看，漏了。

再看数据规模：`/opt/mysql/data` 88GB，`.ibd` 文件 2357 个，另有 136 个 `mine_ids_map_engine_xxx` 动态库，每个约 17MB、17 张表。buffer pool 才 4G。数据比缓冲池大这么多，查询不断从磁盘读文件页，页缓存就在 cgroup 里一点点堆起来，最后撞到 8Gi。

后来翻 performance_schema 的 digest，看到两个吓人的数：`weigh_record` 执行了 1211 次，累计扫了 96,281,766 行，单次约 8 万行；`xxl_job_log` 的告警扫描执行 86 次，累计 80,063,935 行，慢查询日志里实测 `Query_time 11.8s，Rows_examined 937423`。就是这类大扫描一直在往页缓存里灌数据。加上 1 秒级的 FIX_RATE 任务和当天 3.1 万次失败重试，写和扫互相推。

17 点这个点我也对过。定时快照在凌晨 2 点，xxl-job cron 里也没有 17 点的任务。可能就是内存早就贴着上限了，赶巧被一个大查询顶过去。“间隔 8 天”看着像规律，其实凑巧。

## buffer pool 那一下

我又回头看了一眼自己最早说的“4G 偏大，降到 2~3G”，越看越不对。

`Innodb_buffer_pool_reads` 是 94635，`Innodb_buffer_pool_read_requests` 是 2.57 亿，算下来命中率 99.96%，free pages 还有 61%。buffer pool 干得好好的，降它干嘛。麻烦在于同一份数据存了两遍：InnoDB buffer pool 里一份，OS page cache 里还有一份。

所以那句“降到 2~3G”我收回。O_DIRECT 之后再谈降 buffer pool，是另一回事，别混在一起。

## 页缓存为什么没被回收

那就得问：内核为什么不回收这些文件页？

`vm.swappiness` 是 0，cgroup 的 `memory.swappiness` 也跟着是 0。cgroup v1 下这个值会压着内核不去回收文件页，哪怕 cgroup 内存快到 limit 了，也宁可直接 OOM，不去动那 4.4G 的 active_file。这是系统级设置的问题，跟 MySQL 没关系。调到 10~30，内核紧张时就会把可回收的文件缓存丢掉。本机 Swap 是 0，不用怕换页副作用。

还有 `innodb_flush_method=fsync`，走的是 buffered I/O，数据同时留在 buffer pool 和 OS page cache 里。改成 `O_DIRECT`，InnoDB 绕过页缓存直接读写裸设备，容器里的 cache 应该能从 5.5G 掉到几百 MB 级。底层是 `/dev/rbd0` 加 XFS，Ceph RBD 对 O_DIRECT 兼容，改完盯一下写性能，现在 `io_capacity=200` 偏低，可能得往上调。

THP 也开着，`/sys/kernel/mm/transparent_hugepage/enabled` 是 `[always]`，mysqld 的 `rss_huge` 有 1.38GB。这部分被透明大页占着，会带来内存膨胀和分配延迟。MySQL 官方本来就不建议开，关掉能省大约 1.3G。

折腾到这儿，才算看到不用加内存的路：让内核肯回收缓存，别让数据库再造一份重复缓存，再把透明大页关掉。SQL 那几个大扫描也得治，但那是触发源，跟“缓存为什么收不回来”是两件事。删数据我算过，`dispatch_command` 4.6G 数据加 2.5G 索引，`dispatch_flow` 1.7G 加 2.5G，都是业务数据，不能说删就删；136 个动态库加起来约 2.3G，也就释放几个 G，跟前面几项比不值一提。

## 最后

业务在 17:17:36 之后就恢复了，health 0.011~0.226 秒，业务接口 0.029 秒，Threads_connected 86 / 600。

这次前后二十来分钟，卡住我的不是命令不会敲，是我太早相信自己找对了。连接池超时，我先怪应用；OOM 日志里写着 anon-rss，我就当内存都是进程吃的；buffer pool 4G，我嫌它大。三个判断我都认过，又一个个推翻。

下次再碰上类似的，我多半还是会先翻应用日志。但会多瞄一眼：数据库进程还在不在。

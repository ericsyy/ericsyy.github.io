---
title: "MySQL OOM 导致 HikariPool 连接超时：调度接口 30 秒超时排查全记录（页缓存 / swappiness / O_DIRECT）"
description: "K8s 中 mysql-0 被 OOMKill 引发 mine-dispatch HikariPool 连接耗尽、接口 30s 超时。从 cgroup 页缓存、swappiness=0、THP、O_DIRECT 到大表扫描的三轮排查与修正链。"
pubDatetime: 2026-12-03T19:53:00+08:00
tags:
  - "MySQL"
  - "OOM"
  - "HikariPool"
  - "K8s"
  - "页缓存"
  - "Ceph"
  - "排障"
---

> 排查时间：2026-12-03 17:13~17:33（GMT+8）
> 排查范围：master-01/02/03（10.10.10.51~53）、srs（10.10.10.54）、大屏（10.10.10.55）
> 涉及业务：mine-prod（调度平台）、middlewares-system（中间件）、logging-system（ELK）、rook-ceph（分布式存储）

## 0. 一页速查

| 现象 | 先查什么 | 怎么处理 |
| --- | --- | --- |
| 接口 30s 超时，报 `Connection is not available` | `kubectl logs` 看 mine-dispatch；`kubectl get pod mysql-0` 看 LASTSTATE | 确认 MySQL 是否 OOMKilled 重启；临时把 Hikari `connectionTimeout` 降到 5~10s 快速失败 |
| `Memory cgroup out of memory: Killed process mysqld` | `dmesg -T \| tail`、`mysql-0` 的 cgroup `memory.usage_in_bytes` / `cache` / `rss` | 区分是匿名内存还是文件页缓存膨胀；本例是 page cache 5.95G + rss 2.52G 打满 8Gi |
| 内存自动恢复、接口自愈 | `restartCount`、启动时间 | 是 K8s `restartPolicy: Always` 自动拉起，不是问题消失，15 分钟内内存会回到高位 |
| 页缓存只增不减 | `vm.swappiness`、cgroup `memory.swappiness` | 宿主机 swappiness 0 → 10~30，让内核回收文件页 |
| 同一份数据缓存两遍 | `innodb_flush_method`、`innodb_buffer_pool_size` | `fsync` → `O_DIRECT`，绕过 OS page cache |
| 内存被透明大页吃掉 | `/sys/kernel/mm/transparent_hugepage/enabled`、`rss_huge` | 关闭 THP（`never`），本例约 1.38G |
| 页缓存被大查询灌满 | `performance_schema` digest、慢查询日志 | 改 `LIKE` 为范围比较、补索引、xxl_job_log 降频/清理 |
| Ceph `HEALTH_ERR` 加剧 IO 抖动 | `ceph status`、`ceph pg` | 处理 mon 空间、修复 inconsistent PG、安排深度 scrub |

```mermaid
flowchart TD
    A[大表扫描 / 全表扫描] --> B[.ibd 文件页大量读入 cgroup page cache]
    B --> C[mysql-0 cgroup 8Gi 内存打满]
    C --> D[memory cgroup OOMKill mysqld]
    D --> E[JDBC 连接全部断开]
    E --> F[HikariPool 无可用连接, 等待 30s]
    F --> G[调度接口 /dispatch-center/vehicle/task/status 超时]
    D --> H[K8s restartPolicy Always 自动拉起]
    H --> I[接口自愈, 但内存 15 分钟回到 8.57G]
    J[Ceph HEALTH_ERR / iowait 29.3%] --> C
```

## 1. 结论摘要（最终版）

**接口超时的直接原因**：调度服务 mine-dispatch 的数据库连接池（HikariPool）耗尽，获取连接等待 30 秒后超时，报 `Connection is not available, request timed out after 30000ms`。10 分钟内两个正常副本分别报错 758 次和 2448 次。

**根本原因**：MySQL 容器（mysql-0）内存溢出被 OOMKill 反复杀死重启。

- 12-03 17:16:17：`Memory cgroup out of memory: Killed process 2187 (mysqld) anon-rss:8284600kB`，触发点 `ib_srv_lock_to`，内存打满 8Gi limit。
- 历史同样故障：11-25 17:06:54 也 OOMKill 一次。mysql-0 当前 restartCount=2。
- MySQL 重启瞬间所有 JDBC 连接断开 → 连接池拿不到连接 → 所有调度接口超时。

**当前状态**：MySQL 已于 17:17:36 重启恢复，接口实测 HTTP 200 / 0.029s，业务已恢复。但根因未消除，**问题必然复发**。

## 2. 完整故障链（证据）

### 2.1 应用层 —— 连接池耗尽

- mine-dispatch 日志堆栈：
  `HikariPool-1 - Connection is not available, request timed out after 30000ms`
  `CannotGetJdbcConnectionException` @ `VehicleMapper.selectList`
- 网关日志持续收到 `/dispatch-center/vehicle/task/status` 请求，转发后卡在后端。

### 2.2 数据库层 —— MySQL OOMKill（核心根因）

- `kubectl get pod mysql-0`：LASTSTATE = **OOMKilled**，restartCount = 2，最近启动 2026-12-03T09:17:36Z（即 17:17:36 北京时间）。
- dmesg 证据：

```text
[四 12月 3 17:16:17] ib_srv_lock_to invoked oom-killer ... oom_score_adj=873
Memory cgroup out of memory: Killed process 2187 (mysqld) total-vm:30599948kB, anon-rss:8284600kB
[三 11月25 17:06:54] 同样记录，Killed process 17670 (mysqld) anon-rss:8300272kB
```

- 内存配置：`innodb_buffer_pool_size=4G`、`max_connections=600`、memory limit **8Gi**、oom_score_adj=873（极易被选中杀死）。
- 重启期间 socket 消失：`Can't connect to local MySQL server through socket '/var/lib/mysql/mysqld.sock'`。

### 2.3 系统层 —— 内存超分与 IO 抖动

- master-01：48 核，内存 62G（已用 33G），节点 memory limit 已超分 **87%**（55528Mi/64000Mi）。
- 观测到 iowait 峰值 **29.3%**（`%wa`），周期性磁盘 IO 压力峰值。
- master-02 内存 43G/62G、master-03 内存 44G/62G，均偏紧。

### 2.4 存储层 —— Ceph 集群 HEALTH_ERR（加剧因素）

```text
health: HEALTH_ERR
  mons b,c are low on available space (各剩 21%)
  2 scrub errors
  Possible data damage: 2 pgs inconsistent (pg 1.a、1.18)
```

Ceph 承载 MySQL/Kafka/Redis/ES 等 PVC，存储层异常放大了数据库写入延迟与 InnoDB 锁等待（OOM 触发点正是 `ib_srv_lock_to`）。

## 3. 第一轮判断：扩容 + 降 buffer pool + 修 Ceph（后来部分作废）

> 这一轮是当时的现场结论，保留是为了看清判断是怎么一步步被推翻的。带【作废】标记的最终结论见第 7 节。

### 3.1 紧急止血（当时方案）

1. **解除 MySQL 内存 OOM 风险**（二选一或组合）：
   - 提高 memory limit：8Gi → **12~16Gi**（需先确认节点内存余量，master-01 已超分 87%，建议同时评估迁移或扩容）。
   - 降低内存占用：`innodb_buffer_pool_size` 4G → **2~3G**（当时判断“当前实际 buffer 数据仅 927MB，4G 明显偏大”）；`max_connections` 600 → **200~300**（实测峰值仅 86）。
   - 原则：buffer pool 设为容器 limit 的 50%~60%，预留连接与临时表内存。

```bash
kubectl -n middlewares-system edit deploy mysql-0   # 或对应 statefulset
# 修改 resources.limits.memory，以及 my.cnf 中 innodb_buffer_pool_size / max_connections
```

2. **降低 mysqld 被 OOM 选中的概率**：调低 oom_score_adj（容器内设为 -500 左右，需平台支持），让 DB 在内存紧张时优先保住。
3. **清理/重建异常 Pod**：

```bash
kubectl -n mine-prod delete pod mine-dispatch-86c5b5f76-hlwhv
kubectl -n mine-prod delete pod -l app=mine-system        # 待 DB 稳定后观察是否自行恢复
kubectl -n mine-prod delete pod -l job-name=xxljob-clean   # 清理遗留 Error 任务
```

4. **连接池快速失败 + 保活**：将 Hikari `connectionTimeout` 从 30s 调到 **5~10s**，并开启 `keepaliveTime` / `connectionTestQuery`，避免 DB 重启后连接僵死拖垮整个接口（快速失败优于长时间挂起）。

### 3.2 根因修复（短期，1~3 天）

1. **修复 Ceph HEALTH_ERR**：
   - mon b/c 空间 21%：清理 mon 目录历史日志/归档，或扩容 mon 所在磁盘。
   - 修复不一致 PG（先确认无重要数据损坏、做好备份）：

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph pg repair 1.a
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph pg repair 1.18
```

   - 安排深度 scrub 消除 scrub errors。

2. **治理慢查询与锁竞争**：开启 MySQL 慢查询日志，重点排查 `VehicleMapper.selectList` 等高频查询，补齐索引；`ib_srv_lock_to` 表明存在长事务/锁等待，需定位具体 SQL。
3. **修正 mine-system 探针**：`initialDelaySeconds` 30 → **60~90s**，避免 DB 慢启动或重启时被探针误杀形成 CrashLoopBackOff。
4. **均衡节点负载**：master-01 内存 limit 超分 87%，梳理 requests/limits，将部分工作负载迁移至余量较多的节点。

### 3.3 长期加固（1~2 周）

1. MySQL 高可用（主从/InnoDB Cluster），消除单点重启导致的全局接口超时。
2. 网关层引入熔断降级（Sentinel / Resilience4j），DB 异常时快速降级返回，而非 30s 挂起。
3. 完善监控告警：MySQL OOM/内存水位、HikariPool 活跃连接数、Ceph health、节点 iowait、Pod CrashLoopBackOff。
4. 建立 Ceph 容量巡检与 PG 一致性例行检查。
5. 定期清理 xxl-job 日志、ES 历史索引，释放存储。

## 4. 第二轮深挖：为什么会自动恢复 / 真正根因

> 用户反馈未做任何操作接口即自行恢复。经二次深挖，“自愈”是 K8s 把 OOMKill 的容器按 `restartPolicy: Always` 自动拉起所致（重启清空内存后接口恢复），并非问题消失。

### 4.1 直接根因：MySQL 容器内“页缓存”撑爆 8Gi 内存限额

OOM 调用栈证据（dmesg）：

```text
ib_srv_lock_to invoked oom-killer ... oom_score_adj=873
  → mem_cgroup_try_charge → add_to_page_cache_lru
  → iomap_readpages → xfs_filemap_fault → __do_page_fault
```

即 MySQL 线程**读取 .ibd 数据文件发生缺页、申请页缓存时，cgroup 内存不足被 OOMKill**——不是传统意义的“内存泄漏”，而是文件页缓存计入容器内存限额导致。

mysql-0 的 cgroup v1 内存实测（重启后 15 分钟，17:33 采样）：

```text
limit:      8589934592  (8Gi)
usage:      8574029824  (8.57GB —— 已用到 99.8%，仅剩约 16MB)
max_usage:  8574791680
cache:      5949509632  (5.95GB —— 文件页缓存!)
rss:        2519183360  (2.52GB —— 含 4G buffer pool)
active_file:约 4.9GB
```

**cache(5.95G) + rss(2.52G) ≈ 8.5G，正好卡死在 8Gi limit 上。** 两次采样间隔数分钟内存稳定在 8.57G 高位，说明已到稳态、随时可能再次 OOM。

### 4.2 为何页缓存这么大：88GB 数据 + 2357 个表空间 + 4G buffer pool 严重不匹配

```text
/opt/mysql/data  = 88GB
.ibd 文件数量    = 2357 个
动态库数量       = 136 个 mine_ids_map_engine_xxx（每个约 17MB / 17 张表）
innodb_buffer_pool_size = 4G
```

数据远大于 buffer pool → 查询频繁从磁盘读入 .ibd 文件页 → 页缓存在 cgroup 内累积 → 触顶 OOM。

### 4.3 触发 OOM 的元凶 SQL：两个灾难级全表扫描（performance_schema digest 实证）

```text
SELECT ... FROM weigh_record(过磅记录)
  执行 1211 次，累计扫描 96,281,766 行(约9600万)，单次约 8 万行

SELECT id FROM xxl_job_log WHERE ... (xxl-job 告警扫描)
  执行 86 次，累计扫描 80,063,935 行，单次 593ms、扫描 93 万行
  （慢查询日志实测：Query_time 11.8s，Rows_examined 937423）
```

另有 1 秒级高频定时任务持续写 xxl_job_log（今日 handle_code=0 失败 31111 次），放大扫描与写入压力。这两类大扫描正是把磁盘页不断灌入页缓存、撑爆内存的直接推手。

### 4.4 关于“为何总在 17 点 / 间隔 8 天”的说明

已排除定时快照（凌晨 2 点）、xxl-job cron（无 17 点任务）。两次 OOM 时间（11-25 17:06、12-03 17:16）更可能是**内存增长到临界点后，恰逢某个大查询触发缺页**所致，属“量变到质变”的随机触发点，非固定定时任务。关键是内存长期贴着 8Gi 上限运行，任何一次大表扫描都可能成为压垮点。

### 4.5 当时给出的整改（后来被第三轮修正）

1. **【立即】给页缓存留出空间**：将 mysql-0 memory limit 从 8Gi 提升到 **16Gi**（request 同步）——因为 5.95G 是文件页缓存，属正常且有益的内存使用，不是泄漏。
2. **【立即】抑制大表扫描**：为 `weigh_record` 和 `xxl_job_log` 补索引 / 限制查询范围 / 分页，消除单次扫描 8~90 万行的全表扫描；清理或归档历史数据。
3. **【短期】收敛 buffer pool 与数据量**：88GB 数据配 4G buffer pool 严重不足，若内存加到 16Gi，可将 buffer pool 提到 8~10G 提升命中率、反降磁盘读；同时清理 136 个动态库中的历史库。
4. **【短期】降低高频任务写入**：xxl-job 多个 FIX_RATE=1s 任务 + 今日 3.1 万次失败重试，评估降频并修复失败原因。
5. **【验证】重启只是临时止血**：K8s 自动拉起后内存 15 分钟内即回到 8.57G 高位，不整改必然复发。

## 5. 第三轮深挖：不靠“加内存”的治本方案

> 用户指出：提升 memory limit 只是把压力转移给宿主机，非根本解决。此轮从“页缓存为何不可回收”和“能否不让页缓存产生”两个角度深挖，找到三个不依赖扩容的治本手段。

### 5.1 关键发现：文件页缓存“只增不减”的真正原因是 swappiness=0

实测：

```text
宿主机全局 vm.swappiness   = 0
cgroup memory.swappiness   = 0   （跟随宿主机，来自系统级设置）
mysql cgroup: cache 5.51G, rss 2.94G, active_file 4.43G, inactive_file 1.09G
```

cgroup v1 中 swappiness=0 会抑制内核回收 page cache（文件页），即使 cgroup 内存逼近 limit 也倾向于直接 OOM，而不是回收那 4.4G 的 active_file。这是配置不当，不是 MySQL 的问题。

**治本方案 A（推荐，零扩容、零业务改动）**：将宿主机 `vm.swappiness` 从 0 调到 10~30（或 mysql 对应 cgroup swappiness），让内核在内存紧张时主动回收文件页缓存。

```bash
sysctl -w vm.swappiness=10       # 三台 master 均需设置
echo 'vm.swappiness = 10' >> /etc/sysctl.conf
# cgroup v1 需单独设置（若内核支持）:
# echo 10 > /sys/fs/cgroup/memory/kubepods.slice/.../memory.swappiness
```

风险：极低。注意此值也影响 swap 倾向，但本机 Swap=0，无副作用；只是让内核更愿意丢掉可回收的文件缓存。这一项就可能单独消除 OOM。

### 5.2 关键发现：innodb_flush_method=fsync 导致“双重缓存”

```text
innodb_flush_method = fsync   （buffered I/O）
数据同时驻留：InnoDB buffer pool 4G + OS page cache 5.5G = 同一份数据缓存两遍
```

**治本方案 B（推荐，零扩容，需重启 MySQL 一次）**：改为 `O_DIRECT`：

```ini
# /etc/mysql/conf.d/mysql.cnf
innodb_flush_method = O_DIRECT
```

效果：InnoDB 绕过 OS page cache 直接读写裸设备，page cache 不再随查询膨胀，容器内 cache 从 5.5G 降到几百 MB 级。这是数据库场景标准最佳实践，直接消除“双重缓存”这个根本原因。

注意：底层是 `/dev/rbd0` + XFS（Ceph RBD），O_DIRECT 完全兼容；改后需观察写性能（io_capacity=200 偏低，可视情况提到 500~1000）。

### 5.3 关键发现：THP 透明大页全局开启

```text
/sys/kernel/mm/transparent_hugepage/enabled = [always] madvise never
mysqld rss_huge = 1.38GB （1.38G 内存被透明大页占用）
```

MySQL 官方明确建议关闭 THP（会导致内存膨胀和分配延迟）。

**治本方案 C（宿主机级，需重启相关服务生效）**：

```bash
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo never > /sys/kernel/mm/transparent_hugepage/defrag
```

收益：减少约 1.3G 内存占用与分配抖动。

### 5.4 触发源治理（无需扩容，需改 SQL/配置）

performance_schema 实测的高扫描查询（这些把磁盘页源源不断灌入 page cache）：

```text
xxl_job_log 告警扫描：688 次，累计扫描 6.41 亿行（单次约 93 万行）
weigh_record：WHERE record_time LIKE ? 对时间字段做字符串匹配 → 必然全表扫描，6656 次扫描 5.29 亿行
excavator_history：7298 次扫描 2.72 亿行
```

- 修 `record_time LIKE ?` 为时间范围比较（`>= AND <`），并为 `record_time`、`excavator_id+event_time` 建索引。
- `xxl_job_log` 只保留 24h（93 万行 / 932MB），告警扫描加索引或降低扫描频率。
- 1 秒级 FIX_RATE 任务过多（今日失败 3.1 万次），评估降频。

### 5.5 数据可清理量评估（有限，非主要矛盾）

- 最大表 `dispatch_command` 4.6G 数据 + 2.5G 索引（2618 万行）、`dispatch_flow` 1.7G + 2.5G（2620 万行）——这两张表占数据大头，但属于业务数据，需业务确认归档策略，不可直接删。
- 136 个 `mine_ids_map_engine_xxx` 历史动态库（约 2.3G），可按日期清理旧库。
- 结论：靠删数据最多释放几个 G，不如方案 A/B/C 直接。

### 5.6 缓冲池命中率实测：推翻“buffer pool 太小导致大量读盘”

```text
Innodb_buffer_pool_reads   = 94635
Innodb_buffer_pool_read_requests = 2.57 亿
命中率 ≈ 99.96%，free pages 61%
```

所以“buffer pool 4G 太小导致大量读盘”的判断**不成立**。真正矛盾是缓存重复与不可回收，不是 buffer pool 容量。

## 6. 修正与作废清单

| 早期结论 | 最终判定 | 原因 |
| --- | --- | --- |
| 降 `innodb_buffer_pool_size` 4G → 2~3G | **作废**（仅作为 O_DIRECT 之后的组合手段） | 会降低命中率、增加磁盘 IO；命中率实测 99.96%，不是瓶颈 |
| “buffer pool 4G 太小导致大量读盘” | **作废** | 实测命中率 99.96%、free pages 61% |
| “接口自己恢复了，问题消失” | **作废** | 是 K8s `restartPolicy: Always` 拉起，15 分钟内内存回到 8.57G |
| 提 memory limit 8Gi → 16Gi | **降级为兜底** | 治标不治本，压力转移给宿主机；先做 swappiness / O_DIRECT / THP |
| 优先清理历史数据 | **非主要矛盾** | 最多释放几个 G，不如方案 A/B/C 直接 |
| `innodb_flush_method=O_DIRECT` | **保留，强烈推荐** | 直接消除“双重缓存”这一根本原因 |

## 7. 推荐执行顺序（当前最终版）

1. **立即、零风险**：方案 A（`vm.swappiness` 0→10）+ 方案 C（关闭 THP）——宿主机层面，不改应用。
2. **窗口期重启一次 MySQL**：方案 B（`innodb_flush_method=O_DIRECT`）——最直接的治本，消除双重缓存。
3. **随后**：治理四条高扫描 SQL（改 `LIKE`、补索引、降频）。
4. **最后评估**：若做完 1~3 内存仍频繁触顶，再考虑把 limit 从 8Gi 适度上调（此时属于兜底而非主方案），或降低 buffer pool 到 2~3G（在 O_DIRECT 下减少匿名内存，与方案 B 配合而非替代）。

## 8. 其他发现的异常（非本次超时主因，建议一并处理）

| 异常项 | 状态 | 说明 |
| --- | --- | --- |
| mine-system（2 副本） | CrashLoopBackOff，重启 75/82 次 | DB 不可用时启动 30s 内 HikariPool 未就绪，liveness 探针（initialDelay 30s / timeout 5s）失败被反复杀死；nacos 中 system-manage 实例为空 |
| mine-dispatch-...-hlwhv | ContainerStatusUnknown，Exit 137 | 被驱逐/OOM 迹象，建议清理重建 |
| xxljob-clean（2 个） | Error | 27 天前的遗留失败任务 |
| wicri-redis-ha server/haproxy | Init:Error（历史） | 当前 3/3 Running，日志为正常 SIGTERM 滚动更新，非本次主因 |
| 多个中间件 Pod | 重启 15~45 次 | 长期运行累积，建议评估稳定性 |

## 9. 验证结果

| 检查项 | 结果 |
| --- | --- |
| MySQL 状态 | 已重启恢复，Threads_connected 86 / max 600，响应正常 |
| dispatch 健康检查 | `10.10.10.48:8334/actuator/health` → HTTP 200，0.011~0.226s |
| 业务接口 | `/dispatch-center/vehicle/task/status` → HTTP 200，0.029s，返回正常 JSON |
| 风险提示 | 根因（MySQL 内存 limit 偏小 + Ceph 异常）未消除，未处理前仍会复发 |

## 10. 命令速查

### K8s / MySQL

```bash
kubectl -n middlewares-system get pod mysql-0 -o wide
kubectl -n middlewares-system describe pod mysql-0 | grep -A3 'Last State'
kubectl -n middlewares-system logs mysql-0 --previous | tail -100
kubectl -n mine-prod logs deploy/mine-dispatch --since=30m | grep HikariPool
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu,MEM:.status.capacity.memory
dmesg -T | grep -i -E 'oom|killed process'
```

### cgroup v1 内存

```bash
cat /sys/fs/cgroup/memory/kubepods/.../mysql-0/memory.limit_in_bytes
cat /sys/fs/cgroup/memory/kubepods/.../mysql-0/memory.usage_in_bytes
cat /sys/fs/cgroup/memory/kubepods/.../mysql-0/memory.stat
cat /sys/fs/cgroup/memory/kubepods/.../mysql-0/memory.swappiness
```

### 内核与数据库参数

```bash
sysctl vm.swappiness
cat /sys/kernel/mm/transparent_hugepage/enabled
mysql -e "SHOW VARIABLES LIKE 'innodb_flush_method'; SHOW VARIABLES LIKE 'innodb_buffer_pool_size';"
mysql -e "SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';"
```

### Ceph

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph status
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph pg ls inconsistent
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph pg repair 1.a
```

## 11. 复盘

1. **“自愈”不等于恢复**：K8s 自动拉起只是清空内存，指标回到原点后必然复发。看到 `restartCount` 增长就要当成未闭环故障。
2. **容器内存 = RSS + 文件页缓存**：数据库场景下 `cache` 往往比 `rss` 更大；只看 RSS 会误判成“没泄漏啊”。
3. **排查结论要带证据链**：`dmesg` 调用栈里的 `add_to_page_cache_lru` 直接指向 page cache，`performance_schema` digest 直接指向大扫描，比“感觉内存不够”靠谱得多。
4. **警惕自己推翻自己**：第一轮“降 buffer pool”和第三轮“O_DIRECT 后可适度降 buffer pool”看似矛盾，实际是前提变了。留修正链比只留最终答案更有价值。
5. **治本顺序**：先改内核与 IO 路径（swappiness / O_DIRECT / THP），再改 SQL，最后才谈扩容。

**[English](tidb.md)**

# StoreFS 元数据 TiDB 生产环境部署指南

StoreFS 的**全部**控制面状态都存放在 TiDB 中：桶、对象与分片元数据、分块上传状态、IAM/策略、任务、审计日志，以及可选的 catalog/湖仓表。每一个 S3 请求都至少访问一次数据库。本文介绍如何在生产环境运行 TiDB，重点包括**多数据中心（DC）部署架构**，以及为跨 DC 保持元数据写入性能与可用性所需的 **DDL 改造**（分区、放置策略、预切分）。

> 范围：自建 TiDB（虚拟机上的 tiup，或 Kubernetes 上的 TiDB Operator）。TiDB Cloud 同样适用本文的表结构建议，但部分运维章节由托管服务替代。

---

## 1. 为什么 StoreFS 选择 TiDB

TiDB 兼容 MySQL 协议（StoreFS 使用 `database/sql` + `go-sql-driver/mysql`，无需改动），同时提供水平扩展、基于 Raft 的强一致性和跨地域副本。这对 StoreFS 很关键，因为元数据负载同时具备以下特性：

| 特性 | 为什么重要 |
|---|---|
| **强一致** | 对象命名空间的可见性（`object_md` 的状态迁移）必须在所有 StoreFS 节点上线性一致。 |
| **悲观行锁** | StoreFS 用「同一事务内 `INSERT … ON DUPLICATE KEY UPDATE` + `SELECT … FOR UPDATE`（`object_locks`/`object_v_md`）」串行化同名写入。TiDB 悲观事务模式提供这些锁。 |
| **按主键点查** | GET/HEAD 直接用 `(bucket_id, obj_name_hash)` 定位。 |
| **范围扫描** | `ListObjects`、lifecycle 扫描器、cleanup worker、catalog builder 都按前缀扫描。 |
| **小行、高并发写** | 每次 PUT/CompleteMultipart 写若干窄行。 |
| **按时间保留** | `audit_log` 按 `timestamp` 做 RANGE 分区，过期数据 `DROP PARTITION`，而不是逐行删除。 |

### StoreFS 使用的表

| 分组 | 表 | 说明 |
|---|---|---|
| 对象数据面 | `object_md`、`object_v_md`、`object_locks`、`fragment_md`、`part_fragments` | 最热的读写路径。`fragment_md`/`part_fragments` 随分片数量增长。 |
| 分块上传 | `multipart_uploads`、`parts` | 行小、生命周期短。 |
| 桶与策略 | `buckets`、`policies`、`user_groups`、`dir_entries`、ACL/tag/lifecycle/logging 相关表 | `dir_entries` 每个目录一行。 |
| 身份 | `users`、`iam_*`、`personal_access_tokens`、`token_blacklist`、`mfa_backup_codes` | 数据量小。 |
| 集群状态 | `cluster_config`、`node_status`、`tasks`、`task_group_locks`、`notification_queue` | `tasks` 以追加写为主。 |
| 审计 | `audit_log` | 按时间 RANGE 分区。 |
| Catalog（可选） | `catalog_scan_claims`、`catalog_instances` | 仅在启用目录搜索时需要。 |
| 湖仓（可选） | `iceberg_*`（10 张表） | 仅在启用 Iceberg 湖仓时需要。 |

### StoreFS 如何连接 TiDB

- DSN 由 `Config.DSN()` 构造，始终附加 `clientFoundRows=true`（让 `UPDATE … SET 相同值` 也报告匹配行数）与 `time_zone='+00:00'`（让 SQL 侧 `NOW()`/`CURRENT_TIMESTAMP` 与 Go 侧的 UTC 写入一致）。
- 连接池默认值：每个 StoreFS 节点 `max_open_conns: 50`、`max_idle_conns: 10`、`conn_max_lifetime: 5m`，可在 `cluster.db` 下修改。
- 启动时每个节点执行**幂等运行时迁移**（`ALTER TABLE ADD COLUMN`、`ADD INDEX`、`CREATE TABLE IF NOT EXISTS`）。因此配置的数据库账号需要 `ALTER`、`CREATE`、`INDEX` 权限，而不只是 DML。
- 审计日志在运行期新增/删除按天分区（`ALTER TABLE audit_log ADD/DROP PARTITION`）。

---

## 2. 生产架构

### 2.1 组件与高可用

| 组件 | 职责 | 高可用要求 |
|---|---|---|
| **TiDB server** | SQL 层，无状态 | ≥ 2 个，前置负载均衡；每个 DC 一个最理想。 |
| **PD** | 集群元数据、TSO、调度 | **奇数**个（3 或 5）；必须多数派存活。跨 DC 分布。 |
| **TiKV** | 行存储、Raft | ≥ 3 个 store；每个 Region 默认 3 副本。配置 DC/拓扑标签实现地理分布。 |
| **TiCDC**（可选） | 变更数据捕获，用于容灾/下游 | ≥ 2 个实例。 |
| **备份（BR）** | 全量 + 日志备份 | 周期性备份到兼容 S3 的存储。 |

### 2.2 拓扑档位

| 档位 | TiDB | PD | TiKV | 适用场景 |
|---|---|---|---|---|
| **最小高可用** | 2 | 3 | 3（单 DC） | 单 DC 生产；可容忍一台机器故障。 |
| **推荐** | 2–3 | 3 | 6（2×3 DC，或主 DC 3 + 容灾 DC 3） | 多机架 / 多可用区。 |
| **多 DC** | 每个 DC 1 个 | 3（分散）或 5 | 3×3 DC = 9 | StoreFS 节点分布在多个 DC；元数据在各 DC 本地可读。 |

**三 DC StoreFS 集群**的参考布局：

```
                     ┌───────────── StoreFS nodes (DC1) ─────────────┐
                     │  s3storage × N   ── db.host → tidb-dc1:4000   │
                     └──────────────┬────────────────────────────────┘
                                    │ （本地、低延迟）
        ┌───────────────────────────┴───────────────────────────────┐
        │                       TiDB server (DC1)                    │
        └───────────────────────────┬───────────────────────────────┘
                                    │ SQL
        ┌───────────────────────────┴───────────────────────────────┐
        │  PD（DC1 leader，DC2/DC3 follower）— 3 或 5 个成员          │
        ├───────────────────────────────────────────────────────────┤
        │  TiKV (DC1)      TiKV (DC2)      TiKV (DC3)               │
        │  3 stores        3 stores        3 stores                 │
        │  labels:         labels:         labels:                  │
        │  dc=dc1          dc=dc2          dc=dc3                   │
        └───────────────────────────────────────────────────────────┘
```

在 DC2、DC3 重复 TiDB server 行（每个 StoreFS 节点应连接**自己所属 DC** 的 TiDB server）。PD 与 TiKV 跨三个 DC 组成一个 Raft 集群。

### 2.3 设计准则

1. **绝不要让 StoreFS 节点跨 DC 访问 SQL。** 元数据写入要拿悲观锁并同步 Raft 提交；跨 DC 往返会在每次 PUT 上付出代价。给每个 StoreFS 节点配置同 DC 的 TiDB server 或 DC 内 VIP/负载均衡。
2. **PD leader 与多数 TiKV leader 留在主 DC。** PD leader 在远端 DC 会给每次 `T SO` 分配增加延迟，而它位于每个事务的关键路径上。
3. **必须给 store 打标签。** TiKV 副本放置由 PD 放置规则与 store 标签（`dc`、`host`，可再加 `rack`）驱动；没有标签时 PD 只按 store 分散，可能把同一个 Region 的 3 个副本全放进一个 DC。
4. **优先三 DC；两 DC 需 witness。** 只有两个 DC 时，Raft 多数派要求两边都有副本，一旦某个 DC 故障就无法写入，除非有第三个小 DC 或 PD 的仲裁（witness）机制。建议三个。
5. **限制总连接数。** 每个 StoreFS 节点最多打开 `max_open_conns`（默认 50）。30 个节点就是最多 1 500 连接；总和须低于 TiDB server 容量，并监控 `tidb_server_connections`。

---

## 3. 前置条件

| 项目 | 建议 |
|---|---|
| TiDB 版本 | **v8.5 LTS** 或 v7.5 LTS（仓库自带 `docker-compose.yml` 使用 `pingcap/tidb:v8.5.8`）。 |
| 时钟 | 全环境启用 NTP/chrony；PD 与 TiKV 对时钟偏移敏感。 |
| 磁盘 | TiKV 数据目录使用独占 NVMe SSD，不要与 StoreFS 分片盘共用。 |
| 内存 | TiKV 生产环境 ≥ 16 GB；TiDB server ≥ 8 GB；PD ≥ 4 GB。 |
| ulimit | TiKV/PD/TiDB 主机 `nofile` ≥ 1 048 576。 |
| 网络 | 同 DC 内 RTT < 1 ms；跨 DC 需实测 RTT（见 §7.6）。 |
| 系统调优 | 透明大页设为 `madvise`/`never`，`vm.swappiness=0`，`cpufreq` 使用 performance 模式。 |
| 字符集 | 集群默认保持 `utf8mb4`；初始化后不要修改排序规则。 |

---

## 4. 部署步骤（tiup，虚拟机）

### 4.1 编写拓扑文件

三 DC 部署的 `topology.yaml`（按实际主机名/IP 与路径调整）：

```yaml
global:
  user: tidb
  ssh_port: 22
  deploy_dir: /data/tidb-deploy
  data_dir: /data/tidb-data

server_configs:
  tidb:
    # 必须开启悲观事务：StoreFS 依赖 SELECT ... FOR UPDATE
    pessimistic-txn.enabled: true
    # 负载的 SQL 集合固定，开启执行计划缓存并限制其大小
    prepared-plan-cache.enabled: true
    # 降低无冲突写入的提交延迟
    tikv-client.async-commit.enabled: true
    tikv-client.store-liveness-timeout: 60s
    max-server-connections: 2000
  tikv:
    server.grpc-concurrency: 16
    raftstore.hibernate-regions: true
    raftstore.store-pool-size: 4
    raftstore.apply-pool-size: 4
    storage.block-cache.capacity: "8GiB"
  pd:
    replication.location-labels: ["dc", "host"]
    replication.max-replicas: 3
    schedule.leader-schedule-limit: 8

pd_servers:
  - host: 10.0.0.11
    name: pd-1
  - host: 10.0.0.21
    name: pd-2
  - host: 10.0.0.31
    name: pd-3

tidb_servers:
  - host: 10.0.0.12
  - host: 10.0.0.22
  - host: 10.0.0.32

tikv_servers:
  - host: 10.0.0.13
    config:
      server.labels: { dc: "dc1", host: "tikv-dc1-1" }
  - host: 10.0.0.14
    config:
      server.labels: { dc: "dc1", host: "tikv-dc1-2" }
  - host: 10.0.0.15
    config:
      server.labels: { dc: "dc1", host: "tikv-dc1-3" }
  - host: 10.0.0.23
    config:
      server.labels: { dc: "dc2", host: "tikv-dc2-1" }
  - host: 10.0.0.24
    config:
      server.labels: { dc: "dc2", host: "tikv-dc2-2" }
  - host: 10.0.0.25
    config:
      server.labels: { dc: "dc2", host: "tikv-dc2-3" }
  - host: 10.0.0.33
    config:
      server.labels: { dc: "dc3", host: "tikv-dc3-1" }
  - host: 10.0.0.34
    config:
      server.labels: { dc: "dc3", host: "tikv-dc3-2" }
  - host: 10.0.0.35
    config:
      server.labels: { dc: "dc3", host: "tikv-dc3-3" }
```

要点：

- `replication.location-labels: ["dc","host"]` 让 PD 先把每个 Region 的副本分散到不同的 `dc`，再分散到不同的 `host`。
- 每个 TiKV store **必须**带 `dc` 标签；缺少标签的 store 会被视为「无标签」，破坏上述分散保证。
- Kubernetes 上对应 `topologySpreadConstraints` + `TidbCluster` 里的 `replication.location-labels`；单 DC 集群可去掉 `dc`，只用 `["host"]`。

### 4.2 部署、启动、验证

```bash
tiup cluster check topology.yaml --user tidb -p      # 修掉所有 failed 项
tiup cluster deploy storefs-tidb v8.5.8 topology.yaml --user tidb -p
tiup cluster start storefs-tidb
tiup cluster display storefs-tidb
tiup cluster check storefs-tidb --cluster        # 部署后健康检查
```

从 PD 控制面确认标签与副本分布：

```bash
# 每个 store 都应显示 dc/host 标签
tiup ctl:v8.5.8 pd -u http://10.0.0.11:2379 store

# 每个 Region 的副本应各 DC 一份
curl -s http://10.0.0.11:2379/pd/api/v1/stores | jq '.stores[] | {address, labels}'
```

### 4.3 对 StoreFS 有影响的 TiDB server 配置

| 配置项 | 取值 | 原因 |
|---|---|---|
| `pessimistic-txn.enabled` | `true` | v4.0 起为默认值，但要显式确认：`object_locks`/`object_v_md` 使用 `FOR UPDATE`。 |
| `tidb_txn_mode`（session/global） | `pessimistic` | 同上。 |
| `max-server-connections` | 按 `节点数 × max_open_conns × 1.5` 配置 | 避免 `1040 Too many connections`。 |
| `tikv-client.async-commit.enabled` | `true` | 降低无冲突写入的提交延迟；悲观锁仍走 2PC。 |
| `tidb_enable_clustered_index` | `ON`（默认） | StoreFS 的复合主键会成为聚簇索引；不要关闭。 |
| `time_zone` | 每连接 `+00:00` | StoreFS 在 DSN 中设置；服务器/系统时区保持一致（建议 UTC）。 |

---

## 5. StoreFS 连接配置

```yaml
cluster:
  db:
    host: "10.0.0.12"        # 本节点所在 DC 的 TiDB server（或 DC 内 VIP）
    port: 4000
    user: "storefs"
    password: "<强密码>"
    database: "mydb"
    timeout: 10s
    max_open_conns: 50       # 每个 StoreFS 节点；容量测算见下
    max_idle_conns: 10
    conn_max_lifetime: 5m
```

容量测算：

| StoreFS 节点数 | `max_open_conns` | 峰值 DB 连接数 |
|---|---|---|
| ≤ 5 | 50 | ≤ 250 |
| 6–20 | 30 | ≤ 600 |
| > 20 | 20 | 40 节点约 ≤ 800 |

规则：

- `conn_max_lifetime` 必须**小于**负载均衡器/网络设备的空闲超时，否则会复用一个已被中间设备断开的连接。
- 不要让不同 StoreFS 节点连不同的**数据库**或不同 TiDB 集群；所有节点必须共享同一个 TiDB 集群和同一个 `mydb`。
- 数据库账号建议专号专用：

```sql
CREATE USER 'storefs'@'10.0.%' IDENTIFIED BY '<强密码>';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
  ON mydb.* TO 'storefs'@'10.0.%';
```

需要 `ALTER`/`INDEX`/`DROP` 是因为启动迁移会加列/加索引，审计日志会增删分区。

### 5.1 验证连接与配置

```sql
SELECT @@tidb_version, @@tidb_txn_mode, @@time_zone, @@character_set_server;
SHOW VARIABLES LIKE 'tidb_enable_clustered_index';
```

---

## 6. 数据库初始化

发布包 `configs/` 目录下的三个幂等 SQL 文件即可创建全部表：

| 文件 | 创建内容 | 是否必需 |
|---|---|---|
| `configs/init.sql` | `mydb` + 45 张核心表 + 初始管理员（`admin` / `admin123`，AK/SK 为 `admin-ak` / `admin-sk`） | 必需 |
| `configs/catalog.sql` | `catalog_scan_claims`、`catalog_instances` | 仅启用目录搜索时需要 |
| `configs/iceberg.sql` | 10 张 `iceberg_*` 湖仓表 | 仅启用湖仓时需要 |

```bash
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/init.sql
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/catalog.sql   # 可选
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/iceberg.sql   # 可选
```

> `configs/iceberg.sql` 以 `USE mydb;` 开头，**不会**创建数据库；必须在 `configs/init.sql` 之后执行。

验证：

```sql
SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'mydb';
SELECT user, accesskey FROM mydb.users WHERE id = 1;
```

**首次登录后必须立即修改初始管理员密码与 AK/SK。**

> 如果计划采用 §7 的多 DC DDL 改造，请在**首次启动 StoreFS 之前**（或在空库上）完成。TiDB 不支持把已存在的非分区表改为分区表，分区必须在 `CREATE TABLE` 时声明。

---

## 7. 多 DC DDL 优化

这一节对跨 DC 性能影响最大，也是必须在有数据之前决定的。

### 7.1 两个问题

1. **Raft 跨 DC 写放大。** 每次提交都要复制到 TiKV 副本的多数派。在 `location-labels=["dc","host"]` 且 3 副本下，提交必须到达 2 个 DC。这是固有的，DDL 无法消除；DDL 能做的是避免在其上再叠加**不必要热点的争用**。
2. **热 Region。** TiDB 按**聚簇主键**顺序把数据分成 Region（约 96 MiB）。若主键单调递增，所有插入都落在最后一个 Region，而它的 Raft leader 只在一个 DC 里。于是该 Region 承担这张表的所有写，其他 DC 的客户端每次插入都要付跨 DC 延迟。StoreFS 有几张表的首个主键列是**时间有序的 Snowflake ID**：

| 表 | 主键 | 是否热点 | 多 DC 影响 |
|---|---|---|---|
| `fragment_md` | `(object_id, fragment_id, shard_id, node_name)` | **是** —— `object_id` 是 Snowflake | 每个新对象的分片都命中尾部 Region。写入量最高的表。 |
| `part_fragments` | `(part_id, fragment_id, shard_id, node_name)` | **是** —— `part_id` 是 Snowflake | 仅分块上传，但仍是突发写。 |
| `tasks` | `(id)` | **是** —— Snowflake | 量小，但每个节点都会创建/更新任务。 |
| `object_acls` | `(id)` | **是** —— Snowflake | 每次对象写入一行。 |
| `bucket_acls` | `(id)` | 量小 | 仅管理操作。 |
| `notification_queue` | `(id)` | 是 | 仅在启用通知时。 |
| `kms_keys` | `(id)` | 量小 | 仅在启用 KMS 时。 |
| `audit_log` | `(id, timestamp)` | 按时间 RANGE 分区 → 写入都落在当天分区，而它本身也是尾部热 Region | 启用审计时写入量大。 |
| `object_md` | `(bucket_id, obj_name_hash, status, id)` | **否** —— 第二列是对象名哈希 | 已天然分散；不要改。 |
| `object_v_md` | `(bucket_id, obj_name_hash, version)` | **否** —— 第二列是哈希 | 无需改动。 |
| `dir_entries` | `(bucket_id, path_hash)` | **否** —— 第二列是哈希 | 无需改动。 |
| `catalog_*`、`iceberg_*` | 复合主键，第二列多为哈希 | 大体无问题 | `iceberg_commits`/`iceberg_scan_plans` 的 `commit_id`/`plan_id`；量小。 |

### 7.2 集群级设置（一次性）

```sql
SET GLOBAL tidb_txn_mode = 'pessimistic';
SET GLOBAL tidb_enable_async_commit = ON;
SET GLOBAL tidb_enable_1pc = ON;             -- 仅对单 Region 无冲突写入生效
SET GLOBAL tidb_enable_clustered_index = ON;
-- 可选：大批导入后更快地切分/调度 Region
SET GLOBAL tidb_scatter_region = ON;
```

`tidb_enable_1pc`/`async_commit` 只对单 Region 事务有帮助；对象命名空间路径（`object_locks` + `object_md`）跨多个 key，仍走 2PC。它们可以安全开启，并能降低大量小元数据写入的延迟。

### 7.3 放置策略（副本跨 DC 分散）

放置策略依赖 §4.1 中的 `dc` store 标签。一次性定义：

```sql
-- 3 副本，各在一个 DC（需要 >= 3 个 DC）
CREATE PLACEMENT POLICY storefs_meta
  CONSTRAINTS = "[+dc]";

-- 只有 2 个 DC 时：两边各一个，第三个随意
-- CREATE PLACEMENT POLICY storefs_meta
--   CONSTRAINTS = "{+dc=dc1: 2, +dc=dc2: 1}";
```

应用到所有元数据表（可重复执行；用 `SHOW PLACEMENT` 验证）：

```sql
ALTER TABLE object_md         PLACEMENT POLICY storefs_meta;
ALTER TABLE object_v_md       PLACEMENT POLICY storefs_meta;
ALTER TABLE object_locks      PLACEMENT POLICY storefs_meta;
ALTER TABLE fragment_md       PLACEMENT POLICY storefs_meta;
ALTER TABLE part_fragments    PLACEMENT POLICY storefs_meta;
ALTER TABLE multipart_uploads PLACEMENT POLICY storefs_meta;
ALTER TABLE parts             PLACEMENT POLICY storefs_meta;
ALTER TABLE buckets           PLACEMENT POLICY storefs_meta;
ALTER TABLE policies          PLACEMENT POLICY storefs_meta;
ALTER TABLE users             PLACEMENT POLICY storefs_meta;
ALTER TABLE dir_entries       PLACEMENT POLICY storefs_meta;
ALTER TABLE cluster_config    PLACEMENT POLICY storefs_meta;
ALTER TABLE node_status       PLACEMENT POLICY storefs_meta;
ALTER TABLE tasks             PLACEMENT POLICY storefs_meta;
ALTER TABLE task_group_locks  PLACEMENT POLICY storefs_meta;
ALTER TABLE audit_log         PLACEMENT POLICY storefs_meta;
```

> 放置策略**不能替代** `location-labels`：必须先在 PD 配置 `location-labels: ["dc","host"]`，否则 `+dc` 匹配不到任何标签，策略形同虚设。用 `SHOW PLACEMENT FOR TABLE object_md;` 检查。

### 7.4 热点表分区（修改 CREATE TABLE，且必须在有数据之前）

TiDB **无法**在建表之后把非分区表改为分区表，而 `CREATE TABLE IF NOT EXISTS` 会静默保留已存在表的形状。因此生产做法是在**空集群**上修改 `configs/init.sql` 中的 `CREATE TABLE`（或执行经审核的副本）。

对的单调首列做 HASH 分区，可把写入分散到多个 Region，从而分散到不同 DC 的 Raft leader。TiDB 要求每个唯一键都包含全部分区列；下列主键已满足，因此语法有效。

**`fragment_md`** —— 按 `object_id` 哈希：

```sql
CREATE TABLE IF NOT EXISTS fragment_md
(
    object_id     BIGINT        NOT NULL COMMENT 'object id',
    fragment_id   INT           NOT NULL COMMENT 'fragment id',
    shard_id      INT           NOT NULL COMMENT 'shard id',
    node_name     VARCHAR(128)  NOT NULL COMMENT 'node name',
    node_ip       VARCHAR(64)   NOT NULL COMMENT 'node ip address',
    disk_dir      VARCHAR(1024) NOT NULL COMMENT 'disk directory',
    path          VARCHAR(2048) NOT NULL COMMENT 'full path to fragment',
    fragment_size BIGINT        NOT NULL COMMENT 'fragment size in bytes',
    logical_size  BIGINT        NOT NULL DEFAULT '0' COMMENT 'EC fragment plaintext logical length',
    crc           VARCHAR(64)   NOT NULL COMMENT 'CRC checksum',
    write_time    DATETIME      NOT NULL COMMENT 'write time',
    created_at    DATETIME               DEFAULT CURRENT_TIMESTAMP COMMENT 'create time',
    status        VARCHAR(32)   NOT NULL DEFAULT 'pending' COMMENT 'write status',
    PRIMARY KEY (object_id, fragment_id, shard_id, node_name),
    INDEX index_fragment_md_status (status),
    INDEX index_fragment_md_node_name (node_name)
)
PARTITION BY HASH (object_id) PARTITIONS 32;
```

建议 16–64 个分区。分区越多写入越均匀，但 Region 元数据也越多；大集群用 32 是较好的默认值。`part_fragments` 同理：

```sql
PARTITION BY HASH (part_id) PARTITIONS 32
```

`tasks`、`object_acls`、`bucket_acls`、`notification_queue`、`kms_keys`（单列 `id` 主键）：

```sql
PARTITION BY HASH (id) PARTITIONS 16
```

**不要**按 `id`/首列哈希去分区 `object_md`、`object_v_md`、`dir_entries`、`catalog_*`/`iceberg_*` —— 它们的第二列已是哈希，查询是 `(bucket_id, obj_name_hash, …)`。只有当桶数量很多时按 `bucket_id` 哈希才有收益；单桶重负载反而会因热行被打散到多个 Region 而变差。

### 7.5 `audit_log`：保留 RANGE 分区，预建分区

`audit_log` 按 `timestamp` 做 RANGE 分区，因为过期数据用 `DROP PARTITION` 删除（立即释放空间，且避免大规模 `DELETE`）。生产上做两点调整：

1. **提前建好足够远的分区。** 空库时 `configs/init.sql` 只带一个引导分区；StoreFS 运行期会补「今天 + 之后几天」，但一次性预建一个季度可减少请求路径上的 DDL：

```sql
-- 示例：引导分区之后预建 90 天，每天一个分区
ALTER TABLE audit_log ADD PARTITION (PARTITION p20261205 VALUES LESS THAN ('2026-12-06'));
ALTER TABLE audit_log ADD PARTITION (PARTITION p20261206 VALUES LESS THAN ('2026-12-07'));
-- ……重复，或用脚本生成
```

2. **用具备 DDL 权限的账号运行。** 审计服务运行期会执行 `ALTER TABLE … ADD/DROP PARTITION`；数据库账号需要对 `mydb.*` 有 `ALTER` 权限（§5 已授予）。

如果审计写入非常重且跨 DC 延迟明显，**不能**在当前分区内再按 `id` 做二级 HASH 分区（与 RANGE 分区不能组合）。务实做法是保持上文的 `async-commit` 默认开启，并接受「每天一个热 Region」——审计不在 S3 数据路径上。

### 7.6 跨 DC 提交延迟

先测量再决定做到多深：

```bash
ping -c 20 10.0.0.23        # DC2 的 TiKV
# 同 DC RTT：约 0.1–0.3 ms
# 同城 DC 间 RTT：约 0.5–2 ms
# 跨地域 RTT：约 20–100 ms（不要在此做同步元数据写入）
```

大致上，一次 2PC 提交 ≈ 2×（TiDB server 到 Raft leader 的 RTT）+ 日志应用时间。参考：

| 跨 DC RTT | 结果 |
|---|---|
| < 2 ms（同城） | 多 DC TiKV 可行；写入增加约 1–4 ms。 |
| 2–10 ms | 元数据可用，但要把 PD leader 与 Region leader 固定在主 DC，并让 StoreFS 写流量留在主 DC。 |
| > 10 ms | 写路径**不要**在该 DC 放 TiKV 副本。可作为只读副本/容灾副本（TiCDC），或接受更高的写延迟。 |

有帮助的 PD 侧参数（pd-ctl 的 config key **不带** `schedule.` 前缀）：

```bash
PD=http://10.0.0.11:2379
# 把 PD leader 切到 DC1（成员名来自 `member` 输出）
tiup ctl:v8.5.8 pd -u $PD member leader transfer pd-1
# 限制 leader 调度，避免跨 DC 反复迁移
tiup ctl:v8.5.8 pd -u $PD config set leader-schedule-limit 4
tiup ctl:v8.5.8 pd -u $PD config set region-schedule-limit 16
# 按「Region 数量」而非「字节大小」选择 leader 落点，避免少数热 leader
tiup ctl:v8.5.8 pd -u $PD config set leader-schedule-policy size
```

Region leader 也受放置规则影响；`CONSTRAINTS="[+dc]"` 下 PD 会把 leader 放在持有副本的 DC 中，而 `leader-schedule-policy size` 按 leader 数量均衡而非 Region 字节。若要偏向 DC1，可显式增加 location 策略，或用 PD 的 `label-property` 拒绝规则：

```bash
# 示例：避免把（可能存在的）witness 副本的 leader 放在 DC3 上
tiup ctl:v8.5.8 pd -u $PD config set label-property reject-leader dc dc3
```

### 7.7 大表预切分（建表后）

HASH 分区表已按分区切成多个 Region 组，**无需**预切分。预切分针对其余「未分区、聚簇主键有序」的大表——否则新建表只有一个 Region，所有读写都在它上面，直到 PD 惰性切分：

```sql
-- 复合聚簇主键 (bucket_id, path_hash)：TiDB 接受元组范围
-- 请把 9223372036854775807 换成真实的最大 bucket_id（SELECT MAX(id) FROM buckets），
-- 上界 path_hash 保持十六进制最大值即可
SPLIT TABLE dir_entries BETWEEN (1, '') AND (9223372036854775807, 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff') REGIONS 32;
```

对于你选择**不做** HASH 分区、且主键为单列整数的热表，用这个模板：

```sql
SPLIT TABLE <table> BETWEEN (0) AND (9223372036854775807) REGIONS 32;
```

注意：

- `SPLIT TABLE … REGIONS n` 对 HASH 分区表**不适用** —— 分区表建表时每个分区已是一个独立 Region 组，无需再切分（部分 TiDB 版本对分区表执行该语句会报错）。
- 建表后、写入数据之前执行。空表切分开销小；大表切分会触发一次 compaction 峰值。
- 用 `SHOW TABLE REGIONS`（每表 Region 数）与 `SHOW STATS_META`（行数估计）验证。

### 7.8 小结：DDL 检查清单

| 步骤 | 位置 | 时机 |
|---|---|---|
| 配置 `location-labels=["dc","host"]`、3 副本、每个 TiKV store 打 `dc` 标签 | PD/TiKV 配置 | 部署时 |
| `tidb_txn_mode='pessimistic'`、`async-commit=ON`、`clustered_index=ON` | TiDB 全局 | 初始化时 |
| `CREATE PLACEMENT POLICY storefs_meta CONSTRAINTS="[+dc]"` + `ALTER TABLE … PLACEMENT POLICY` | SQL | 建表后、有数据前 |
| 按首列 ID 对 `fragment_md`、`part_fragments`、`tasks`、`object_acls`、`bucket_acls`、`notification_queue`、`kms_keys` 做 HASH 分区 | **修改 configs/init.sql 中的 `CREATE TABLE`** | **首次启动前** |
| 预建 `audit_log` 分区 | SQL | 初始化时与周期性 |
| 预切分未分区大表 | SQL | 建表后立即 |
| `object_md`/`object_v_md`/`dir_entries` 主键保持不变 | — | — |

---

## 8. 备份与容灾

| 机制 | 保护对象 | 频率 |
|---|---|---|
| **BR 全量备份** | 整个集群快照到兼容 S3 的存储（可以指向 StoreFS 桶，但建议独立存储） | 每天 |
| **BR 日志备份（PITR）** | 恢复到故障前一刻 | 持续，保留 7–14 天 |
| **TiCDC → 第二个 TiDB 集群** | 跨 DC 容灾 / 只读副本 | 持续 |
| **Schema 与配置入 Git** | 整体丢失后重建 | 每次变更 |

```bash
# 全量备份
tiup br backup full --pd "10.0.0.11:2379" \
  --storage "s3://tidb-backup/full-$(date +%F)" --send-credentials-to-tikv=true

# 日志备份（PITR）
tiup br log start --task-name storefs-log \
  --pd "10.0.0.11:2379" --storage "s3://tidb-backup/log"
```

**没有演练过恢复的备份不算备份。** 每季度在隔离的 TiDB 集群做一次恢复演练，并让一个临时 StoreFS 节点连上去验证。

> StoreFS 只把分片**元数据**放在 TiDB，分片**字节**在各节点磁盘上。只恢复 TiDB 能恢复命名空间与 CRC，但恢复不了对象数据。两套备份都要做；TiDB 恢复必须与同一时刻的节点磁盘快照一致。

---

## 9. 监控与告警

StoreFS 在 `/metrics` 暴露自身指标（见 [监控指南](metrics_cn.md)）；TiDB 必须一并监控。至少配置以下告警：

| 指标 | 阈值 | 含义 |
|---|---|---|
| `tidb_server_connections` | > `max-server-connections` 的 80% | 连接池耗尽风险。 |
| `tidb_server_tps_ops` / 查询耗时 p99 | 基线 +50% | 元数据延迟退化。 |
| 每 store 的 `tikv_raftstore_region_count{type="leader"}` | 严重不均衡 | 热点或调度失败。 |
| `tikv_raftstore_region_count{type="extra-peer"}` | 长时间 > 0 | 放置策略未收敛。 |
| `pd_cluster_status{type="store_down_count"}` | ≥ 1 | 有 TiKV store 宕机。 |
| `pd_cluster_status{type="region_health"}` | > 0 | Region 不健康。 |
| `tikv_engine_size_bytes` | > 磁盘 75% | 容量。 |
| `tikv_raftstore_proposal_duration` p99 | DC 变更后跳升 | 跨 DC 延迟上升。 |

使用官方 TiDB Grafana 面板，并把 StoreFS 节点指标叠加到同一 Grafana，便于关联对象级与元数据级延迟。

---

## 10. 扩容与升级

- **增加 StoreFS 节点**：TiDB 侧除连接余量外无需操作。关注 `tidb_server_connections`。
- **增加 TiDB server**：启动后加入 DC 内负载均衡即可，TiDB server 无状态。
- **增加 TiKV**：`tiup cluster scale-out`，PD 自动重新均衡 Region。期间会有调度 I/O，避开业务高峰。
- **增加 PD**：扩到 5 个以提升容错；PD 成员变更在线完成。
- **升级**：`tiup cluster upgrade` 滚动重启。TiDB 支持在线 DDL，StoreFS 启动迁移仍然安全。TiDB 与 StoreFS 分开升级；TiDB 升级放在维护窗口，因为长时间 DDL（分区表重建）可能阻塞。

---

## 11. 故障处置手册

| 场景 | 影响 | 处置 |
|---|---|---|
| 1 个 TiKV store 宕机（3 副本中） | 不丢数据；Region 重新选主；部分写入变慢直到恢复 | 重启/排查该 store；PD 自愈。 |
| TiKV 多数派不可达 | 写入失败；读取也可能失败 | 优先恢复多数派所在 DC/网络。绝不要删 TiKV 数据来「修复」。 |
| 1 个 PD 宕机 | 无影响（多数派仍在） | 重启；PD leader 重新选举。 |
| PD 多数派丢失 | 新 TSO 停滞 → 所有写入失败 | 用剩余成员恢复 PD 多数派；不要在已有 TiKV 上重新 bootstrap 新的 PD 集群。 |
| TiDB server 宕机 | 该 DC 的 StoreFS 节点重连前写入失败 | 指向另一个同 DC 的 TiDB server；LB 健康检查走 `:10080`。 |
| 元数据误删 | 需从备份恢复 | 恢复到新的 TiDB 集群，验证后把 StoreFS 指过去。 |
| DC 变更后写入变慢 | 跨 DC RTT 或 leader 在远端 DC | 检查 `SHOW PLACEMENT`、`pd config show`、Region leader 分布。 |

---

## 12. 附录：生产检查清单

- [ ] TiDB v8.5 LTS（或 v7.5 LTS），3+ PD、3+ TiKV、每 DC 2+ TiDB server。
- [ ] `replication.location-labels = ["dc","host"]`；每个 TiKV 都有 `dc` 标签。
- [ ] PD leader 固定在主 DC；StoreFS 节点连接同 DC 的 TiDB server。
- [ ] `tidb_txn_mode = pessimistic`、`clustered_index = ON`、`async-commit = ON`。
- [ ] 专用 `storefs` 数据库账号，对 `mydb.*` 有 `SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP`。
- [ ] `configs/init.sql` 已按需为 `fragment_md`、`part_fragments`、`tasks`、`object_acls`、`bucket_acls`、`notification_queue`、`kms_keys` 加 HASH 分区 —— 且在**首次启动前**完成。
- [ ] 已创建 `storefs_meta` 放置策略并应用到所有元数据表；`SHOW PLACEMENT` 验证通过。
- [ ] `audit_log` 已按保留窗口预建分区。
- [ ] 主键有序且未分区的大表已用 `SPLIT TABLE … REGIONS` 预切分；`SHOW TABLE REGIONS` 验证通过。
- [ ] `max_open_conns × 节点数` 低于 `max-server-connections`；对 `tidb_server_connections` 配置告警。
- [ ] BR 全量 + 日志备份在运行；最近一个季度完成过恢复演练。
- [ ] TiDB 与 StoreFS 指标在同一 Grafana，并对连接数、Region 健康、proposal 延迟配好告警。
- [ ] 已修改初始管理员密码与 AK/SK；数据库密码存入密钥管理系统。

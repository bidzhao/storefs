**[中文版](tidb_cn.md)**

# TiDB Production Deployment for StoreFS Metadata

StoreFS keeps **all** of its control-plane state in TiDB: buckets, object and fragment metadata, multipart state, IAM/policies, tasks, audit logs, and the optional catalog/lakehouse tables. Every S3 request touches the database at least once. This document describes how to run TiDB in production, including a **multi-DC architecture** and the **DDL changes** (partitioning, placement policies, pre-splitting) that keep metadata writes fast and available when nodes span several data centers.

> Scope: self-hosted TiDB (tiup on VMs or TiDB Operator on Kubernetes). TiDB Cloud deployments follow the same schema advice but replace some operational sections with the managed service.

---

## 1. Why TiDB for StoreFS

TiDB speaks the MySQL protocol (so StoreFS uses `database/sql` + `go-sql-driver/mysql` unchanged) while providing horizontal scalability, Raft-based strong consistency, and geo-distributed replicas. That combination matters for StoreFS because the metadata workload has all of these properties at once:

| Property | Why it matters |
|---|---|
| **Strong consistency** | Object namespace visibility (`object_md` status transitions) must be linearizable across all StoreFS nodes. |
| **Pessimistic row locks** | StoreFS serializes same-key writes with `INSERT … ON DUPLICATE KEY UPDATE` + `SELECT … FOR UPDATE` on `object_locks`/`object_v_md` inside one transaction. TiDB pessimistic mode provides these locks. |
| **Point lookups by primary key** | GET/HEAD resolve `(bucket_id, obj_name_hash)` directly. |
| **Range scans** | `ListObjects`, lifecycle scanner, cleanup worker, and catalog builder scan prefixes. |
| **High write QPS at small row size** | Every PUT/CompleteMultipart writes several narrow rows. |
| **Retention by time** | `audit_log` is range-partitioned by `timestamp` and old partitions are dropped, not deleted row-by-row. |

### Tables that StoreFS owns

| Group | Tables | Notes |
|---|---|---|
| Object data plane | `object_md`, `object_v_md`, `object_locks`, `fragment_md`, `part_fragments` | Hottest write/read path. `fragment_md`/`part_fragments` grow with fragment count. |
| Multipart | `multipart_uploads`, `parts` | Small, short-lived rows. |
| Buckets & policies | `buckets`, `policies`, `user_groups`, `dir_entries`, ACL/tag/lifecycle/logging tables | `dir_entries` is one row per directory. |
| Identity | `users`, `iam_*`, `personal_access_tokens`, `token_blacklist`, `mfa_backup_codes` | Small. |
| Cluster state | `cluster_config`, `node_status`, `tasks`, `task_group_locks`, `notification_queue` | `tasks` is append-heavy. |
| Audit | `audit_log` | Range-partitioned by time. |
| Catalog (optional) | `catalog_scan_claims`, `catalog_instances` | Only if catalog search is enabled. |
| Lakehouse (optional) | `iceberg_*` (10 tables) | Only if the Iceberg lakehouse is enabled. |

### How StoreFS talks to TiDB

- DSN is built by `Config.DSN()` and always appends `clientFoundRows=true` (so `UPDATE … SET same values` reports matched rows) and `time_zone='+00:00'` (so SQL `NOW()`/`CURRENT_TIMESTAMP` agree with Go's UTC writes).
- Connection pool defaults: `max_open_conns: 50`, `max_idle_conns: 10`, `conn_max_lifetime: 5m` per StoreFS node, configurable under `cluster.db`.
- On startup each node runs **idempotent runtime migrations** (`ALTER TABLE ADD COLUMN`, `ADD INDEX`, `CREATE TABLE IF NOT EXISTS`). The configured DB user therefore needs `ALTER`, `CREATE`, and `INDEX` privileges, not just DML.
- Audit logging adds/drops daily partitions at runtime (`ALTER TABLE audit_log ADD/DROP PARTITION`).

---

## 2. Production Architecture

### 2.1 Components and HA

| Component | Role | HA rule |
|---|---|---|
| **TiDB server** | SQL layer, stateless | ≥ 2 behind a load balancer; one per DC is ideal. |
| **PD** | Cluster metadata, TSO, placement scheduling | **Odd** count (3 or 5); a majority must be alive. Spread across DCs. |
| **TiKV** | Row storage, Raft | ≥ 3 stores; each Region has 3 replicas by default. Add DC/topology labels for geo-spread. |
| **TiCDC** (optional) | Change data capture for DR / downstream | ≥ 2 instances. |
| **Backup (BR)** | Full + log backup | Runs periodically against a S3-compatible target. |

### 2.2 Topology tiers

| Tier | TiDB | PD | TiKV | Use case |
|---|---|---|---|---|
| **Minimum HA** | 2 | 3 | 3 (single DC) | Production with one DC; survives one machine loss. |
| **Recommended** | 2–3 | 3 | 6 (2 per DC × 3 DC, or 3 in primary + 3 in DR) | Multi-rack / multi-AZ. |
| **Multi-DC** | 1 per DC | 3 (spread) or 5 | 3 per DC × 3 DC = 9 | Nodes in several DCs; metadata readable locally in each DC. |

For a **3-DC StoreFS cluster**, the reference layout is:

```
                     ┌───────────── StoreFS nodes (DC1) ─────────────┐
                     │  s3storage × N   ── db.host → tidb-dc1:4000   │
                     └──────────────┬────────────────────────────────┘
                                    │ (local, low latency)
        ┌───────────────────────────┴───────────────────────────────┐
        │                       TiDB server (DC1)                    │
        └───────────────────────────┬───────────────────────────────┘
                                    │ SQL
        ┌───────────────────────────┴───────────────────────────────┐
        │  PD (DC1 leader, DC2/DC3 followers)  — 3 or 5 members      │
        ├───────────────────────────────────────────────────────────┤
        │  TiKV (DC1)      TiKV (DC2)      TiKV (DC3)               │
        │  3 stores        3 stores        3 stores                 │
        │  labels:         labels:         labels:                  │
        │  dc=dc1          dc=dc2          dc=dc3                   │
        └───────────────────────────────────────────────────────────┘
```

Repeat the TiDB-server row in DC2 and DC3 (each StoreFS node should connect to a TiDB server **in its own DC**). PD and TiKV form one Raft cluster across all three DCs.

### 2.3 Design rules

1. **Never let StoreFS nodes cross a DC for SQL.** Metadata writes take pessimistic locks and synchronous Raft commits; a cross-DC round trip is paid on every PUT. Give each StoreFS node a local TiDB server or a DC-local VIP/LB.
2. **Keep the PD leader and the majority of TiKV leaders in the primary DC.** A PD leader in a remote DC adds latency to every `T SO` allocation, which is on the critical path of every transaction.
3. **Pin store labels.** TiKV replica placement is driven by PD placement rules and store labels (`dc`, `host`, optionally `rack`); without labels PD only spreads by store, which can put all three replicas of a Region in one DC.
4. **Three DCs or two DCs + witness.** With only two DCs, a Raft majority requires at least one replica in each; losing one DC stops writes unless you run a third (small) DC or PD `arbiter`-style witness. Prefer three.
5. **Cap total connections.** Each StoreFS node opens up to `max_open_conns` (default 50). For 30 nodes that is up to 1 500 connections; keep the sum below the TiDB servers' capacity and monitor `tidb_server_connections`.

---

## 3. Prerequisites

| Item | Recommendation |
|---|---|
| TiDB version | **v8.5 LTS** or v7.5 LTS (the bundled `docker-compose.yml` uses `pingcap/tidb:v8.5.8`). |
| Clock | NTP/chrony everywhere; PD and TiKV require bounded clock skew. |
| Disk | NVMe SSD dedicated to TiKV data; avoid sharing with StoreFS fragment disks. |
| Memory | TiKV: ≥ 16 GB for production; TiDB server: ≥ 8 GB; PD: ≥ 4 GB. |
| ulimit | `nofile` ≥ 1 048 576 on TiKV/PD/TiDB hosts. |
| Network | < 1 ms RTT within a DC; measure inter-DC RTT (see §7.6). |
| OS tuning | Transparent huge pages `madvise`/`never`, `vm.swappiness=0`, `cpufreq` performance governor. |
| Charset | Keep the cluster default `utf8mb4`; do not change collation after bootstrap. |

---

## 4. Deployment Steps (tiup, VMs)

### 4.1 Build the topology file

`topology.yaml` for a 3-DC deployment (adjust hostnames/IPs and paths):

```yaml
global:
  user: tidb
  ssh_port: 22
  deploy_dir: /data/tidb-deploy
  data_dir: /data/tidb-data

server_configs:
  tidb:
    # Pessimistic transactions are required: StoreFS relies on SELECT ... FOR UPDATE.
    pessimistic-txn.enabled: true
    # Keep prepared-plan cache bounded; the workload uses a fixed SQL set.
    prepared-plan-cache.enabled: true
    # Reduce commit latency for non-conflicting writes.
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
    config:
      labels: {}          # TiDB has no store labels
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

Key points:

- `replication.location-labels: ["dc","host"]` makes PD spread each Region's replicas across distinct `dc` values first, then distinct `host` values.
- Every TiKV store **must** carry a `dc` label; a store without one is treated as unlabeled and can break the spread guarantee.
- On Kubernetes this maps to `topologySpreadConstraints` plus `replication.location-labels` in `TidbCluster`; for single-DC clusters, omit `dc` and use `["host"]`.

### 4.2 Deploy, start, verify

```bash
tiup cluster check topology.yaml --user tidb -p      # fix every failed item
tiup cluster deploy storefs-tidb v8.5.8 topology.yaml --user tidb -p
tiup cluster start storefs-tidb
tiup cluster display storefs-tidb
tiup cluster check storefs-tidb --cluster        # post-deploy health check
```

Verify store labels and replica spread from the PD control plane:

```bash
# Every store should show dc/host labels
tiup ctl:v8.5.8 pd -u http://10.0.0.11:2379 store

# Region replicas should be 1 per DC
curl -s http://10.0.0.11:2379/pd/api/v1/stores | jq '.stores[] | {address, labels}'
```

### 4.3 TiDB server settings that matter to StoreFS

| Setting | Value | Reason |
|---|---|---|
| `pessimistic-txn.enabled` | `true` | Default since v4.0, but assert it: `object_locks`/`object_v_md` use `FOR UPDATE`. |
| `tidb_txn_mode` (session/global) | `pessimistic` | Same as above. |
| `max-server-connections` | sized to `nodes × max_open_conns × 1.5` | Avoid `1040 Too many connections`. |
| `tikv-client.async-commit.enabled` | `true` | Lowers commit latency for non-conflicting writes; pessimistic locks still use 2PC. |
| `tidb_enable_clustered_index` | `ON` (default) | StoreFS composite primary keys become clustered indexes; do not disable. |
| `time_zone` | `+00:00` per connection | StoreFS sets it in the DSN; keep server/OS timezone consistent (UTC preferred). |

---

## 5. StoreFS Connection Configuration

```yaml
cluster:
  db:
    host: "10.0.0.12"        # the TiDB server in THIS node's DC (or a DC-local VIP)
    port: 4000
    user: "storefs"
    password: "<strong-password>"
    database: "mydb"
    timeout: 10s
    max_open_conns: 50       # per StoreFS node; see sizing below
    max_idle_conns: 10
    conn_max_lifetime: 5m
```

Sizing:

| StoreFS nodes | `max_open_conns` | Peak DB connections |
|---|---|---|
| ≤ 5 | 50 | ≤ 250 |
| 6–20 | 30 | ≤ 600 |
| > 20 | 20 | ≤ 800 for 40 nodes |

Rules:

- `conn_max_lifetime` must be **shorter** than the LB/network idle timeout, otherwise you reuse a connection that a middlebox already dropped.
- Do not point different StoreFS nodes at different *databases* or regions; all nodes must share one TiDB cluster and one `mydb`.
- The DB user should be a dedicated account, e.g.:

```sql
CREATE USER 'storefs'@'10.0.%' IDENTIFIED BY '<strong-password>';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
  ON mydb.* TO 'storefs'@'10.0.%';
```

`ALTER`/`INDEX`/`DROP` are needed because startup migrations add columns/indexes and the audit logger adds/drops partitions.

### 5.1 Verify connectivity and settings

```sql
SELECT @@tidb_version, @@tidb_txn_mode, @@time_zone, @@character_set_server;
SHOW VARIABLES LIKE 'tidb_enable_clustered_index';
```

---

## 6. Database Initialization

Three idempotent SQL files ship in the release package under `configs/`:

| File | Creates | Required? |
|---|---|---|
| `configs/init.sql` | `mydb` + 45 core tables + seed admin (`admin` / `admin123`, AK/SK `admin-ak` / `admin-sk`) | Yes |
| `configs/catalog.sql` | `catalog_scan_claims`, `catalog_instances` | Only if catalog search is enabled |
| `configs/iceberg.sql` | 10 `iceberg_*` lakehouse tables | Only if the lakehouse is enabled |

```bash
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/init.sql
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/catalog.sql   # optional
mysql -h 10.0.0.12 -P 4000 -ustorefs -p < configs/iceberg.sql   # optional
```

> `configs/iceberg.sql` begins with `USE mydb;` and does **not** create the database; run it only after `configs/init.sql`.

Verify:

```sql
SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'mydb';
SELECT user, accesskey FROM mydb.users WHERE id = 1;
```

**Change the seed admin password and AK/SK immediately after first login.**

> If you plan the multi-DC DDL changes in §7, apply them **before the first StoreFS boot** (or to an empty database). TiDB cannot convert an existing non-partitioned table into a partitioned one, so partitioning must be declared at `CREATE TABLE` time.

---

## 7. Multi-DC DDL Optimization

This is the part that most affects cross-DC performance, and it is the one that must be decided before data exists.

### 7.1 The two problems

1. **Raft write amplification across DCs.** Every commit is replicated to a majority of TiKV replicas. With `location-labels=["dc","host"]` and 3 replicas, the commit must reach 2 DCs. That is inherent; the DDL cannot remove it, but DDL can stop *unnecessary hotspot contention* on top of it.
2. **Hot Regions.** TiDB splits data into Regions (~96 MiB) ordered by the **clustered primary key**. If the PK is monotonically increasing, every insert lands in the last Region, whose Raft leader lives in exactly one DC. That single Region then carries all writes for that table, and clients in the other DCs pay cross-DC latency for every insert. StoreFS has several tables whose first PK column is a **time-ordered Snowflake ID**:

| Table | PK | Hotspot? | Multi-DC impact |
|---|---|---|---|
| `fragment_md` | `(object_id, fragment_id, shard_id, node_name)` | **Yes** — `object_id` is Snowflake | Every new object's fragments hit the tail Region. Highest-volume write table. |
| `part_fragments` | `(part_id, fragment_id, shard_id, node_name)` | **Yes** — `part_id` is Snowflake | Multipart uploads only, but still bursty. |
| `tasks` | `(id)` | **Yes** — Snowflake | Low volume, but task creation/update from every node. |
| `object_acls` | `(id)` | **Yes** — Snowflake | One row per object write. |
| `bucket_acls` | `(id)` | Low volume | Administrative only. |
| `notification_queue` | `(id)` | Yes | Only if notifications are enabled. |
| `kms_keys` | `(id)` | Low volume | Only with KMS. |
| `audit_log` | `(id, timestamp)` | Time range-partitioned → writes hit today's partition, which is itself a tail-hot Region | High write volume when audit is enabled. |
| `object_md` | `(bucket_id, obj_name_hash, status, id)` | **No** — the second column is a hash of the object name | Already spread; do not repartition. |
| `object_v_md` | `(bucket_id, obj_name_hash, version)` | **No** — hash second | Fine. |
| `dir_entries` | `(bucket_id, path_hash)` | **No** — hash second | Fine. |
| `catalog_*`, `iceberg_*` | composite, hash second | Mostly fine | `iceberg_commits`/`iceberg_scan_plans` have `commit_id`/`plan_id`; low volume. |

### 7.2 Cluster-level settings (one-time)

```sql
SET GLOBAL tidb_txn_mode = 'pessimistic';
SET GLOBAL tidb_enable_async_commit = ON;
SET GLOBAL tidb_enable_1pc = ON;             -- only for non-conflicting single-Region writes
SET GLOBAL tidb_enable_clustered_index = ON;
-- Optional: faster Region split/rebalance after large imports
SET GLOBAL tidb_scatter_region = ON;
```

`tidb_enable_1pc`/`async_commit` only help transactions that touch a single Region; the object-namespace path (`object_locks` + `object_md`) spans multiple keys and still uses 2PC. They are safe to enable and reduce latency for the many small metadata writes.

### 7.3 Placement policies (spread replicas across DCs)

Placement policies require the `dc` store labels from §4.1. Define them once:

```sql
-- 3 replicas, each in a different DC (needs >= 3 DCs).
CREATE PLACEMENT POLICY storefs_meta
  CONSTRAINTS = "[+dc]";

-- 2 DCs only: keep one replica in each, third anywhere.
-- CREATE PLACEMENT POLICY storefs_meta
--   CONSTRAINTS = "{+dc=dc1: 2, +dc=dc2: 1}";
```

Apply to every metadata table (safe to re-run; `EXPLAIN` and `SHOW PLACEMENT` verify):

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

> Placement policies are **not** a substitute for `location-labels`: define `location-labels: ["dc","host"]` in PD first, otherwise `+dc` matches nothing and the policy is a no-op. Check with `SHOW PLACEMENT FOR TABLE object_md;`.

### 7.4 Partitioning the hot tables (edit the CREATE TABLE, do it before data exists)

TiDB **cannot** convert a non-partitioned table to a partitioned one after creation, and `CREATE TABLE IF NOT EXISTS` silently keeps an existing table's shape. Therefore the production approach is to change the `CREATE TABLE` statements in `configs/init.sql` (or run a vetted copy) **on an empty cluster**.

Hash partitioning on the leading (monotonic) column spreads inserts across Regions and thus across Raft leaders in different DCs. TiDB requires every unique key to include all partition columns; the PKs below already do, so these are valid.

**`fragment_md`** — hash by `object_id`:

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

Use 16–64 partitions. More partitions = more even writes but more Region metadata; 32 is a good default for a large cluster. `part_fragments` is analogous:

```sql
PARTITION BY HASH (part_id) PARTITIONS 32
```

`tasks`, `object_acls`, `bucket_acls`, `notification_queue`, `kms_keys` (single-column `id` PK):

```sql
PARTITION BY HASH (id) PARTITIONS 16
```

**Do not** partition `object_md`, `object_v_md`, `dir_entries`, or `catalog_*`/`iceberg_*` by `id`/leading hash — their second column is already a hash and their lookups are `(bucket_id, obj_name_hash, …)`. Hash-partitioning by `bucket_id` only helps if there are many buckets; it can *hurt* single-bucket workloads by scattering the hot rows.

### 7.5 `audit_log`: keep range partitioning, pre-create partitions

`audit_log` is range-partitioned on `timestamp` because old data is dropped by partition (`DROP PARTITION` frees space instantly and avoids a huge `DELETE`). Two production adjustments:

1. **Pre-create partitions** far enough ahead. On an empty database the schema ships a single bootstrap partition; StoreFS adds today+next days at runtime, but pre-creating a quarter reduces DDL on the request path:

```sql
-- example: one partition per day for 90 days after bootstrap
ALTER TABLE audit_log ADD PARTITION (PARTITION p20261205 VALUES LESS THAN ('2026-12-06'));
ALTER TABLE audit_log ADD PARTITION (PARTITION p20261206 VALUES LESS THAN ('2026-12-07'));
-- ...repeat, or script it
```

2. **Run it with DDL privileges.** The audit service issues `ALTER TABLE … ADD/DROP PARTITION` at runtime; the DB user needs `ALTER` on `mydb.*` (already granted in §5).

If audit writes are very heavy and cross-DC latency is a problem, hash-partition the *current* partition by `id` is **not** possible together with range partitioning. The practical alternative is to enable `async-commit` (default above) and to accept a per-day hot Region; audit is not on the S3 data path.

### 7.6 Cross-DC commit latency

Measure before deciding how far to go:

```bash
ping -c 20 10.0.0.23        # TiKV in DC2
# Round-trip RTT within a DC: ~0.1–0.3 ms
# RTT between metro DCs:     ~0.5–2 ms
# RTT across regions:        ~20–100 ms (avoid synchronous metadata here)
```

Roughly, a 2PC commit costs ≈ 2× RTT between the TiDB server and the Raft leader plus the log-apply time. Guidance:

| Inter-DC RTT | Result |
|---|---|
| < 2 ms (same metro) | Multi-DC TiKV is fine; writes add ~1–4 ms. |
| 2–10 ms | Fine for metadata, but pin PD leader and Region leaders to the primary DC; keep StoreFS write traffic in that DC. |
| > 10 ms | Do **not** put TiKV replicas there for the write path. Use it as a read-only replica/DR copy (TiCDC), or accept higher write latency. |

PD-side knobs that help (pd-ctl config keys do **not** take the `schedule.` prefix):

```bash
PD=http://10.0.0.11:2379
# Move the PD leader into DC1 (member name from `member` output)
tiup ctl:v8.5.8 pd -u $PD member leader transfer pd-1
# Throttle leader eviction so a rebalance does not churn across DCs
tiup ctl:v8.5.8 pd -u $PD config set leader-schedule-limit 4
tiup ctl:v8.5.8 pd -u $PD config set region-schedule-limit 16
# Size = place leaders on stores with the most regions (fewer "hot" leaders)
tiup ctl:v8.5.8 pd -u $PD config set leader-schedule-policy size
```

Region leaders are also influenced by placement rules; with `CONSTRAINTS="[+dc]"` PD keeps the leader in a DC that holds a replica, and `leader-schedule-policy size` balances leader count rather than Region bytes. To bias leaders toward DC1, add an explicit location-policy or use `label-property` rejection in PD:

```bash
# Example: keep PD from placing the *witness* replica (if any) in DC1's busiest store
tiup ctl:v8.5.8 pd -u $PD config set label-property reject-leader dc dc3
```

### 7.7 Pre-split large tables after creation

Hash-partitioned tables are already split into one Region group **per partition**, so you do not pre-split them. Pre-splitting is for the remaining large, non-partitioned tables whose clustered PK is ordered (otherwise a fresh table is one Region and every read/write starts there until PD splits it lazily):

```sql
-- Composite clustered PK (bucket_id, path_hash): TiDB accepts a tuple range.
-- Replace 9223372036854775807 with your real maximum bucket_id (query
-- SELECT MAX(id) FROM buckets) and keep the upper path_hash at the max hex value.
SPLIT TABLE dir_entries BETWEEN (1, '') AND (9223372036854775807, 'ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff') REGIONS 32;
```

Template for any single-column integer PK in a hot table you chose **not** to hash-partition:

```sql
SPLIT TABLE <table> BETWEEN (0) AND (9223372036854775807) REGIONS 32;
```

Notes:

- `SPLIT TABLE … REGIONS n` does **not** apply to hash-partitioned tables — those tables are already split once per partition, so the statement is unnecessary (and on some TiDB versions reports an error).
- Run this right after `configs/init.sql`, before writing data. Splitting an empty table is cheap; splitting a large one triggers a compaction burst.
- Verify with `SHOW TABLE REGIONS` (Region count per table) and `SHOW STATS_META` (row estimates).

### 7.8 Summary: the DDL checklist

| Step | Where | When |
|---|---|---|
| Set `location-labels=["dc","host"]`, 3 replicas, `dc` label on every TiKV store | PD/TiKV config | Deployment |
| `tidb_txn_mode='pessimistic'`, `async-commit=ON`, `clustered_index=ON` | TiDB global | Bootstrap |
| `CREATE PLACEMENT POLICY storefs_meta CONSTRAINTS="[+dc]"` + `ALTER TABLE … PLACEMENT POLICY` | SQL | After schema, before data |
| Hash-partition `fragment_md`, `part_fragments`, `tasks`, `object_acls`, `bucket_acls`, `notification_queue`, `kms_keys` by their leading ID | **Modified `CREATE TABLE` in configs/init.sql** | **Before first boot** |
| Pre-create `audit_log` partitions | SQL | Bootstrap and periodically |
| Pre-split large tables | SQL | Right after schema |
| Keep `object_md`/`object_v_md`/`dir_entries` PKs unchanged | — | — |

---

## 8. Backup and DR

| Mechanism | What it protects | Cadence |
|---|---|---|
| **BR full backup** | Whole cluster snapshot to S3-compatible storage (can target a StoreFS bucket, but prefer independent storage) | Daily |
| **BR log backup (PITR)** | Point-in-time recovery to a second before an incident | Continuous, retained 7–14 days |
| **TiCDC → second TiDB cluster** | Cross-DC disaster recovery / read-only copy | Continuous |
| **Schema + config in Git** | Rebuild after total loss | On change |

```bash
# Full backup
tiup br backup full --pd "10.0.0.11:2379" \
  --storage "s3://tidb-backup/full-$(date +%F)" --send-credentials-to-tikv=true

# Log backup (PITR)
tiup br log start --task-name storefs-log \
  --pd "10.0.0.11:2379" --storage "s3://tidb-backup/log"
```

**A backup you have not restored is not a backup.** Run a quarterly restore drill into an isolated TiDB cluster and point a throwaway StoreFS node at it.

> StoreFS stores fragment *metadata* in TiDB but fragment *bytes* on node disks. Restoring TiDB alone recovers namespace and CRCs, not object data. Keep both backup plans; a TiDB restore must be consistent with the node disk snapshot taken at the same point in time.

---

## 9. Monitoring and Alerting

StoreFS exports its own metrics on `/metrics` (see the [Monitoring Guide](metrics.md)); TiDB must be monitored alongside it. Minimum alerts:

| Metric | Threshold | Meaning |
|---|---|---|
| `tidb_server_connections` | > 80% of `max-server-connections` | Pool exhaustion risk. |
| `tidb_server_tps_ops` / query duration p99 | Baseline +50% | Metadata latency regression. |
| `tikv_raftstore_region_count{type="leader"}` per store | Large imbalance | Hotspot or failed rebalance. |
| `tikv_raftstore_region_count{type="extra-peer"}` | > 0 for long | Placement policy not converging. |
| `pd_cluster_status{type="store_down_count"}` | ≥ 1 | A TiKV store is down. |
| `pd_cluster_status{type="region_health"}` | > 0 | Unhealthy Regions. |
| `tikv_engine_size_bytes` | > 75% of disk | Capacity. |
| `tikv_raftstore_proposal_duration` p99 | Jump after a DC change | Cross-DC latency increase. |

Use the official TiDB Grafana dashboards and overlay StoreFS node metrics in the same Grafana instance so object-level and metadata-level latency correlate.

---

## 10. Scaling and Upgrades

- **Add StoreFS nodes**: nothing to do in TiDB except connection headroom. Watch `tidb_server_connections`.
- **Add a TiDB server**: start it, add it to the DC-local LB. TiDB servers are stateless.
- **Add TiKV**: `tiup cluster scale-out`, then PD rebalances Regions automatically. Expect rebalance I/O; run outside peak hours.
- **Add PD**: scale out to 5 for better fault tolerance; PD membership change is online.
- **Upgrade**: `tiup cluster upgrade` performs a rolling restart. TiDB supports online DDL, so StoreFS startup migrations remain safe. Upgrade TiDB and StoreFS separately, and upgrade TiDB during a maintenance window because long DDL (partitioned table rewrites) can block.

---

## 11. Failure Runbook

| Scenario | Impact | Action |
|---|---|---|
| 1 TiKV store down (of 3 replicas) | No data loss; Regions re-elect leaders; some writes slow until recovery | Restart/investigate the store; PD self-heals. |
| Majority of TiKV stores unreachable | Writes fail; reads may fail | Restore the majority DC/network first. Never delete TiKV data to "fix" it. |
| 1 PD down | No impact (majority intact) | Restart; PD leader re-elects. |
| PD majority lost | New TSO stalls → all writes fail | Restore PD majority from remaining members; do not bootstrap a new PD cluster over existing TiKV. |
| TiDB server down | That DC's StoreFS nodes fail until reconnect | Point them at another DC-local TiDB server; keep LB health checks on `:10080`. |
| Metadata accidentally deleted | Recover from backup | Restore into a new TiDB cluster, validate, then repoint StoreFS. |
| Slow writes after DC change | Cross-DC RTT or leader in remote DC | Check `SHOW PLACEMENT`, `pd config show`, Region leader distribution. |

---

## 12. Appendix: Production Checklist

- [ ] TiDB v8.5 LTS (or v7.5 LTS), 3+ PD, 3+ TiKV, 2+ TiDB servers per DC.
- [ ] `replication.location-labels = ["dc","host"]`; every TiKV has a `dc` label.
- [ ] PD leader pinned to the primary DC; StoreFS nodes connect to a DC-local TiDB server.
- [ ] `tidb_txn_mode = pessimistic`, `clustered_index = ON`, `async-commit = ON`.
- [ ] Dedicated `storefs` DB user with `SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP` on `mydb.*`.
- [ ] `configs/init.sql` customized with hash partitions on `fragment_md`, `part_fragments`, `tasks`, `object_acls`, `bucket_acls`, `notification_queue`, `kms_keys` — applied **before the first boot**.
- [ ] `storefs_meta` placement policy created and applied to all metadata tables; `SHOW PLACEMENT` verified.
- [ ] `audit_log` partitions pre-created for the retention window.
- [ ] Non-partitioned large tables pre-split with `SPLIT TABLE … REGIONS` where they have an ordered PK; `SHOW TABLE REGIONS` verified.
- [ ] `max_open_conns × node count` under `max-server-connections`; alerting on `tidb_server_connections`.
- [ ] BR full + log backup running; restore drill completed in the last quarter.
- [ ] TiDB and StoreFS metrics on one Grafana with alerts for connections, Region health, and proposal latency.
- [ ] Seed admin password and AK/SK changed; DB password stored in a secret manager.

**[English](lakehouse.md)**

# StoreFS Lakehouse — Iceberg 湖仓分析

StoreFS 内置了完整的 **湖仓（Lakehouse）** 能力：基于 **Apache Iceberg** 的开放格式分析数据湖，支持 **Apache Iceberg table protocol v1/v2/v3**（表格式版本 1/2/3），通过标准 **Iceberg REST Catalog** 对外服务。一套 StoreFS 集群同时充当元数据控制面和 S3 对象存储数据面——直接对接 Apache Spark、Flink、Trino、DuckDB，无需外部 Hive Metastore、无需单独 S3。

---

## 快速了解

| 维度 | 说明 |
|------|------|
| **是什么** | 一套 StoreFS = Iceberg REST Catalog（元数据，`7946`）+ S3 兼容数据面（`8901`），自包含湖仓 |
| **怎么用** | 任意 Iceberg 引擎连 REST Catalog 建库建表读写；引擎把 Parquet 数据文件写到 S3 数据面 |
| **核心亮点** | 完整 Apache Iceberg REST 协议 v1，支持 Apache Iceberg table protocol v1/v2/v3（行级删除、Deletion Vector、Row Lineage） · 多 Catalog 隔离 · 动态 warehouse 桶解析 · 一键维护 · Web 控制台 · MCP 管理 |
| **对接引擎** | Spark / Flink / Trino / DuckDB（任意 Iceberg 客户端） |

### 快速开始（三步）

```bash
ADMIN=http://<host>:7946

# 1. 登录拿 token
TOKEN=$(curl -s -X POST "$ADMIN/api/auth/login" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<password>"}' \
  | python3 -c 'import sys,json;print(json.load(sys.stdin).get("token",""))')

# 2. 启用 Iceberg（自动创建 warehouse 桶）
curl -s -X POST "$ADMIN/api/iceberg/admin/enable" -H "Authorization: Bearer $TOKEN"

# 3. 用 Spark 连上建表读写（见下方 [配合 Apache Spark 使用]）
```

---

## 架构

```
┌────────────────────────────────────────────────────────────────┐
│                       Apache Spark / Flink / Trino               │
│                            (Iceberg engine client)               │
└───────────────┬────────────────────────────────┬────────────────┘
                │ 元数据 / 控制                    │ 数据 / 存储
                │ Iceberg REST Catalog           │ S3 兼容 API (SigV4)
                │ HTTP :7946 Bearer token        │ HTTP :8901
                ▼                                ▼
┌────────────────────────────────────────────────────────────────┐
│                          StoreFS Cluster                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Admin API :7946                                         │  │
│  │  /api/iceberg/{catalog}/v1/...  → Iceberg REST Catalog   │  │
│  │     namespaces · tables · views · config · create ·      │  │
│  │     commit · transactions · register · credentials/sign  │  │
│  │  /api/iceberg/admin/...        → 控制面 + 维护            │  │
│  └──────────────────────────────────────────────────────────┘  │
│           │ 原生写入路径（LazyDispatcherStore → 对象层）        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ S3 API :8901 (数据面)                                    │  │
│  │   s3://<warehouse-bucket>/<ns>/<table>/                  │  │
│  │     metadata/*.metadata.json · manifest-list · manifests │  │
│  │     data/*.parquet                                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│  TiDB 元数据：iceberg_catalogs · iceberg_tables ·            │
│                iceberg_table_heads · iceberg_commits · …       │
└────────────────────────────────────────────────────────────────┘
```

**关键机制**：
- **Commit 引擎**：幂等、恰好一次、原子 CAS 表头切换（并发提交返回 `409`，不会覆盖）。
- **多 Catalog 隔离**：每个 catalog 拥有独立 warehouse 根（`s3://bucket/prefix/`）。系统不存在隐式 catalog —— catalog 通过管理 API 显式创建，且各自固定自己的 warehouse 根。
- **动态 warehouse 桶解析**：`LazyDispatcherStore` 每次操作动态解析目标桶，切换 warehouse 无需重启。

---

## 设置

### 方式一：Admin API（curl）

见上方 [快速开始](#快速开始三步) 的第 1、2 步。启用后用 `PUT /api/iceberg/admin/config` 调整配置：

```json
{
  "enabled": true,
  "warehouse_bucket": "lakehouse",
  "default_namespace": "default",
  "idempotency_retention_days": 7,
  "orphan_grace_period_hours": 168
}
```

| 配置项 | 默认 | 说明 |
|-------|------|------|
| `warehouse_bucket` | `lakehouse` | 存放所有 Iceberg 元数据 + 数据文件的 S3 桶 |
| `default_namespace` | `default` | 默认命名空间 |
| `idempotency_retention_days` | `7` | 提交幂等记录保留天数 |
| `orphan_grace_period_hours` | `168`(7天) | 孤儿文件判定最小年龄 |

### 方式二：Web 控制台（推荐）

**1. 创建 warehouse 桶**

进入 **Bucket 管理** → **新建 Bucket**，填写：
- **Bucket 名称**：`lakehouse`（或你喜欢的名字）
- **存储策略**：可选，用默认即可
- 其他选项（加密/版本控制/对象锁）按需设置

**2. 启用 Iceberg 并关联该桶**

进入 **系统配置 → Iceberg**：
- 打开 **启用** 开关
- 在 **warehouse_bucket** 填入你刚建的桶名（如 `lakehouse`）
- 点击 **保存**

保存时后端会自动确保该桶存在；若桶由当前用户在 Web 控制台创建，Owner 即为你，权限正确。

**3. 在 Lakehouse 首页创建 Catalog**

进入 **Iceberg / Lakehouse** 页面：
- 在 catalog 下拉旁点击 **创建 Catalog**
- **Catalog 名称**：如 `lakehouse`（或自定义，如 `analytics`）
- **Warehouse**：填 `s3://lakehouse/`（指向 bucket）
- 确认后即可在此 catalog 下用 Spark 建库建表。

> **要点**：系统不存在隐式 `default` catalog，每个 catalog 都需显式创建，并固定自己的 warehouse 根。集群配置中的 `warehouse_bucket` 只用于 `POST /api/iceberg/admin/enable` 时自动创建默认桶，不代表任何 catalog。要让某个 warehouse bucket 可被 Spark 使用：建桶 → 创建一个 warehouse 指向该桶的 catalog。

### 多 Catalog

```bash
# 在任意可写桶上创建额外 catalog
curl -s -X POST "$ADMIN/api/iceberg/admin/catalogs" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"analytics","warehouse":"s3://analytics-wh/"}'
```

名称规则：小写 `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$`；已删除名称不复用。

### 删除 Catalog

只有 catalog 的 owner 或 `super_admin` 可以删除，且必须先清空该 catalog 下的所有 namespace（否则返回 `409`）：

```bash
# 1. 先删除 catalog 下的 namespace（加 force=true 会级联删除其中的表/视图）
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  "$ADMIN/api/iceberg/analytics/v1/namespaces/<ns>?force=true"

# 2. 删除 catalog
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  "$ADMIN/api/iceberg/admin/catalogs/analytics"
```

行为与约束：

| 项目 | 说明 |
|------|------|
| 权限 | 仅 catalog owner 或 `super_admin`；其他用户返回 `403` |
| 前置条件 | catalog 下仍有 namespace 时返回 `409`，需先全部删除 |
| 软删除 | 状态 `ACTIVE → DELETING → DELETED`，记录保留在 `iceberg_catalogs`，**名称永久不可复用** |
| 数据文件 | 仅删除元数据登记，不删除 warehouse 桶中的已有对象；如需释放空间请自行清理 |
| REST 访问 | 删除后 `/api/iceberg/{catalog}/v1/...` 不再可用（catalog 无法解析） |

Web 控制台：在 Lakehouse 首页选中 catalog 后点击 **删除 Catalog**（会提示先清空 namespace，确认后不可恢复）。MCP：`storefs_iceberg_delete_catalog(name="analytics")`。

---

## 配合 Apache Spark 使用

### Step 1 — 前置

完成 [设置](#设置)，确认 `GET /api/iceberg/{catalog}/v1/config` 返回所建 catalog 的 `warehouse-location`。

### Step 2 — 启动 Spark（Docker）

```bash
mkdir -p ~/spark-work/jars && cd ~/spark-work/jars
wget https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.5_2.12/1.6.1/iceberg-spark-runtime-3.5_2.12-1.6.1.jar
wget https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws-bundle/1.6.1/iceberg-aws-bundle-1.6.1.jar
```

> 缺少 `iceberg-aws-bundle` 会报 `ClassNotFound: S3FileIO`。

### Step 3 — `storefs.conf`

```properties
spark.sql.extensions=org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions
spark.sql.catalog.storefs=org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.storefs.type=rest
spark.sql.catalog.storefs.uri=http://<host>:7946/api/iceberg/<catalog>
spark.sql.catalog.storefs.header.Authorization=Bearer <PAT>
spark.sql.catalog.storefs.io-impl=org.apache.iceberg.aws.s3.S3FileIO

spark.sql.catalog.storefs.s3.endpoint=http://<host>:8901
spark.sql.catalog.storefs.s3.region=us-east-1
spark.sql.catalog.storefs.s3.path-style-access=true
spark.sql.catalog.storefs.s3.access-key-id=<access key>
spark.sql.catalog.storefs.s3.secret-access-key=<secret key>
spark.sql.catalog.storefs.s3.checksum-enabled=false
```

要点：
- `uri` 里的 `<catalog>` 是 StoreFS 侧 catalog 名（如 `lakehouse`），**不要带 `v1`**
- `header.Authorization` 携带**所有**请求的 Bearer token（读和写都需要）
- `s3.*` 指向 StoreFS S3 数据面（`8901`）；`IO-impl=S3FileIO`
- warehouse 无需设置——REST config 自动下发 `s3://lakehouse/`

### Step 4 — 启动并操作

```bash
sudo docker run -it --rm --name spark-iceberg -e AWS_REGION=us-east-1 \
  -v ~/spark-work:/opt/spark-work apache/spark:3.5.1 \
  /opt/spark/bin/spark-sql --properties-file /opt/spark-work/storefs.conf \
  --jars /opt/spark-work/jars/iceberg-spark-runtime-3.5_2.12-1.6.1.jar,/opt/spark-work/jars/iceberg-aws-bundle-1.6.1.jar
```

```sql
CREATE DATABASE storefs.sales;                       -- 建库（namespace）
USE storefs.sales;
CREATE TABLE orders (order_id BIGINT, customer STRING, amount DOUBLE,
  created_at TIMESTAMP) USING iceberg PARTITIONED BY (days(created_at));
INSERT INTO orders VALUES (1,'alice',19.9,TIMESTAMP '2026-08-01 10:00:00'),
  (2,'bob',42.5,TIMESTAMP '2026-08-02 11:30:00');
SELECT customer, sum(amount) FROM orders GROUP BY customer ORDER BY 2 DESC;
UPDATE orders SET amount = amount + 1 WHERE customer = 'alice';   -- 行级更新
DELETE FROM orders WHERE customer = 'bob';
```

### Step 5 — 验证（StoreFS 侧）

```bash
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/tables?namespace=sales"
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/tables/orders/snapshots?namespace=sales"
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/storage-usage"
```

---

## Iceberg REST Catalog（Apache Iceberg REST 协议 v1，支持 Apache Iceberg table protocol v1/v2/v3）

基础 URL：`http://<host>:7946/api/iceberg/{catalog}/v1/`。**所有 REST Catalog 路由都需要 `Authorization: Bearer <token>`**（与 Iceberg OpenAPI 的全局 security 声明一致），包括 `GET /v1/config`；读操作要求该 catalog warehouse 桶的 READ，写操作要求 WRITE。唯一的公开路由是 `GET /api/iceberg/health`（探针用，非规范端点）。

未认证返回 `401`、无权限返回 `403`，两者都是 Iceberg 规范形状的 JSON：`{"error":{"message":"…","type":"NotAuthorizedException","code":401|403}}`。

| 类别 | 端点 | 所需权限 |
|------|------|---------|
| 配置 | `GET /config` | READ |
| 命名空间 | `GET/POST /namespaces` · `GET/HEAD/DELETE /namespaces/{ns}` · `POST /namespaces/{ns}/properties` | 读 READ / 写 WRITE |
| 表 | `GET/POST /namespaces/{ns}/tables` · `GET/HEAD/POST/DELETE /namespaces/{ns}/tables/{t}` · `POST /tables/rename` · `POST /namespaces/{ns}/register` | 读 READ / 写 WRITE |
| 视图 | `GET/POST /namespaces/{ns}/views` · `GET/HEAD/POST/DELETE /namespaces/{ns}/views/{v}` · `POST /views/rename` | 读 READ / 写 WRITE |
| 提交/事务 | `POST /namespaces/{ns}/tables/{t}`(commit) · `POST /transactions/commit` | WRITE |
| 安全 | `GET .../credentials` · `POST .../sign` | READ |
| v2 扩展 | scan planning `POST /plan`、`GET/DELETE /plan/{id}`、`POST /tasks`、`POST /metrics` | READ |

---

## Iceberg v2（行级删除）

表格默认以 `format-version=2` 创建（也可在 properties 中显式设 `format-version: "1"` 创建 v1 表）。v2 表支持 **position deletes** 与 **equality deletes** 两类 delete 文件：

- **写入**：Spark/Flink/PyIceberg 通过 REST commit 提交 `add-snapshot` 时，可携带 delete manifest（`content=1`）及 position/equality delete 文件（`data_file.content=1/2`）；服务端按 v2 规格校验并推进 `last-sequence-number`。
- **序列号与适用规则**：manifest 条目支持 `ADDED` / `EXISTING` / `DELETED` 状态与 sequence number 继承；position delete 适用于同分区、`data_seq <= delete_seq` 且（若设置）`referenced_data_file` 匹配的数据文件；equality delete 适用于同分区或 unpartitioned spec 全局、且 `data_seq < delete_seq` 的数据文件。
- **扫描规划**：`POST /v1/namespaces/{ns}/tables/{t}/plan`、`/tasks` 返回 top-level `delete-files`（`content` 为 `position-deletes` / `equality-deletes`，含 `spec-id`、`partition`、`equality-ids`、`referenced-data-file` 等）以及每个 `file-scan-task` 的 `delete-file-references`（指向 `delete-files` 的 0-based 下标）。
- **原生查询**：Web/MCP 的 Iceberg 查询会应用 position/equality delete，过滤已删除行；delete 文件不可读时返回错误（fail-closed），不会静默返回已删数据。
- **维护**：`remove_orphan_files`、`drop table purge` 与存储用量统计均将 delete manifest / delete file 纳入可达集与分类（`delete_files` / `delete_bytes`）。
- **Spark MOR 示例**：建表后执行 `ALTER TABLE ... SET TBLPROPERTIES ('write.delete.mode'='merge-on-read', 'write.update.mode'='merge-on-read')`，再执行 `DELETE` / `UPDATE` 生成 delete 文件。
- **限制**：v2 表的新增 delete 文件仍由外部引擎（Spark/Flink/PyIceberg）写入；服务端尚未实现 v2 原生 Parquet/Avro position/equality delete 文件生成。v3 表已提供原生 Puffin DV Writer Admin API，详见下文。

---

## Iceberg v3（Row Lineage / Schema 默认值 / 原生加密 metadata）

v3 为渐进实现，以下区分已具备能力与明确限制：

- **表元数据**：可在建表 properties 中设置 `format-version: "3"` 创建/加载 v3 表；v3 metadata 必须包含 `next-row-id`（显式 `0` 保留，缺失或负数拒绝，不从 `last-column-id` 回填）；Snapshot 支持 `first-row-id`、`added-rows` 与可选 `key-id`。
- **Schema 与默认值**：schema 字段支持 `initial-default`（字段加入前历史记录投影，设置后不可修改）与 `write-default`（新写入未提供列时物化）；管理台/Admin API/MCP 会展示默认值、`doc`、`identifier-field-ids`、全部 partition specs（含 `default-spec-id`）、sort orders 与 `refs`（branches/tags）。
- **Manifest / Row Lineage**：支持 Iceberg v3 manifest 字段 `first_row_id`、`content_offset`、`content_size_in_bytes` 的 Avro 读写往返；Row Lineage 分配、两级继承、历史身份复用与唯一性校验等纯逻辑已实现并有单测（`internal/iceberg/rowlineage`），完整 Commit/Writer/Reader v3 强制校验仍按阶段推进。
- **Iceberg 原生加密 metadata**：`encryption-keys`、Snapshot `key-id`、DataFile/ManifestFile `key_metadata` 仅解析/透传，管理台与 MCP 展示 `key-id`（只读、不解密）；它与 StoreFS 对象层加密（at-rest / bucket SSE-C/SSE-KMS）相互独立，StoreFS 密钥元数据不写入 Iceberg 字段。
- **Deletion Vectors（DV/Puffin）**：已接入 REST `/plan`、原生查询与维护链路（`SnapshotGraph`/orphan/purge/storage usage）。`/plan` 输出 `file-format=puffin`、`content-offset`、`content-size-in-bytes`、`referenced-data-file`；DV 存在时按规范替代 target 的全部适用 legacy position delete，并严格校验覆盖关系；Puffin blob 边界、CRC、64-bit position、binding 校验失败均 fail-closed。外部标准 DV（无 StoreFS identity binding）默认 strict 拒绝；可通过表属性 `storefs.dv.identity-policy=iceberg-stage1` 显式开启 `Stage1Only` 兼容读取（仅 Iceberg applicability 与 Puffin/legacy 完整性校验，不提供 StoreFS generation/overwrite 保护）。已用 Spark 4.1.4 + Iceberg 1.12.0 真实外部 DV fixture 验证消费路径。
- **原生 DV Writer（v3）**：已提供 Admin API 为 v3 表原生生成 Puffin deletion vector 并原子提交（详见“原生 v3 Deletion Vector Admin API”）。当前输入为 live data file + 行位置（不支持由 SQL 谓词/服务端 SQL DELETE 自动生成），只生成 DV/Puffin 不生成 equality delete 文件；已有 unbound 外部 DV 不会被重新绑定（返回 `UnboundExistingDV`）；需要对象层支持 generation-pinned read 与 canonical 对象锁路径，否则 capability unsupported；CAS 冲突返回 409 且不做服务端自动重试；v2 表新增 delete 文件仍由外部引擎写入；不支持 v4（root manifest、`_last_updated_timestamp`、file/vector 类型等）。

---


### 原生 v3 Deletion Vector Admin API

v3 表可通过 Admin API 原生生成 Puffin deletion vector（不依赖外部引擎）：

- 端点：`POST /api/iceberg/admin/tables/{name}/delete-vector?namespace=<ns>&catalog=<cat>`，需要 warehouse 桶 WRITE 权限；
- 请求体：
  ```json
  {"dry_run": true, "operation_id": "uuid", "targets": [{"data_file": "s3://...", "positions": [0, 2]}]}
  ```
  `dry_run=true`（默认安全预览）仅做完整只读规划/合并预览，不写 Puffin/Manifest/Metadata、不创建幂等记录、不推进 head；`execute`（`dry_run=false`）必须提供 `operation_id`，缺失返回 400；
- 行为：校验 target 为 parent snapshot 的 live data file 且 position 在 `record_count` 范围内、拒绝重复/越界/空请求；读取 parent snapshot 的实际有效删除语义（已有 bound DV 以 DV 为权威，无 DV 时合并适用 legacy position delete），加上 requested positions 生成新的不可变 Puffin 文件（单 Puffin 多 blob/多 spec），写入 StoreFS identity binding；按 Iceberg v3 manifest rewrite 语义重写受影响 delete manifest，保持 EXISTING/DELETED/ADDED 身份与 sequence/file-sequence 语义，并完成 Row Lineage A/B 分配与完整 Snapshot Summary；多 target 原子提交（任一 target 失败不发布部分结果）；使用对象锁 + generation 重验 + metadata head CAS（事务内 `HeadTransitionTx`）；失败/未发布产物由 orphan grace 清理；
- 已有 unbound 外部 DV 不会被重新绑定为当前 StoreFS generation，返回 `UnboundExistingDV`（即使表配置 `iceberg-stage1`）；identity 能力不可用时返回 503；
- 幂等：同一 `operation_id` + 相同请求语义返回原提交结果（即使 head 已推进）；不同语义返回 409；no-op 返回 HTTP 200 `changed=false`，不产生 snapshot 与幂等记录。

---

## 湖仓维护

所有操作安全设计，均支持 `dry_run` 先预览。运维也可用 MCP 工具一键执行。

| 操作 | 端点 | 行为 |
|------|------|------|
| 过期快照 | `POST /admin/tables/{t}/expire?namespace=<ns>` | refs 感知：保留 main/分支/标签 + 祖先链 + 最近 N 个；仅删不可达快照，CAS 推进后清理 manifest-list |
| 清理孤儿文件 | `POST /admin/tables/{t}/orphan?namespace=<ns>` | 不被保留快照引用 且 年龄 > 宽限期(默认7天)；无法构建可达集则 fail-closed |
| 元数据压缩 | `POST /admin/tables/{t}/compact-metadata?namespace=<ns>` | 元数据链重写为单个新文件，CAS 成功后清理旧 metadata-log |

```bash
# 示例：dry-run 查看候选，再执行
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"retain_last":5,"dry_run":true}' "$ADMIN/api/iceberg/admin/tables/orders/expire?namespace=sales"
```

---

## Web 管理控制台

| 页面 | 路由 | 角色 |
|------|------|------|
| Iceberg 配置 | `/system-config/iceberg` | super_admin |
| Lakehouse 首页（catalogs + namespaces） | `/iceberg` | 已认证 |
| 表列表 | `/iceberg/namespaces/:ns/tables` | 已认证 |
| 表详情 | `/iceberg/namespaces/:ns/tables/:table` | 已认证 |

功能：Iceberg 配置开关与 warehouse 桶关联（见 [设置-方式二](#方式二web-控制台推荐)）、`scan_plan_retention_hours` 配置、catalog 创建与删除、命名空间下钻为表列表（展示真实 `v1/v2/v3` format version 与 v3 `next-row-id`）、表详情包含：
- 表元数据摘要（format-version、last-sequence-number、next-row-id、current snapshot、default spec、properties）；
- Schema（含 `initial-default`/`write-default`/`doc`、嵌套类型、identifier-field-ids）、全部 partition specs（标记 default spec）、sort orders、Refs（branches/tags）与 Iceberg 原生 `encryption-keys`（只读）；
- 快照历史：v2 delete 统计（data/delete/position/equality 文件与记录数）、v3 `first-row-id`/`added-rows`/`key-id`、展开查看 manifest-list 与完整 summary、refs；
- 存储用量：data / delete / metadata / total 的字节数与文件数（含 delete 文件分类）；
- Maintenance 面板（Expire Snapshots / Remove Orphan Files / Compact Metadata，支持 Dry Run 预览与二次确认执行）与 Commit History（head generation、commit 列表）。

---

## MCP 湖仓工具

配置好 [MCP server](mcp.md) 后，可用自然语言管理湖仓：`storefs_iceberg_get_status` / `enable` / `disable` / `get_config` / `set_config` / `list|get|create|delete_catalog` / `list_namespaces` / `list_tables` / `get_table` / `get_schema` / `list_snapshots` / `list_commits` / `storage_usage` / `expire_snapshots` / `remove_orphan_files` / `compact_metadata` / `query`。

其中 `storefs_iceberg_list_tables` / `get_schema` / `list_snapshots` 会展示 v2/v3 字段（format version、`next-row-id`、schema 默认值、partition specs/sort orders/refs、v2 delete 统计、v3 `first-row-id`/`added-rows`/`key-id` 等）；`get_config`/`set_config` 支持 `scan_plan_retention_hours`。`storefs_iceberg_query` 已应用 v2 position/equality deletes 与 v3 DV/Puffin（外部无 StoreFS binding 的 DV 需显式 `storefs.dv.identity-policy=iceberg-stage1` 兼容策略读取，默认 strict 拒绝）。v3 表已提供原生 `storefs_iceberg_delete_vector` / Admin API 生成 Puffin DV（基于 live data file+positions；unbound existing DV 拒绝）；v2 表的新增 delete 文件仍由外部引擎写入。

示例：
> "Create a catalog 'analytics' on warehouse 's3://analytics-wh/'" → `storefs_iceberg_create_catalog(...)`
>
> "Dry-run expire old snapshots of sales.orders keeping 3" → `storefs_iceberg_expire_snapshots(namespace="sales", table="orders", retain_last=3, dry_run=true)`

---

## 故障排查

| 症状 | 处理 |
|------|------|
| 连 `:7946` 被拒 | StoreFS 未启动 / IP 端口错；检查 `storefs.conf` 的 `uri` |
| 建表 `401` | `header.Authorization` 过期；重新登录更新 token |
| `ClassNotFound: S3FileIO` | `--jars` 缺 `iceberg-aws-bundle` |
| 写数据失败 | `s3.access-key-id/secret` 缺失或桶无写权限 |
| `checksum`/`400` | 设 `spark.sql.catalog.storefs.s3.checksum-enabled=false` |
| `warehouse-location` 不匹配 | `GET /api/iceberg/{catalog}/v1/config` 返回的 `warehouse-location` 与 catalog 的 warehouse 根一致（如 `s3://lakehouse/`） |
| 引擎版本不匹配 | Iceberg runtime jar 与 Spark 版本匹配（3.5→1.6.x） |
| 维护返回 `409` | 并发提交推进了表头；重试 |
**[查看中文版](lakehouse_cn.md)**

# StoreFS Lakehouse — Iceberg Lakehouse Analytics

StoreFS ships a complete **Lakehouse** capability: an open-format analytics data lake built on **Apache Iceberg**, supporting **Apache Iceberg table protocol v1/v2/v3** (table format versions 1, 2, and 3), served through a standards-compliant **Iceberg REST Catalog**. A single StoreFS cluster acts as both the metadata control plane and the S3 object-storage data plane — connect Apache Spark, Flink, Trino, or DuckDB directly, with no external Hive Metastore and no separate S3.

---

## At a Glance

| Dimension | Description |
|-----------|-------------|
| **What it is** | One StoreFS = Iceberg REST Catalog (metadata, `7946`) + S3-compatible data plane (`8901`), a self-contained lakehouse |
| **How to use** | Any Iceberg engine connects to the REST Catalog to create databases/tables and read/write; engines write Parquet data files to the S3 data plane |
| **Highlights** | Full Apache Iceberg REST protocol v1 supporting Apache Iceberg table protocol v1/v2/v3 (row-level deletes, deletion vectors, Row Lineage) · Multi-catalog isolation · Dynamic warehouse-bucket resolution · One-click maintenance · Web console · MCP management |
| **Engines** | Spark / Flink / Trino / DuckDB (any Iceberg client) |

### Quick Start (three steps)

```bash
ADMIN=http://<host>:7946

# 1. Log in to get a token
TOKEN=$(curl -s -X POST "$ADMIN/api/auth/login" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<password>"}' \
  | python3 -c 'import sys,json;print(json.load(sys.stdin).get("token",""))')

# 2. Enable Iceberg (auto-creates the warehouse bucket)
curl -s -X POST "$ADMIN/api/iceberg/admin/enable" -H "Authorization: Bearer $TOKEN"

# 3. Connect Spark to create tables and read/write (see Using with Apache Spark below)
```

---

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                       Apache Spark / Flink / Trino               │
│                            (Iceberg engine client)               │
└───────────────┬────────────────────────────────┬────────────────┘
                │ Metadata / control             │ Data / storage
                │ Iceberg REST Catalog           │ S3-compatible API (SigV4)
                │ HTTP :7946 Bearer token        │ HTTP :8901
                ▼                                ▼
┌────────────────────────────────────────────────────────────────┐
│                          StoreFS Cluster                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Admin API :7946                                         │  │
│  │  /api/iceberg/{catalog}/v1/...  → Iceberg REST Catalog   │  │
│  │     namespaces · tables · views · config · create ·      │  │
│  │     commit · transactions · register · credentials/sign  │  │
│  │  /api/iceberg/admin/...        → control plane + maint.  │  │
│  └──────────────────────────────────────────────────────────┘  │
│           │ Native write path (LazyDispatcherStore → object)   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ S3 API :8901 (data plane)                                │  │
│  │   s3://<warehouse-bucket>/<ns>/<table>/                  │  │
│  │     metadata/*.metadata.json · manifest-list · manifests │  │
│  │     data/*.parquet                                       │  │
│  └──────────────────────────────────────────────────────────┘  │
│  TiDB metadata: iceberg_catalogs · iceberg_tables ·           │
│                  iceberg_table_heads · iceberg_commits · …      │
└────────────────────────────────────────────────────────────────┘
```

**Key mechanisms**:
- **Commit engine**: idempotent, exactly-once, atomic CAS head transition (concurrent commits get `409`, never overwritten).
- **Multi-catalog isolation**: each catalog owns an independent warehouse root (`s3://bucket/prefix/`). There is no implicit catalog — catalogs are created explicitly via the admin API and each pins its own warehouse root.
- **Dynamic warehouse-bucket resolution**: `LazyDispatcherStore` resolves the target bucket on every operation — switching warehouses requires no restart.

---

## Setup

### Method 1 — Admin API (curl)

See [Quick Start](#quick-start-three-steps) steps 1–2. After enabling, adjust the configuration with `PUT /api/iceberg/admin/config`:

```json
{
  "enabled": true,
  "warehouse_bucket": "lakehouse",
  "default_namespace": "default",
  "idempotency_retention_days": 7,
  "orphan_grace_period_hours": 168
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `warehouse_bucket` | `lakehouse` | The S3 bucket that stores all Iceberg metadata + data files |
| `default_namespace` | `default` | Default namespace |
| `idempotency_retention_days` | `7` | How long commit idempotency records are kept |
| `orphan_grace_period_hours` | `168` (7 days) | Minimum age before a file is considered an orphan |

### Method 2 — Web Console (recommended)

**1. Create the warehouse bucket**

Go to **Bucket Management** → **New Bucket** and fill in:
- **Bucket name**: `lakehouse` (or any name you like)
- **Storage policy**: optional, the default is fine
- Other options (encryption / versioning / object lock) as needed

**2. Enable Iceberg and link this bucket**

Go to **System Config → Iceberg**:
- Turn on **Enabled**
- Set **warehouse_bucket** to the bucket you just created (e.g. `lakehouse`)
- Click **Save**

On save, the backend automatically ensures the bucket exists; if you created it in the Web console, you are its owner and the permissions are correct.

**3. Create a Catalog on the Lakehouse home page**

Go to the **Iceberg / Lakehouse** page:
- Click **Create Catalog** next to the catalog dropdown
- **Catalog name**: e.g. `lakehouse` (or custom, e.g. `analytics`)
- **Warehouse**: `s3://lakehouse/` (pointing at the bucket)
- Confirm — you can now create databases/tables under this catalog with Spark.

> **Key point**: There is no implicit `default` catalog. Every catalog is created explicitly and its warehouse root is pinned at creation. The cluster-wide `warehouse_bucket` config only names the bucket that `POST /api/iceberg/admin/enable` auto-creates; it does not map to any catalog. To use a warehouse bucket with Spark: create the bucket → create a catalog whose warehouse points at that bucket.

### Multi-catalog

```bash
# Create an additional catalog on any bucket you can write
curl -s -X POST "$ADMIN/api/iceberg/admin/catalogs" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"analytics","warehouse":"s3://analytics-wh/"}'
```

Naming rules: lowercase `^[a-zA-Z][a-zA-Z0-9_-]{0,63}$`; deleted names are never reused.

### Delete a catalog

Only the catalog owner or a `super_admin` can delete a catalog, and all namespaces under it must be removed first (otherwise the API returns `409`):

```bash
# 1. Remove every namespace under the catalog first (force=true cascades tables/views)
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  "$ADMIN/api/iceberg/analytics/v1/namespaces/<ns>?force=true"

# 2. Delete the catalog
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" \
  "$ADMIN/api/iceberg/admin/catalogs/analytics"
```

Behavior and constraints:

| Aspect | Detail |
|--------|--------|
| Permission | Catalog owner or `super_admin` only; other users get `403` |
| Precondition | Returns `409` while any namespace remains; delete them all first |
| Soft delete | Status `ACTIVE → DELETING → DELETED`; the row stays in `iceberg_catalogs` and **the name can never be reused** |
| Data files | Only metadata is removed; existing objects in the warehouse bucket are untouched — clean them up yourself to reclaim space |
| REST access | After deletion `/api/iceberg/{catalog}/v1/...` stops working (catalog can no longer be resolved) |

Web console: select the catalog on the Lakehouse home page and click **Delete Catalog** (it warns you to empty namespaces first; the confirmation is irreversible). MCP: `storefs_iceberg_delete_catalog(name="analytics")`.

---

## Using with Apache Spark

### Step 1 — Prerequisites

Complete [Setup](#setup) and confirm `GET /api/iceberg/{catalog}/v1/config` returns the `warehouse-location` of the catalog you created.

### Step 2 — Start Spark (Docker)

```bash
mkdir -p ~/spark-work/jars && cd ~/spark-work/jars
wget https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.5_2.12/1.6.1/iceberg-spark-runtime-3.5_2.12-1.6.1.jar
wget https://repo1.maven.org/maven2/org/apache/iceberg/iceberg-aws-bundle/1.6.1/iceberg-aws-bundle-1.6.1.jar
```

> Missing `iceberg-aws-bundle` results in `ClassNotFound: S3FileIO`.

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

Key points:
- `<catalog>` in `uri` is the StoreFS-side catalog name (e.g. `lakehouse`); **do not include `v1`**
- `header.Authorization` carries the Bearer token for **all** requests (reads and writes)
- `s3.*` point at the StoreFS S3 data plane (`8901`); `io-impl=S3FileIO`
- No warehouse setting needed — the REST config pushes `s3://lakehouse/`

### Step 4 — Start and operate

```bash
sudo docker run -it --rm --name spark-iceberg -e AWS_REGION=us-east-1 \
  -v ~/spark-work:/opt/spark-work apache/spark:3.5.1 \
  /opt/spark/bin/spark-sql --properties-file /opt/spark-work/storefs.conf \
  --jars /opt/spark-work/jars/iceberg-spark-runtime-3.5_2.12-1.6.1.jar,/opt/spark-work/jars/iceberg-aws-bundle-1.6.1.jar
```

```sql
CREATE DATABASE storefs.sales;                       -- create database (namespace)
USE storefs.sales;
CREATE TABLE orders (order_id BIGINT, customer STRING, amount DOUBLE,
  created_at TIMESTAMP) USING iceberg PARTITIONED BY (days(created_at));
INSERT INTO orders VALUES (1,'alice',19.9,TIMESTAMP '2026-08-01 10:00:00'),
  (2,'bob',42.5,TIMESTAMP '2026-08-02 11:30:00');
SELECT customer, sum(amount) FROM orders GROUP BY customer ORDER BY 2 DESC;
UPDATE orders SET amount = amount + 1 WHERE customer = 'alice';   -- row-level update
DELETE FROM orders WHERE customer = 'bob';
```

### Step 5 — Verify (StoreFS side)

```bash
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/tables?namespace=sales"
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/tables/orders/snapshots?namespace=sales"
curl -s -H "Authorization: Bearer $TOKEN" "$ADMIN/api/iceberg/admin/storage-usage"
```

---

## Iceberg REST Catalog (Apache Iceberg REST protocol v1; supports Apache Iceberg table protocol v1/v2/v3)

Base URL: `http://<host>:7946/api/iceberg/{catalog}/v1/`. **Every REST Catalog route requires `Authorization: Bearer <token>`** (matching the global security requirement in the Iceberg OpenAPI), including `GET /v1/config`. Reads require READ on the catalog's warehouse bucket; writes require WRITE. The only public route is `GET /api/iceberg/health` (an operational probe, not part of the spec).

Unauthenticated requests return `401`, insufficient permission returns `403`; both carry a spec-shaped JSON body: `{"error":{"message":"…","type":"NotAuthorizedException","code":401|403}}`.

| Category | Endpoints | Required permission |
|----------|-----------|---------------------|
| Config | `GET /config` | READ |
| Namespaces | `GET/POST /namespaces` · `GET/HEAD/DELETE /namespaces/{ns}` · `POST /namespaces/{ns}/properties` | READ to read, WRITE to write |
| Tables | `GET/POST /namespaces/{ns}/tables` · `GET/HEAD/POST/DELETE /namespaces/{ns}/tables/{t}` · `POST /tables/rename` · `POST /namespaces/{ns}/register` | READ to read, WRITE to write |
| Views | `GET/POST /namespaces/{ns}/views` · `GET/HEAD/POST/DELETE /namespaces/{ns}/views/{v}` · `POST /views/rename` | READ to read, WRITE to write |
| Commit / transactions | `POST /namespaces/{ns}/tables/{t}`(commit) · `POST /transactions/commit` | WRITE |
| Security | `GET .../credentials` · `POST .../sign` | READ |
| v2 extras | scan planning `POST /plan`, `GET/DELETE /plan/{id}`, `POST /tasks`, `POST /metrics` | READ |

---

## Iceberg v2 (row-level deletes)

Tables are created with `format-version=2` by default (pass `format-version: "1"` in properties to create a v1 table). v2 tables support both **position deletes** and **equality deletes**:

- **Writes**: Spark/Flink/PyIceberg commits via the REST catalog may submit `add-snapshot` with delete manifests (`content=1`) and position/equality delete files (`data_file.content=1/2`); the server validates the update and advances `last-sequence-number`.
- **Sequence numbers and applicability**: manifest entries support `ADDED` / `EXISTING` / `DELETED` statuses and sequence-number inheritance. Position deletes apply to data files in the same partition with `data_seq <= delete_seq` (and matching `referenced_data_file` when set); equality deletes apply to data files in the same partition (or globally for an unpartitioned delete spec) with `data_seq < delete_seq`.
- **Scan planning**: `POST /v1/namespaces/{ns}/tables/{t}/plan` and `/tasks` return a top-level `delete-files` array (`content` is `position-deletes` or `equality-deletes`, including `spec-id`, `partition`, `equality-ids`, `referenced-data-file`, etc.) and each `file-scan-task` carries `delete-file-references` (0-based indices into `delete-files`).
- **Native query**: the Web/MCP Iceberg query path applies position/equality deletes and filters out deleted rows. An unreadable delete file fails the request (fail-closed) rather than silently returning deleted rows.
- **Maintenance**: `remove_orphan_files`, `drop table purge`, and storage usage account for delete manifests/files in reachability and classification (`delete_files` / `delete_bytes`).
- **Spark MOR example**: after creating the table, run `ALTER TABLE ... SET TBLPROPERTIES ('write.delete.mode'='merge-on-read', 'write.update.mode'='merge-on-read')`, then run `DELETE` / `UPDATE` to produce delete files.
- **Limitations**: new delete files for v2 tables are still written by external engines (Spark/Flink/PyIceberg); the server has not implemented native v2 Parquet/Avro position/equality delete file generation. v3 tables have a native Puffin DV Writer Admin API (see below).

---

## Iceberg v3 (Row Lineage / Schema Defaults / Native Encryption Metadata)

v3 support is incremental; capabilities and explicit limits:

- **Table metadata**: create/load v3 tables via `properties.format-version: "3"`; v3 metadata requires `next-row-id` (explicit `0` is preserved; missing/negative values are rejected; never backfilled from `last-column-id`); snapshots support `first-row-id`, `added-rows` and optional `key-id`.
- **Schema & defaults**: fields support `initial-default` (historical projection for rows written before the field existed; immutable) and `write-default` (materialized when new writes omit the column). Admin API/Web/MCP expose defaults, `doc`, `identifier-field-ids`, all partition specs (with `default-spec-id`), sort orders and `refs` (branches/tags).
- **Manifest / Row Lineage**: Avro round-trips Iceberg v3 manifest fields `first_row_id`, `content_offset`, `content_size_in_bytes`; Row Lineage allocation, two-level inheritance, historical identity reuse and uniqueness checks are implemented as pure logic with unit tests (`internal/iceberg/rowlineage`); full Commit/Writer/Reader v3 enforcement is still being rolled out by phase.
- **Iceberg native encryption metadata**: `encryption-keys`, Snapshot `key-id`, DataFile/ManifestFile `key_metadata` are parsed/passed through opaquely and displayed read-only by Web/MCP (`key-id`, no decryption); this is independent of StoreFS object-level encryption (at-rest / bucket SSE-C/SSE-KMS); StoreFS key metadata is never written into Iceberg fields.
- **Deletion Vectors (DV/Puffin)**: wired into REST `/plan`, native query and maintenance (`SnapshotGraph`/orphan/purge/storage usage). `/plan` emits `file-format=puffin`, `content-offset`, `content-size-in-bytes` and `referenced-data-file`; when a DV applies it replaces all applicable legacy position deletes for the target and coverage is strictly validated; Puffin blob bounds, CRC, 64-bit positions and binding validation fail closed. Standard external DVs without a StoreFS identity binding are rejected by default (strict); set table property `storefs.dv.identity-policy=iceberg-stage1` to explicitly opt into `Stage1Only` compatibility (Iceberg applicability + Puffin/legacy integrity checks only; no StoreFS generation/overwrite protection). Consumption was verified against a real Spark 4.1.4 + Iceberg 1.12.0 external DV fixture.
- **Native DV Writer (v3)**: an Admin API is available to natively generate Puffin deletion vectors for v3 tables and commit atomically (see "Native v3 Deletion Vector Admin API"). Input is currently live data files + row positions (no SQL predicate/server-side SQL DELETE generation); it generates only DV/Puffin, not equality delete files; existing unbound external DVs are never rebound (returns `UnboundExistingDV`); a backend supporting generation-pinned reads and canonical object-lock paths is required, otherwise capability unsupported; CAS conflicts return 409 with no server-side automatic retry; new delete files for v2 tables are still written by external engines; v4 (root manifest, `_last_updated_timestamp`, file/vector types, etc.) is not supported.

---


### Native v3 Deletion Vector Admin API

v3 tables can natively generate Puffin deletion vectors through the Admin API (no external engine required):

- Endpoint: `POST /api/iceberg/admin/tables/{name}/delete-vector?namespace=<ns>&catalog=<cat>`, requires WRITE permission on the warehouse bucket;
- Request body:
  ```json
  {"dry_run": true, "operation_id": "uuid", "targets": [{"data_file": "s3://...", "positions": [0, 2]}]}
  ```
  `dry_run=true` performs a full read-only plan/merge preview without writing Puffin/Manifest/Metadata objects, idempotency records or advancing the head; `execute` (`dry_run=false`) requires `operation_id` (missing -> 400);
- Behavior: validates targets are live data files in the parent snapshot and positions are within `record_count`; rejects duplicates/out-of-range/empty requests; derives parent effective delete semantics (existing bound DV is authoritative; without DV merges applicable legacy position deletes), adds requested positions and writes an immutable Puffin file (multi-blob/multi-spec) with StoreFS identity binding; rewrites affected delete manifests with Iceberg v3 EXISTING/DELETED/ADDED identity and sequence/file-sequence semantics; performs Row Lineage A/B assignment and complete Snapshot Summary; multi-target atomic commit (no partial publication on any target failure); uses canonical object locks + generation revalidation + metadata head CAS (`HeadTransitionTx`); unpublished artifacts are reclaimed by orphan grace cleanup;
- Existing unbound external DVs are never rebound to current StoreFS generation and return `UnboundExistingDV` (even with `iceberg-stage1`); unavailable identity capability returns 503;
- Idempotency: same `operation_id` + same request semantics returns the original commit result even if the head advanced; different semantics returns 409; no-op returns HTTP 200 `changed=false` without creating a snapshot or idempotency record.

---

## Lakehouse Maintenance

All operations are safe by design and support `dry_run` to preview first. Operators can also run them one-click via the MCP tools.

| Operation | Endpoint | Behavior |
|-----------|----------|----------|
| Expire snapshots | `POST /admin/tables/{t}/expire?namespace=<ns>` | Refs-aware: keeps main/branches/tags + ancestor chain + latest N; deletes only unreachable snapshots, then prunes manifest-lists after the CAS advance |
| Remove orphan files | `POST /admin/tables/{t}/orphan?namespace=<ns>` | Files not referenced by retained snapshots AND older than the grace period (default 7 days); fail-closed if the reachable set cannot be built |
| Compact metadata | `POST /admin/tables/{t}/compact-metadata?namespace=<ns>` | Rewrites the metadata chain into a single new file; prunes old metadata-log after the CAS advance |

```bash
# Example: dry-run to preview candidates, then execute
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"retain_last":5,"dry_run":true}' "$ADMIN/api/iceberg/admin/tables/orders/expire?namespace=sales"
```

---

## Web Admin Console

| Page | Route | Role |
|------|-------|------|
| Iceberg config | `/system-config/iceberg` | super_admin |
| Lakehouse home (catalogs + namespaces) | `/iceberg` | authenticated |
| Table list | `/iceberg/namespaces/:ns/tables` | authenticated |
| Table detail | `/iceberg/namespaces/:ns/tables/:table` | authenticated |

Features: Iceberg config toggle and warehouse-bucket linking (see [Setup – Method 2](#method-2--web-console-recommended)), `scan_plan_retention_hours` config, catalog creation and deletion, namespace drill-down to table lists (real `v1/v2/v3` format version and v3 `next-row-id`), table detail with:
- metadata summary (format-version, last-sequence-number, next-row-id, current snapshot, default spec, properties);
- Schema (with `initial-default`/`write-default`/`doc`, nested types, identifier-field-ids), all partition specs (default spec marked), sort orders, refs (branches/tags) and Iceberg native `encryption-keys` (read-only);
- snapshot history: v2 delete stats (data/delete/position/equality files and records), v3 `first-row-id`/`added-rows`/`key-id`, expandable manifest-list + full summary, refs;
- storage usage: data / delete / metadata / total bytes and file counts (delete files classified separately);
- Maintenance panel (Expire Snapshots / Remove Orphan Files / Compact Metadata with dry-run preview and confirmation) and Commit History (head generation, commits).

---

## MCP Lakehouse Tools

With the [MCP server](mcp.md) configured, manage the lakehouse in natural language: `storefs_iceberg_get_status` / `enable` / `disable` / `get_config` / `set_config` / `list|get|create|delete_catalog` / `list_namespaces` / `list_tables` / `get_table` / `get_schema` / `list_snapshots` / `list_commits` / `storage_usage` / `expire_snapshots` / `remove_orphan_files` / `compact_metadata` / `query`.

`storefs_iceberg_list_tables` / `get_schema` / `list_snapshots` expose v2/v3 fields (format version, `next-row-id`, schema defaults, partition specs/sort orders/refs, v2 delete stats, v3 `first-row-id`/`added-rows`/`key-id`, etc.); `get_config`/`set_config` support `scan_plan_retention_hours`. `storefs_iceberg_query` now applies both v2 position/equality deletes and v3 DV/Puffin (external DVs without StoreFS binding require the explicit `storefs.dv.identity-policy=iceberg-stage1` compatibility policy; strict is the default). v3 tables have native `storefs_iceberg_delete_vector` / Admin API for Puffin DV generation (based on live data files + positions; unbound existing DVs are rejected); new delete files for v2 tables are still written by external engines.

Examples:
> "Create a catalog 'analytics' on warehouse 's3://analytics-wh/'" → `storefs_iceberg_create_catalog(...)`
>
> "Dry-run expire old snapshots of sales.orders keeping 3" → `storefs_iceberg_expire_snapshots(namespace="sales", table="orders", retain_last=3, dry_run=true)`

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Cannot connect to `:7946` | StoreFS not started / wrong IP or port; check `uri` in `storefs.conf` |
| `401` on create table | `header.Authorization` expired; re-login and update the token |
| `ClassNotFound: S3FileIO` | Missing `iceberg-aws-bundle` in `--jars` |
| Write data fails | `s3.access-key-id`/`secret` missing or no write permission on the bucket |
| `checksum`/`400` | Set `spark.sql.catalog.storefs.s3.checksum-enabled=false` |
| `warehouse-location` mismatch | `GET /api/iceberg/{catalog}/v1/config` must match the catalog's warehouse root (e.g. `s3://lakehouse/`) |
| Engine version mismatch | Iceberg runtime jar must match the Spark version (3.5 → 1.6.x) |
| Maintenance returns `409` | A concurrent commit advanced the head; retry |
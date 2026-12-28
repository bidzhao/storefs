**[查看中文版](console-system-config_cn.md)**

# System Configuration

**System Config** is visible to `super_admin` only. The sidebar contains the cluster-wide service configurations. Some pages depend on external services (OpenSearch, an embedding endpoint, or a KMIP/KMS server); the console saves and displays configuration, while health/connection tests show whether the external dependency is reachable.

## 1. Lifecycle scanner config

![Lifecycle config](../pics/console/09-lifecycle-config_en.jpg)

Open **System Config → Lifecycle** (`/system-config/lifecycle`). Configure the background lifecycle scanner:

- **Enable Scanner**: master switch for lifecycle evaluation.
- **Scan Interval (minutes)**: how often the scanner runs.
- Click **Save** to apply.

Lifecycle rules themselves are configured per bucket (see [Bucket settings](console-bucket-settings.md)). Changes here affect when rules are evaluated, not immediate deletion.

## 2. Object GC config (automatic object cleanup)

![Cleanup config](../pics/console/09-cleanup-config_en.jpg)

Open **System Config → Object GC Config** (`/system-config/cleanup`). This controls the automatic Object GC service for unreachable objects and soft-deleted bucket reclaim:

| Field | Description |
|---|---|
| Object GC Interval | Scan period for automatic object and soft-deleted bucket reclaim (e.g. `1h`) |
| Grace Period | Retention for stale/deleted/failure/interrupted objects before physical reclaim (e.g. `24h`) |
| Pending Timeout | How long a `pending` object is considered abandoned (e.g. `48h`) |

Click **Save**. Keep Pending Timeout large enough for slow large-object uploads. This page is separate from the explicit per-node **Storage Cleanup** task in Tasks; it configures the automatic Object GC service.

## 3. Catalog config

![Catalog config](../pics/console/09-catalog-config_en.jpg)

Open **System Config → Catalog** (`/system-config/catalog`). The page configures full-text/vector Catalog search:

- **Catalog Enabled**: enable/disable the Catalog feature (also controls whether Catalog appears in the top menu).
- **OpenSearch** section: endpoint (e.g. `http://127.0.0.1:9200`), username, password, object index name, entity index name.
- **Embedding (Optional)** section: enable/disable vector embedding, API base URL, API key, model, dimensions.
- **Actions**: **Save**, **Test OpenSearch Connection**, and **Test Embedding Connection** (when embedding is enabled).

Catalog search requires a reachable OpenSearch service and indexes; saving configuration alone does not create indexes or backfill objects. Use the test buttons to verify connectivity.

## 4. Iceberg config

![Iceberg config](../pics/console/09-iceberg-config_en.jpg)

Open **System Config → Iceberg** (`/system-config/iceberg`). Configure the Iceberg lakehouse feature:

| Field | Description |
|---|---|
| Enabled | Enable Iceberg; saving as enabled also ensures the warehouse bucket exists (auto-created if missing) |
| Warehouse Bucket | Default warehouse bucket, e.g. `lakehouse`; empty falls back to `lakehouse` |
| Default Namespace | Default namespace name |
| Idempotency Retention Days | Retention for idempotency records |
| Orphan Grace Period Hours | Grace period for orphan-file maintenance |
| Scan Plan Retention Hours | Retention for transient scan plans (0 means immediate/disabled) |

Click **Save**. Enabling Iceberg makes the **Iceberg** top menu available. Catalog, namespaces, and tables are managed in [Catalog search and Iceberg](console-catalog-iceberg.md).

## 5. Bucket logging global config

![Bucket logging config](../pics/console/09-bucket-logging-config_en.jpg)

Open **System Config → Bucket Logging** (`/system-config/bucket-logging`). Configure global S3 access logging defaults:

- **Enable S3 Access Logging**: master switch.
- **Logging Bucket**: target bucket receiving access logs (must be eligible/unencrypted).
- **Target Prefix**: key prefix in the logging bucket.
- Click **Save**.

Per-bucket logging (source bucket → target bucket/prefix) is enabled from the bucket's **Bucket Logging** tab. Delivery is best-effort and never blocks normal requests.

## 6. KMS configs

![KMS configs](../pics/console/09-kms-configs_en.jpg)

Open **System Config → KMS → KMS Configs** (`/system-config/kms/configs`). The list shows config name, description, provider, endpoint, creation time, and actions (**Test Connection**, **Edit**, **Delete**).

Click **Add Config** to create a KMS connection:

- Choose provider (for example KMIP) and enter endpoint (`host:port` for KMIP), username/password, optional client certificate/key/CA, timeout, health-check interval, and degraded-read option.
- The configuration can be saved even when the external KMS is unreachable; use **Test Connection** to verify connectivity and inspect the result dialog.
- Deleting a config referenced by buckets/keys is restricted.

KMS is required for SSE-KMS buckets and keys. If KMS is unavailable, SSE-KMS requests fail rather than silently falling back to plaintext.

## 7. KMS keys

![KMS keys](../pics/console/09-kms-keys_en.jpg)

Open **System Config → KMS → KMS Keys** (`/system-config/kms/keys`). The list shows key ID, alias, group, status, provider, creation time, and actions.

- **Show Retired / Hide Retired** (super_admin) includes retired keys and their retirement time.
- **Create Key** creates a new key using an active KMS config; the external KMS must be reachable.
- **Rotate** creates a new key version and re-wraps bucket keys (not supported for every provider).
- **Delete** removes the key after confirmation when it is no longer required.

Example statuses include enabled, disabled, and retired. Keep at least one healthy KMS config when using SSE-KMS buckets.

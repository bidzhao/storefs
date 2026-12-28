**[查看中文版](console-catalog-iceberg_cn.md)**

# Catalog Search and Iceberg

## 1. Prerequisites

- **Catalog**: configure OpenSearch (and optionally embedding) in **System Config → Catalog**, enable the feature, and ensure objects are indexed. The **Catalog** menu appears only when the feature is enabled.
- **Iceberg**: enable Iceberg in **System Config → Iceberg**; enabling ensures the configured warehouse bucket exists. The **Iceberg** menu appears only when enabled.

## 2. Catalog search

![Catalog search](../pics/console/10-catalog-search_en.jpg)

Open **Catalog** from the top navigation (`/console/catalog`).

1. Enter a search query in the search box.
2. Click **Advanced Filters** to expand filters:
   - Object Type: All / Text / Office / PDF / Binary
   - Tags
   - Prefix
   - Size Min / Size Max
3. Click **Search** to query the Catalog service.

When OpenSearch is not reachable or no objects are indexed, the search returns an empty/error state. After results are returned, the table shows bucket name, object name, object type, size, content type, write time, and score. Users with object operation permission can download, delete, or view fragment distribution from the action buttons. Click an object row/detail action to view metadata and user metadata.

## 3. Iceberg overview

![Iceberg overview](../pics/console/10-iceberg-overview_en.jpg)

Open **Iceberg** from the top navigation (`/console/iceberg`).

- **Catalog selector**: switch the active catalog; the selected warehouse URI is shown next to it.
- **Create Catalog**: create a new catalog on a writable bucket/prefix.
- **Delete Catalog**: soft-delete the current catalog; refused if namespaces/tables remain.
- **Refresh**: reload catalogs and namespaces.
- Summary cards show namespace count, table count, total bytes, total files, delete bytes/files.
- **Namespaces** table lists namespaces in the current catalog with table count, delete bytes/files, and a **Tables** action.

## 4. Create a catalog

![Create catalog dialog](../pics/console/10-iceberg-create-catalog_en.jpg)

Click **Create Catalog** and enter:

- **Catalog Name**: catalog identifier.
- **Warehouse**: an S3 URI on a bucket/prefix the user can write, for example `s3://lakehouse/demo/`.

Click **Confirm**. The catalog is created and becomes selectable in the catalog dropdown. Delete requires removing namespaces/tables first.

## 5. Namespaces and tables

![Iceberg tables](../pics/console/10-iceberg-tables_en.jpg)

From the overview, click **Tables** on a namespace row. The table list displays table name, format version, next row ID (for v3), size, status, snapshot count, last updated time, and metadata location.

- Use **Refresh** to reload.
- Click a table row or the **Schema** action to open table detail.
- Use the breadcrumb **Iceberg / Tables** to return to the catalog overview.

## 6. Table detail

![Iceberg table detail](../pics/console/10-iceberg-table-detail_en.jpg)

The table detail page (`/iceberg/namespaces/:ns/tables/:table?catalog=:catalog`) shows:

- **Table Metadata**: format version, last sequence number, next row ID, current snapshot, default spec ID, table UUID, location, and properties.
- **Schema**: field ID, name, type, required flag, initial/write defaults, doc; identifier fields; partition specs and sort orders; native Iceberg encryption keys (read-only metadata).
- **Snapshots**: snapshot history with operation, timestamp, sequence, schema, row counts, and delete statistics (v2/v3).
- **Commit History**: head generation, commit count, commit statuses, writers, and commit IDs.
- **Maintenance**: expire snapshots, remove orphan files, and compact metadata; each operation supports **Dry Run** first and **Execute** after review. Read the dry-run result before executing destructive maintenance.
- **Query** (where available): run a simple SELECT against the table with row-level deletes applied.

Use the breadcrumb or sidebar to return to the overview. Iceberg external storage and native encryption metadata are independent from StoreFS bucket-level SSE encryption.

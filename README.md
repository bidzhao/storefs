**[查看中文版](README_cn.md)**

<p align="center">
  <img src="docs/pics/logo.jpg" height="100" alt="StoreFS Logo">
</p>

# StoreFS - Distributed S3-Compatible Storage System

## Index
- [Overview](#overview)
- [Installation and Deployment](#installation-and-deployment)
- [Management Console](#management-console)
- [User Roles and Groups](#user-roles-and-groups)
- [S3 API](#s3-api)
- [Admin API](#admin-api)
- [s3file CLI](#s3file-cli)
- [Gateway (NFS/SMB)](#gateway-nfssmb)
- [Monitoring](#monitoring)
- [MCP for AI Agent](#mcp-for-ai-agent)
- [Catalog Search](#catalog-search)
- [Lakehouse (Iceberg)](#lakehouse-iceberg)
- [Notification System](#notification-system)
- [IAM & STS](#iam--sts)
- [Bucket Logging](#bucket-logging)
- [Audit Log](#audit-log)
- [Runtime Logging](#runtime-logging)
- [Task System](#task-system)
- [Data Center (DC) Awareness](#data-center-dc-awareness)
- [Quick Start](#quick-start)
- [Technical Support](#technical-support)
- [License](#license)

## Overview

StoreFS is a distributed S3-compatible storage system implemented in Go language, using gossip protocol for cluster membership management and communication. The system supports dynamic node management, data distribution, and fault tolerance functions, providing users with high-performance, scalable object storage services.
This project uses Claude Code to automatically generate all codes and documentation.
<p align="center">
  <img src="docs/pics/storefs.jpg" alt="StoreFS Banner">
</p>

### Core Features

- **S3-Compatible API**: Compatible with AWS S3 API, supporting AWS CLI and other S3 tools
- **Distributed Architecture**: Node discovery and communication through gossip protocol
- **Dynamic Scalability**: Supports adding/removing nodes freely without downtime
- **High-Performance Storage**: Optimized storage engine supporting multiple storage media
- **RDMA Acceleration**: Get, put, and multipart upload all support RDMA for high-throughput object transfer
- **Fault Tolerance**: Data automatically recovers when nodes fail
- **Load Balancing**: Requests are automatically distributed to available nodes
- **Web Management Console**: Provides an intuitive web interface to manage users, policies, buckets, and objects
- **Multi-Language Support**: Management console supports Chinese and English
- **Security**: Supports object versioning (keeps historical versions and prevents accidental deletion), object locking (WORM model with Governance and Compliance modes), bucket-level AES-256-CTR encryption, SSE-C (client-provided encryption keys), and SSE-KMS (external key management via KMS, currently KMIP 1.2+, with future cloud provider support) for data protection. **MFA (TOTP)**: Two-factor authentication for the admin console, with Personal Access Token (PAT) support for programmatic access.
- **Gzip Compression**: PutObject and Multipart Upload support gzip-compressed request bodies via Content-Encoding header.
- **s3file CLI**: Interactive S3FS mode for browsing objects like a local file system, with Ctrl+C cancellation support.
- **Task Management**: Background task system for long-running administrative operations — repairing corrupted fragments, replacing failed disks, rebalancing cluster disk usage, and decommissioning nodes — with progress tracking and cancel support.
- **Node Taint**: Mark nodes as taint to prevent new data writes, or activate them back — useful for node maintenance, disk replacement, or troubleshooting scenarios.
- **Event Notifications**: Webhook-based event notifications for bucket-level object creation and deletion events. Supports configurable event types, object key prefix/suffix filters, HMAC-SHA256 signature verification, exponential backoff retry, and both native and AWS S3-compatible payload formats.
- **Catalog Search**: Full-text and vector (semantic) search across all stored objects, backed by OpenSearch. Includes hybrid search, SQL-like queries, automatic content extraction from common document formats, and permission-aware result filtering.
- **Lakehouse (Iceberg)**: Built-in open-format analytics lakehouse powered by Apache Iceberg, supporting **Apache Iceberg table protocol v1/v2/v3** (v2 row-level deletes via position/equality delete files; v3 Row Lineage, schema defaults, native encryption metadata, and Puffin deletion vectors). A full Iceberg REST Catalog (namespaces, tables, views, commits, transactions), lakehouse maintenance (snapshot expiration / orphan cleanup / compaction), a dedicated Web console, and MCP tools — connect Apache Spark, Flink, Trino or DuckDB directly.
- **IAM (Identity and Access Management)**: AWS-IAM-compatible identity management — users, groups, policies, roles (with trust policies), OIDC identity providers, and accounts — with fine-grained `iam:` action gating and identity-policy-driven S3 authorization. See [IAM Documentation](docs/iam.md).
- **STS (Security Token Service)**: AWS-STS-compatible issuance of short-lived temporary credentials via `AssumeRole`, `GetSessionToken`, `GetCallerIdentity`, and `AssumeRoleWithWebIdentity` (OIDC web identity federation), including session policies. See [STS Documentation](docs/sts.md).
- **Bucket Logging**: S3-compatible server access logging that batches request records and delivers them as objects into a designated logging bucket (per-bucket `?logging` or a global switch), with Standard (26-field) and Journal log formats, SimplePrefix/PartitionedPrefix object keys, and best-effort delivery. See [Bucket Logging Documentation](docs/bucketlogging.md).
- **Runtime Logging**: Unified leveled runtime logging with per-module levels, console and rolling-file appenders, optional buffering, and optional JSON output for ELK/Filebeat. See [Runtime Logging Documentation](docs/logging.md).
- **DC Awareness**: Assign each node a data center (`dc`) and rack label; storage policies constrain where replicas/EC shards are placed across DCs. Supports per-DC rebalance, decommission DC-safety checks, config-driven topology (each node's DC/Rack comes from its startup config), and per-DC balance queries. See [DC Documentation](docs/dc.md).

### Core Concepts

- **User**: System user with a unique identity. Each user has a role (`user`, `group_admin`, or `super_admin`) and usually belongs to a group. Users authenticate using Access Key (AK) and Secret Key (SK).

- **Role**: Determines the user's management scope and storage access behavior. Normal users manage their own resources, group administrators manage users and resources in their group, and super administrators manage global system configuration but do not directly access S3 object data.

- **Group**: Organizes users for delegated administration and shared policy defaults. A group can define a default policy that is applied when creating buckets without explicitly selecting a policy.

- **Policy**: Defines a user's access permissions to buckets and objects. Policies can precisely control user operations such as read, write, list bucket contents, delete objects, etc.

- **Bucket**: Container for storing objects. Each bucket has a unique name, and users can create, delete, and manage objects within buckets. Buckets can be configured with access policies to control which users can access them.

- **Versioning**: Bucket-level configuration that keeps historical versions of objects. When objects are overwritten or deleted, new versions or delete markers are created, allowing recovery to previous versions.

- **Object Lock**: Bucket-level WORM (Write Once, Read Many) configuration supporting two lock modes:
  - **Governance Mode**: Users with special permissions can overwrite or delete locked objects
  - **Compliance Mode**: No user can overwrite or delete locked objects until the retention period expires
  - Supports default retention policies automatically applied to newly uploaded objects

- **Encryption**: Bucket-level AES-256-CTR encryption (default: ON). Every object uploaded to an encrypted bucket is automatically encrypted with a unique AES-256 key generated per object. Encryption can be enabled or disabled at bucket creation or update time via the management console or admin API.
  - **SSE-S3**: Server-side encryption with bucket-managed keys (AES-256-CTR).
  - **SSE-C**: Server-side encryption with client-provided encryption keys.
  - **SSE-KMS**: Server-side encryption with an external KMS (currently KMIP 1.2+, with future cloud provider support). Supports centralized key creation, rotation, and management. Each object's data key (DEK) is wrapped by a KMS master key (CMK).

- **ACL**: S3-compatible bucket-level access control lists with five permissions (FULL_CONTROL, WRITE, READ, READ_ACP, WRITE_ACP) and three grantee types (CanonicalUser, AllUsers, AuthenticatedUsers). Can be managed via S3 XML API or Admin JSON API. For details, refer to: [ACL Documentation](docs/acl.md)

- **Tagging**: Key-value metadata that can be attached to buckets (up to 50 tags) and objects (up to 10 tags). Tags can be used for categorization, access control, and cost tracking. Supports get/set/delete operations via S3 API, with version-aware tagging when versioning is enabled.

- **Lifecycle Management**: Automatically expire objects and delete non-current versions based on configurable rules (prefix, tags, age). Supports expiration (by days or date), noncurrent version expiration, expired delete marker cleanup, and incomplete multipart upload abort. Fully S3-compatible via the `?lifecycle` sub-resource (Get/Put/Delete). A configurable background scanner enforces the rules. The lifecycle scanner's enable/interval configuration is managed by **super_admin** only (via `/api/lifecycle/config`).

- **S3 Select**: Allows querying structured object content (CSV and JSON) using SQL expressions without downloading the entire object. Supports SELECT, WHERE, LIMIT, aggregate functions (COUNT, SUM, AVG, MIN, MAX), and various SQL functions (SUBSTRING, TRIM, UPPER, LOWER, etc.). Also supports GZIP decompression.

- **Notification**: A bucket-level webhook configuration that fires HTTP POST requests when matching object events occur. Supports two payload formats (native and AWS S3-compatible), event type filtering, object key prefix/suffix filtering, and automatic retry with exponential backoff. Notifications are persisted in a delivery queue with at-least-once delivery guarantees and 3-day TTL.

- **IAM**: AWS-compatible identity and access management. IAM users/groups are distinct from legacy StoreFS users/groups (identified by identity type and group path); IAM principals have **no implicit S3 permissions** — access is granted via identity policies, bucket policies, and ACLs. Roles carry trust policies for STS assumption, and OIDC identity providers enable web-identity federation. See [IAM Documentation](docs/iam.md).

- **STS**: AWS-compatible temporary credentials. `AssumeRole` scopes a session to a role's permissions, `GetSessionToken` issues credentials for the caller's own identity, session policies can only narrow the intersection, and `AssumeRoleWithWebIdentity` exchanges a verified OIDC ID token for role credentials. See [STS Documentation](docs/sts.md).

- **Bucket Logging**: S3-compatible server access logging. Request records are batched and delivered as log objects to a logging bucket, resolved per-bucket (`?logging`) or via a global cluster switch. Delivery is best-effort and never blocks the original request. See [Bucket Logging Documentation](docs/bucketlogging.md).

- **Taint**: A node status that marks a node as unhealthy or under maintenance. Tainted nodes are excluded from new data writes and object placement, while existing data remains readable. Nodes can be manually tainted by an administrator (for maintenance or troubleshooting) or automatically tainted when all disks are full. The taint state is propagated across the cluster via gossip protocol.

- **Task**: A background administrative operation that runs on a target node for long-running maintenance activities. Tasks follow a lifecycle of Pending → Running → Completed / Failed / Cancelled. Supported task types include `repair` (scans and repairs corrupted file fragments), `replacedisk` (migrates data from an old disk to a new disk), `rebalance` (rebalances cluster disk usage, runs on the leader), and `decommission` (migrates all data off a node).

- **Data Center (DC)**: A node-level topology label (`dc` and `rack`, both default to `none`) that records where a node physically lives. Storage policies can constrain placement — unrestricted (`[]`), single-DC, or multi-DC — so replicas and EC shards are spread across DCs first, then racks, then nodes. Enables per-DC rebalance, DC-safety checks on decommission, config-driven topology changes (edit the startup config and restart), and per-DC balance queries. See [DC Documentation](docs/dc.md).

### Cluster Architecture

A StoreFS cluster consists of multiple nodes that communicate through the gossip protocol, with a Raft-based leader election layer for coordinating cluster-wide singleton services (audit log partition cleanup, lifecycle scanner):

- **Gossip Protocol**: Node discovery, membership, and taint status propagation via HashiCorp Memberlist
- **Raft Leader Election**: Consensus-based single leader for running cluster-wide services; loses quorum means no leader (no split-brain)
- **Dynamic Node Management**: Supports adding/removing nodes freely without downtime
- **Data Distribution**: Object data is distributed to multiple nodes according to policies
- **Fault Tolerance**: Data automatically recovers when nodes fail
- **Load Balancing**: Requests are automatically distributed to available nodes
- **DC/Rack Topology**: Nodes are labeled with `dc` and `rack`; policies constrain replica and EC shard placement across data centers

![](docs/pics/arch.jpg)

## Installation and Deployment

### 1. Configuration File Details

StoreFS uses a YAML format configuration file (config.yaml). Here is a detailed explanation of the configuration items:

```yaml
cluster:
  name: mycluster              # Cluster name, all nodes must use the same name
  db:                          # Database configuration (using TiDB as metadata storage)
    host: "127.0.0.1"          # Database host address
    port: 9030                 # MySQL query port
    user: "root"               # Database username
    password: ""               # Database password
    database: "mydb"           # Database name
    timeout: 10s               # Connection timeout
  node:                        # Current node configuration
    name: node1                # Node name, must be unique
    num: 1                     # Node number, must be unique
    ip: 127.0.0.1              # Node IP address
    port: 7946                 # Reuse port. Admin REST API, admin web console, and node communication port (gossip protocol) all use this port
    raftport: 17946            # raft port, for leader election
    internal_port: 27946       # Internal port for file operations between nodes
    internal_io_buffer_size: 65536      # Internal transfer I/O buffer size in bytes (4KB..4MB, default 64KB)
    internal_conn_pool_size: 16         # Max idle internal connections per peer node; -1 disables pooling (max 1024)
    internal_conn_idle_timeout: 60s     # Max reuse age of an idle pooled connection (lazy expiry, must be < 10m)
    disks:                     # Node disk configuration
      - path: /path/to/disk1   # Disk path
        weight: 1              # Disk weight for data distribution strategy
      - path: /path/to/disk2
        weight: 1
    s3:                        # S3 API configuration
      host: 127.0.0.1          # S3 API host address
      port: 8901               # S3 API port
  seeds:                       # Cluster seed node list (for node discovery)
    - 127.0.0.1:7946
    - 127.0.0.1:7947
    - 127.0.0.1:7948
```

> **Internal transfer tunables (all optional, defaults apply when omitted)**:
> - `internal_io_buffer_size` — internal FileClient/FileServer transfer buffer (4KB–4MB, default 64KB). Larger buffers cut syscalls per 2MB fragment but raise per-connection memory.
> - `internal_conn_pool_size` — maximum **idle** internal connections kept per peer node (default 16; `-1` disables pooling and dials/closes per request; upper bound 1024). It is not a concurrency cap.
> - `internal_conn_idle_timeout` — maximum reuse age of an idle pooled connection (default 60s; must be < 10m). Expiration is **lazy**: a stale connection is closed only when the next request borrows from the pool, so it may linger up to the server's 10-minute per-request deadline if no requests arrive.
> These settings are read once when a FileClient is created; changing them at runtime requires a client rebuild (restart / node rejoin).

> **Important — seed node startup order**: At least one node from the `seeds` list must be started **first** before any node *not* in the `seeds` list can join the cluster. On startup, each node contacts the seed addresses to join the cluster; if no seed node is online, a non-seed node's join fails (silently, not retried) and it will not become part of the cluster. Always start the seed nodes first, then the remaining nodes.

### 2. Physical Machine/Cloud Virtual Machine Deployment

#### Step 1: Deploy Database

StoreFS uses TiDB as metadata storage, so TiDB needs to be deployed first. TiDB speaks the MySQL protocol, so a MySQL client connects to it directly.

```bash
# Start a single-node TiDB cluster with tiup (local development / single-node deployment)
tiup playground

# TiDB listens on the MySQL protocol port 4000 by default; check it is ready
mysql -h 127.0.0.1 -P 4000 -uroot -e "SELECT 1"

# Initialize metadata. The release package ships the SQL files under configs/:
#   init.sql    core tables (buckets, objects, fragments, IAM, ...) + `mydb` +
#               seed admin (admin / admin123, AK/SK admin-ak / admin-sk)
#   catalog.sql catalog search tables    (needed for the search/catalog feature)
#   iceberg.sql Iceberg lakehouse tables (needed for the lakehouse feature)
# Every statement is idempotent (CREATE TABLE IF NOT EXISTS), so re-running is safe.
mysql -h 127.0.0.1 -P 4000 -uroot < configs/init.sql
mysql -h 127.0.0.1 -P 4000 -uroot < configs/catalog.sql
mysql -h 127.0.0.1 -P 4000 -uroot < configs/iceberg.sql
```

For production, see the [TiDB deployment documentation](https://docs.pingcap.com/tidb/stable/) for installing TiDB Server (tidb-server), PD, and TiKV, and set `cluster.db.port` in the StoreFS config accordingly.

#### Step 2: Prepare Configuration File

Create a configuration file for each node (such as config1.yaml, config2.yaml, etc.), ensuring that `node.name` and `node.num` are unique for each node.

#### Step 3: Start StoreFS Nodes

```bash
# Download the StoreFS binary file for the corresponding platform
e.g., storefs_linux_x86_64

# Start node 1 (must be one of the `seeds` nodes — start seed nodes first)
./storefs_linux_x86_64 -config config1.yaml

# Start node 2 (in another terminal)
./storefs_linux_x86_64 -config config2.yaml

# Start node 3 (in another terminal)
./storefs_linux_x86_64 -config config3.yaml
```

> **Startup order requirement**: Start at least one node from the `seeds` list first (e.g. config1.yaml when `127.0.0.1:7946` is a seed). Nodes not in `seeds` can only join the cluster if a seed node is already online.

### 3. Linux Binary Versions

Two Linux binary versions are available:

#### `storefs_linux` (Standard Version)
- **Requires**: No special dependencies! Works on any Linux system
- **Features**: Normal S3 functionality only
- **Use when**: You don't need RDMA or target system lacks libibverbs

#### `storefs_linux_rdma` (RDMA-Enabled Version)
- **IMPORTANT**: Will CRASH immediately if `libibverbs` is not installed on target system!
- **Requires**: `libibverbs` must be installed on target system
- **Features**: Full RDMA support for get, put, and multipart upload + normal S3 functionality
- **Use when**: You need high-performance RDMA data transfers

**How to check for libibverbs**:
```bash
ldconfig -p | grep libibverbs
```
If you see output, you have libibverbs and can use `storefs_linux_rdma`!

### 4. Docker Compose Deployment

StoreFS provides Docker Compose deployment for quickly starting a 3-node cluster:

```bash
# Prepare directories for Docker Volumes
./createDirs.sh
```

```bash
# Start Docker Compose
docker-compose up -d
```

Docker Compose will automatically start:
- 1 TiDB database container
- 3 StoreFS node containers
- Port mapping: node1(7946/8901), node2(7947/8902), node3(7948/8903)

> **Note**: The Docker Compose setup defines the `seeds` list to include all three nodes, and compose's dependency ordering starts the containers together — all nodes join each other. If you customize the seed list (e.g. only node1 is a seed), make sure a seed node is started first before non-seed nodes, per the startup order requirement above.

```bash
# Clear Docker Compose containers
docker-compose down
rm -rf configs/db-init/
```

### 4. RDMA Support (Linux Only)

StoreFS supports RDMA (Remote Direct Memory Access) for high-performance data transfers, including get, put, and multipart upload. RDMA bypasses the operating system kernel and TCP/IP stack to achieve extremely low-latency and high-throughput data transfers.

Key features of RDMA support:
- GetObject, PutObject, and multipart UploadPart all support RDMA
- RDMA READ for put and multipart upload operations (server reads from client memory directly)
- RDMA WRITE for get operations (server writes to client memory directly)
- WebSocket control channel for RDMA connection setup
- Zero-copy data transfer
- Support for both hardware RDMA and Soft-RoCE (software emulation)

**Note**: RDMA support is Linux-only. It does not work on macOS, Windows, or other operating systems.

For detailed documentation about RDMA setup, configuration, and usage, please refer to:
- [RDMA Documentation](docs/rdma.md) - Detailed RDMA documentation in English

## Management Console

### Management Console Introduction

StoreFS provides a Vue.js-based web management console located in the `web` directory. The console provides an intuitive user interface for managing users, policies, buckets, and objects.

### Access Method

Visit `http://localhost:7946/console` with the default administrator account:
- Username: admin
- Password: admin123
- Role: `super_admin` (super admin)

### Features

The Web Admin Console provides browser-based management for the full StoreFS lifecycle: users, groups and access keys; storage policies and buckets; object browsing, upload, versions, object detail and multipart uploads; bucket ACL, policy, lifecycle, logging and notifications; nodes, disk balance and topology; maintenance tasks; system configuration; IAM/STS, Catalog/Iceberg, audit logs, and Chinese/English UI switching.

### Console Documentation

For complete step-by-step instructions, screenshots, and examples, see the Web Console documentation:

- [Console Overview](docs/console/console-overview.md) — entry, layout, roles, navigation and documentation map
- [Account & Login](docs/console/console-account.md) — login, password, MFA, AccessKeys and Personal Access Tokens
- [Buckets & Objects](docs/console/console-buckets-objects.md) — bucket list, object browsing, upload, object detail and multipart parts
- [Bucket Settings](docs/console/console-bucket-settings.md) — bucket ACL, policy, lifecycle, logging and notifications
- [Users & Policies](docs/console/console-access-control.md) — storage policies, groups, users and legacy AccessKeys
- [IAM & STS](docs/console/console-iam.md) — IAM users, groups, policies, roles, OIDC providers and STS usage
- [Nodes & Topology](docs/console/console-nodes-topology.md) — node list, DC/rack view, balance, taint and node operations
- [Task Center](docs/console/console-tasks.md) — rebalance, repair, replace-disk, decommission and cleanup tasks
- [System Configuration](docs/console/console-system-config.md) — lifecycle, cleanup, catalog, iceberg, bucket logging and KMS
- [Catalog & Iceberg](docs/console/console-catalog-iceberg.md) — catalog search, Iceberg catalogs, namespaces, tables and maintenance
- [Audit Logs](docs/console/console-audit-logs.md) — audit log search, detail and troubleshooting

## User Roles and Groups

### Overview

StoreFS uses role-based access control together with user groups. A user belongs to a group and receives one of three roles: `user`, `group_admin`, or `super_admin`. Groups make it possible to delegate administration by team or tenant, and each group can configure a default policy for buckets created by users in that group.

### Role Permissions

| Role | Management Console / Admin API Permissions | S3 API and Object Data Permissions | Group Scope |
|------|-------------------------------------------|------------------------------------|-------------|
| `user` | Manage own buckets, objects, profile, and access keys | Can access buckets owned by the user according to bucket policy | Own account and own buckets |
| `group_admin` | Manage users, buckets, objects, and group settings within the same group; can assign `user` and `group_admin` roles in the group | Can access buckets owned by users in the same group according to bucket policy | Current group only |
| `super_admin` | Manage all groups, users, policies, buckets, nodes, and global system resources; can create or assign `super_admin` users | Cannot directly access S3 API buckets or read/write object data; should delegate data operations to regular or group admin users | Global system scope |

> Note: Bucket policies still control the detailed S3 actions, such as read, write, list, and delete. Roles define the management boundary and the bucket ownership scope that a user can operate on.

## ACL (Access Control List)

StoreFS supports S3-compatible ACLs for bucket-level permission management, providing fine-grained access control for different users. ACL defines five permissions (FULL_CONTROL, WRITE, READ, READ_ACP, WRITE_ACP) and supports three grantee types (CanonicalUser, AllUsers, AuthenticatedUsers). It can be managed via the S3 XML API (GetBucketAcl / PutBucketAcl) or the Admin JSON API.

For details, refer to: [ACL Documentation](docs/acl.md)

## Tagging

StoreFS supports S3-compatible tagging for both buckets and objects. Tags are key-value pairs that can be used for categorization, access control, and cost tracking. Buckets support up to 50 tags and objects support up to 10 tags. Tags are version-aware when object versioning is enabled, and can be managed via the S3 XML API (GetBucketTagging / PutBucketTagging / DeleteBucketTagging). Tag behavior can be controlled during copy operations via the `x-amz-tagging-directive` header, and tags can be specified during multipart upload initialization.

For details, refer to: [Tagging Documentation](docs/tagging.md)

## S3 API

### Overview

StoreFS implements the core functions of the S3 API, compatible with AWS S3 clients and tools. You can use AWS CLI, S3 SDK, or other tools that support the S3 protocol to interact with StoreFS.

### Implemented API Interfaces

For detailed API interface documentation, please refer to: [S3 API Documentation](docs/s3.md)

Main implemented API interfaces include:

- **Bucket Operations**: Create bucket, list buckets, delete bucket
- **Object Operations**: Upload object, download object, delete object, list objects
- **Multipart Operations**: Create multipart upload, upload part, complete multipart upload, abort multipart upload, list parts, list multipart uploads
- **Versioning Operations**: Get bucket versioning status, set bucket versioning status
- **Object Lock Operations**: Get bucket object lock configuration, get object retention configuration
- **Tagging Operations**: Get/set/delete bucket tags, get/set/delete object tags (version-aware)
- **S3 Select Operations**: Query object content with SQL (CSV/JSON input/output, GZIP decompression)
- **ACL Operations**: Get/set bucket ACL (S3 XML API)
- **Event Notifications**: Object creation and deletion events are automatically fired and delivered to configured webhook endpoints (see [Notification Documentation](docs/notification.md))

### Public URI Reading

StoreFS supports public read access for objects in buckets marked as public. When a bucket is set to public, objects can be accessed directly via HTTP GET requests without authentication.

#### Enabling Public Access

A bucket can be marked as public during creation or updated later through:
- Admin API: Set `isPublic` field to `true` in bucket create/update requests
- Management Console: Toggle the "Public" switch in bucket settings

#### Public URI Formats

Objects in public buckets can be accessed using either path-style or virtual-hosted-style URIs:

**Path-style**:
```
http://<s3-host>:<s3-port>/<bucket-name>/<object-key>
```
Example: `http://127.0.0.1:8901/my-bucket/documents/report.pdf`

**Virtual-hosted-style**:
```
http://<bucket-name>.<s3-host>:<s3-port>/<object-key>
```
Example: `http://my-bucket.127.0.0.1:8901/documents/report.pdf`

#### How It Works

When StoreFS receives a GET request for an object:
1. If the bucket is public, it serves the object without requiring authentication
2. If the bucket is not public, it falls back to normal authentication checks

Public access only applies to GET requests for objects. All other operations (upload, delete, list, etc.) still require proper authentication and authorization.

## Admin API

### Overview

StoreFS provides a set of RESTful Admin APIs for managing the system's users, policies, buckets, and nodes. These APIs are mainly used for web management consoles and automated operations.

### Implemented API Interfaces

For detailed API interface documentation, please refer to: [Admin API Documentation](docs/admin-api.md)

Main implemented API interfaces include:

- **Authentication**: Login, logout, change password
- **User Management**: Create/delete users, modify user information, manage access keys
- **Policy Management**: Create/delete/rename/re-group policies (type, DC, replicas, and EC k/m are fixed at creation; group is super_admin-only)
- **Group Management**: Create/update/delete groups, configure default policies
- **Bucket Management**: Create/delete buckets, modify bucket attributes, list bucket contents (with ACL-aware permission fields: `userPermission`, `canReadAcl`, `canWrite`)
- **Object Management**: Manage objects in buckets, get object metadata, list object versions
- **Multipart Management**: List, get, complete, abort multipart uploads; get part fragment info
- **Bucket ACL Management**: Get/set bucket ACL via JSON API
- **Bucket Notification Management**: Create/update/delete/list bucket webhook notifications, test webhook endpoints
- **KMS Management**: Manage multiple KMS service configurations, test KMS connections, check KMS health, create/list/update/delete/rotate KMS keys
- **Node Management**: View node status, get/update node status (active/taint/decommission/removed), forget removed nodes, get cluster balance snapshot, query Raft leader
- **Task Management**: List task types, create/cancel/force-cancel/cleanup background tasks (repair, replace-disk, rebalance, decommission), backfill target_node
- **Health Check**: Check cluster health status

## s3file CLI

### Overview

s3file is a command-line tool for interacting with S3-compatible storage services, supporting both interactive and silent modes. It works with StoreFS, MinIO, AWS S3, and all S3-compatible services.

### Features

- **Interactive Shell Mode**: Navigate S3 storage like a local file system
- **Silent Mode**: Execute commands programmatically
- **Multi-Provider Support**: Works with StoreFS, MinIO, AWS S3, and all S3-compatible services
- **Pagination Support**: Browse large directories with ease
- **Command History**: Navigate through previous commands
- **Auto-completion**: Tab completion for commands
- **Wildcard Support**: Use * and ? for fuzzy matching

### Documentation

For detailed documentation, please refer to: [s3file CLI Documentation](docs/s3file.md)

## Gateway (NFS/SMB)

### Overview

StoreFS provides NFSv3 and SMB 3.1.1 protocol gateways that allow you to mount and access your S3 buckets as a standard POSIX filesystem. This enables legacy applications, file servers, and operating systems to interact with StoreFS object storage without any S3 SDK integration.

### Key Features

- **NFSv3 Gateway**: Full NFSv3 protocol implementation with MOUNT protocol, supporting `none`, `sys`, and `krb5` authentication
- **SMB 3.1.1 Gateway**: Full SMB 3.1.1 protocol with SMB 2.1 backward compatibility, supporting NTLMSSP authentication and guest access
- **Unified VFS Layer**: Both gateways share a common virtual filesystem that translates POSIX operations to S3 object operations
- **S3 ↔ NFS/SMB Interoperability**: Data written through one protocol is immediately accessible through the others
- **User Mapping**: NFS/SMB client identities are mapped to StoreFS users for authentication and authorization
- **Read-Only Mode**: Both gateways can be configured as read-only exports
- **Directory Emulation**: S3 flat namespace is presented as a hierarchical filesystem with zero-byte marker objects

### Configuration Example

```yaml
gateway:
  nfs:
    enabled: true
    port: 2049
    export_path: "/"
    auth_type: "none"
    map_user: "user"
  smb:
    enabled: true
    port: 4445
    share_name: "storefs"
    guest_allowed: true
    map_user: "user"
```

### Quick Mount

```bash
# NFS mount (Linux)
sudo mount -t nfs -o vers=3,port=2049,noresvport <storefs-host>:/ /mnt/storefs

# SMB mount (Linux)
sudo mount -t cifs //<storefs-host>:4445/storefs /mnt/storefs \
  -o username=<user>,password=<pass>,vers=3.1.1
```

### Documentation

For detailed architecture, configuration, usage, and troubleshooting information, please refer to: [Gateway (NFS/SMB) Documentation](docs/gateway.md)

## Monitoring

StoreFS provides a comprehensive monitoring and alerting system based on the Prometheus + Grafana + Alertmanager stack.

### Key Features

- **Metrics Collection**: Each StoreFS node exposes a `/metrics` endpoint with system-level metrics (CPU, memory, disk, network), operation counters (object upload/download, multipart, fragment), and Go runtime metrics.
- **Hot Bucket Detection**: Real-time top-K hot bucket tracking using a sliding window algorithm (2-minute window), covering uploads, downloads, upload parts, and multipart completes.
- **Pre-built Grafana Dashboards**: Two pre-configured dashboards are included — a single-node detailed view and a cluster-wide summary view.
- **Alert Rules**: Pre-defined Prometheus alert rules for node down, disk usage, CPU/memory thresholds, and goroutine count.
- **Notification Channels**: Alertmanager configuration with templates for Slack, Email, and Webhook notifications (all disabled by default — easy to enable).

### Documentation

For detailed information, please refer to: [Monitoring Guide](docs/metrics.md)

## TiDB Metadata Deployment

StoreFS stores all metadata (buckets, objects, fragments, IAM, tasks, audit logs) in TiDB, so TiDB is on every S3 request path. For production, deploy TiDB with at least 3 PD and 3 TiKV members, keep each StoreFS node talking to a TiDB server in its own DC, and apply the multi-DC DDL changes (placement policies, hash partitioning of hot tables, pre-created audit partitions) **before** the first startup.

For the production architecture, step-by-step deployment, and the multi-DC DDL guide, see [TiDB Production Deployment](docs/tidb.md).

## MCP for AI Agent

StoreFS provides an [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server that enables AI assistants — primarily **Claude Code** — to manage the cluster through natural language. Instead of remembering API endpoints and request formats, you can simply describe what you want to do.

### Key Features

- **Natural Language Management**: Manage users, groups, buckets, policies, and objects by chatting with the AI
- **40+ Tools**: Six groups of tools covering cluster management, user administration, storage policies, bucket operations, object management, and S3 data operations
- **Automatic Language Detection**: Responses auto-switch between English and Chinese based on your input
- **Secure Authentication**: Bearer token for admin operations, AWS Signature V4 for S3 data operations
- **File Operations**: Upload, download, and copy files directly through natural language commands

### Prerequisites

- **Node.js >= 18**
- **StoreFS v0.3.7 or above**

### Documentation

For detailed information, please refer to: [MCP Server Guide](docs/mcp.md)

## Catalog Search

StoreFS provides a **Catalog** feature that enables full-text and vector (semantic) search across all objects stored in the cluster, backed by OpenSearch.

### Key Features

- **Full-Text Search**: Weighted search across object name (3×), content text, tags, metadata, and content type
- **Vector (k-NN) Search**: Semantic similarity search using OpenSearch's k-NN plugin (HNSW, cosine similarity)
- **Hybrid Search**: Combines full-text and vector search via Reciprocal Rank Fusion (RRF) for best results
- **SQL-Like Search**: Query with simple SQL syntax, e.g., `SELECT * WHERE tag='key:value' AND size>=1000`
- **Content Extraction**: Automatically extracts text from PDF, DOCX, XLSX, HTML, EPUB, MOBI, plain text, audio (Whisper), and video/image (vision LLM)
- **Permission-Aware**: Search results are automatically filtered by the user's bucket permissions
- **MCP Integration**: Search the catalog through natural language

### Architecture

The catalog consists of three components:
- **Catalog Engine**: Built into the StoreFS server — queries OpenSearch and validates result freshness
- **CatalogBuilder**: A standalone program that scans the metadata database, extracts content, generates embeddings, and indexes documents into OpenSearch. Supports horizontal scaling.
- **OpenSearch**: Multi-node search backend with k-NN plugin

### Documentation

For detailed information, please refer to: [Catalog Search Documentation](docs/catalog.md)

## Lakehouse (Iceberg)

StoreFS includes a built-in **lakehouse**: an open-format analytics data lake built on **Apache Iceberg**, served through a standards-compliant **Iceberg REST Catalog**. Any Iceberg-native engine — Apache Spark, Flink, Trino, DuckDB — can connect over HTTP, create namespaces and tables, commit transactions, and read/write data files directly against StoreFS's S3-compatible object storage.

### Key Features

- **Iceberg REST Catalog**: Full implementation of the Apache Iceberg REST protocol v1 supporting **Apache Iceberg table protocol v1/v2/v3** (table format versions 1, 2, and 3) — namespaces, tables, views, config, create table, commits, transactions, views, and scan planning (including v2 position/equality delete files and v3 Puffin deletion vectors); multi-catalog isolation with dynamic warehouse-bucket resolution
- **Lakehouse Maintenance**: Expire snapshots, orphan file cleanup, and table (metadata) compaction — all safe-by-design with `dry_run`
- **Web Console**: Dedicated Iceberg config, table list, and table detail pages
- **MCP Tools**: Manage catalogs, namespaces, and tables through natural language

### Architecture

The lakehouse is served entirely by StoreFS itself:
- **REST Catalog (control plane)**: Exposed on the Admin port (`:7946`) at `/api/iceberg/{catalog}/v1/...`; every route needs a Bearer token (reads require READ on the warehouse bucket, writes require WRITE). Only `GET /api/iceberg/health` is public
- **Object storage (data plane)**: Standard StoreFS S3 API (`:8901`) holds the Iceberg metadata (`*.metadata.json`, manifest-lists, manifests) and data (Parquet) files in the warehouse bucket (default `lakehouse`)
- **Native write path**: `LazyDispatcherStore` writes Iceberg objects through the in-process object layer, with dynamic warehouse-bucket resolution
- **Commit engine**: Idempotent, exactly-once commits with atomic CAS head transitions

### Documentation

For detailed information, please refer to: [Lakehouse Documentation](docs/lakehouse.md)

## Notification System

StoreFS provides a webhook-based event notification system that fires HTTP POST requests to configured endpoints when objects are created or deleted in a bucket. The system mirrors AWS S3 Event Notifications.

### Key Features

- **Real-time Events**: Object creation (PutObject, CopyObject, CompleteMultipartUpload) and deletion events are automatically detected and dispatched
- **Configurable Event Types**: Filter by specific event types (e.g., `s3:ObjectCreated:Put`, `s3:ObjectRemoved:Delete`) or use wildcards (`s3:ObjectCreated:*`, `*`)
- **Object Key Filtering**: Apply prefix and suffix filters to limit which objects trigger notifications
- **Two Payload Formats**: Native (simplified StoreFS format) and AWS S3-compatible format
- **HMAC-SHA256 Signing**: Optional secret-based payload signing for webhook endpoint verification
- **Automatic Retry**: Failed deliveries are retried with exponential backoff (1s → 5s → 30s → 5m → 30m)
- **Persistent Queue**: Events are queued in a database table with at-least-once delivery guarantees
- **MCP Integration**: Create and manage notifications through natural language

### Documentation

For detailed information, please refer to: [Notification System Documentation](docs/notification.md)

## IAM & STS

StoreFS provides an AWS-IAM-compatible identity and access management service together with an AWS-STS-compatible security token service. You can manage users, groups, policies, roles, OIDC identity providers, and accounts, and issue short-lived temporary credentials for delegated or federated access.

### Key Features (IAM)

- **Users & Groups**: Case-insensitive IAM users (identity type `iam`) and groups (path other than `/`), each with access keys (up to 2 per user), inline policies, and attached AWS managed policies (`AmazonS3FullAccess`, `AmazonS3ReadOnlyAccess`, `IAMReadOnlyAccess`, etc.)
- **Roles & Trust Policies**: Roles with an `AssumeRolePolicyDocument` (who may assume them), `MaxSessionDuration`, and tags; assumed via STS
- **OIDC Identity Providers**: Register trusted OpenID Connect issuers (URL + client IDs + thumbprints) for web-identity federation
- **Policy Engine**: Three-valued evaluation (`Deny > Allow > NoMatch`), ABAC support (`aws:PrincipalTag`, `s3:ResourceTag`, OIDC-derived claims), and `iam:<Action>` gating for IAM management itself
- **Account**: Default-account scoping with `GetAccountSummary` quotas
- **No Implicit Permissions**: IAM principals are only authorized by explicit identity-policy `Allow`, same-account bucket-policy `Allow`, or explicit ACL grants

### Key Features (STS)

- **AssumeRole**: Temporary credentials scoped to a role's permissions
- **GetSessionToken**: Temporary credentials representing the caller's own identity
- **GetCallerIdentity**: Return the account/ARN/user ID of the current credentials
- **AssumeRoleWithWebIdentity**: Exchange an OIDC ID token for role credentials after cryptographic verification (OIDC discovery, JWKS, RS256/384/512 or ES256/384/512 signatures, `exp`/`nbf`/`iat`/`sub`/`aud` validation)
- **Session Policies**: An intersection that can only narrow a role's permissions
- **Expiration**: Default 3600 s session duration, capped by the role's `MaxSessionDuration`; expired sessions fail with `ExpiredToken`

### Documentation

For detailed information, please refer to: [IAM Documentation](docs/iam.md) and [STS Documentation](docs/sts.md)

## Bucket Logging

StoreFS provides S3-compatible **server access logging**. When enabled, records of requests to a bucket are batched and delivered as log objects into a designated logging bucket.

### Key Features

- **Standard & Journal Formats**: AWS 26-field Standard records, or a compact 8-field Journal format (write operations only, with optional prefix/suffix key filtering)
- **SimplePrefix / PartitionedPrefix Keys**: `[prefix]YYYY-MM-DD-hh-mm-ss-<unique>` or partitioned `account/region/bucket/date` key layouts
- **Target Resolution**: Per-bucket `?logging` configuration takes priority; a global cluster switch (default off) covers the rest
- **Best-Effort Delivery**: Logging never blocks or fails the original request; failed deliveries are dropped with a warning
- **Recursion Protection**: Requests writing into a bucket's own logging target are never recorded
- **Log Bucket Policy**: Delivery requires the log bucket policy to authorize the logging service principal (`logging.s3.amazonaws.com`) with `aws:SourceArn`/`aws:SourceAccount` conditions

### Documentation

For detailed information, please refer to: [Bucket Logging Documentation](docs/bucketlogging.md)

## Audit Log

StoreFS provides a comprehensive audit logging system that records all administrative and S3 data operations performed on the cluster. Every API request is captured with detailed metadata including who performed the action, what resource was affected, when it happened, the client IP, the HTTP status code, and the processing duration.

### Key Features

- **Automatic Capture**: Every Admin API and S3 API request is automatically logged with no application changes needed
- **Rich Metadata**: Records user identity, operation type, resource, client IP, status code, duration, request ID, and more
- **Multiple Outputs**: Supports database (TiDB), syslog (local/remote), and file output destinations
- **Asynchronous Processing**: Audit entries are processed in the background via a buffered channel, never blocking request handling
- **Batch Inserts**: Database output uses batch inserts (100 entries or 1-second window) for efficient storage
- **Request Tracing**: Each request receives a unique `X-Request-ID` header for distributed tracing across the cluster
- **Configurable Filters**: Exclude health checks or set minimum duration thresholds to reduce noise
- **Automatic Cleanup**: Daily partition-based storage with configurable retention period and automatic cleanup
- **Operation Detection**: Automatically detects 50+ Admin API operations and 30+ S3 operations from HTTP method and path
- **Snowflake IDs**: Globally unique, time-sortable IDs for every audit entry

### Documentation

For detailed information, please refer to: [Audit Log Documentation](docs/auditlog.md)

## Runtime Logging

StoreFS provides a unified leveled runtime logging system with console and rolling-file appenders, per-module levels, optional buffered writes, and optional JSON output for ELK/Filebeat. Runtime logs describe process, storage, and background-task behavior; they are separate from the Audit Log, which records API operations for compliance.

### Key Features

- **Levels**: `trace`, `debug`, `info`, `warn`, `error`, `fatal`; global default is `info`.
- **Per-Module Levels**: dotted module names such as `store.fallback: debug` with longest-prefix inheritance.
- **Appenders**: console (`stdout`/`stderr`, text or JSON) and rolling-file appenders.
- **Rolling Files**: local-midnight daily rotation, size-based rotation, backup retention, gzip compression, and crash-safe protected recovery.
- **Routing**: `loggers_config` assigns root or specific logger names to selected appenders.
- **Buffering**: optional global `logging.buffer` batches writes to reduce syscall overhead.
- **Default Safe Behavior**: without a `cluster.node.logging` section, logs go to stderr at `info` level and no files or directories are created.

### Documentation

For detailed configuration examples, module list, and ELK integration, see [Runtime Logging Documentation](docs/logging.md).

## Task System

StoreFS provides a task system for long-running administrative operations on the cluster, such as repairing corrupted file fragments and replacing failed disks.

### Task Types

- **Repair Task** (`repair`): Scans and repairs corrupted or missing file fragments on a specified node. Supports both replica and erasure code (EC) policies — automatically reconstructs data from healthy nodes.
- **Replace Disk Task** (`replacedisk`): Migrates all data from an old disk to a new disk on the same node. Used when a physical disk needs replacement or upgrade.
- **Rebalance Task** (`rebalance`): Rebalances storage usage across the cluster so no disk is significantly over- or under-utilized. Runs on the raft leader only.
- **Decommission Task** (`decommission`): Migrates all data off a node so it can be removed from the cluster. For an offline source node, set `forceRestore=true` to rebuild its fragments from sibling shards/replicas.

### Key Features

- **Background Execution**: Tasks run asynchronously in the background with progress tracking
- **Per-Node Concurrency**: The same task type on different nodes can run simultaneously
- **Cancel Support**: Running tasks can be safely cancelled; force-cancel (bypassing the node-liveness check) is available for super admins
- **Super Admin Only**: Repair, replace-disk, rebalance, and decommission operations require `super_admin` role
- **MCP Integration**: Create and manage tasks through natural language

### Documentation

For detailed information, please refer to: [Task System Documentation](docs/task.md)

## Data Center (DC) Awareness

StoreFS supports **Data Center (DC) awareness** to place data replicas and EC shards across different physical locations, improving fault tolerance against rack- or DC-level failures. Each node is assigned a `dc` and `rack` label; storage policies constrain where data may be placed.

### Key Features

- **Policy DC Constraint**: Policies can specify which DCs their data resides in (`[]`=unrestricted, `["dc1"]`=single-DC, `["dc1","dc2"]`=multi-DC). Redundancy validation ensures enough nodes exist in allowed DCs.
- **Three-Level Placement**: Deterministic allocation — DC distribution (even split + remainder) → Rack selection (hash-based) → Node selection (hash ring walk).
- **Rebalance DC Scope**: Rebalance tasks accept an optional `dc` parameter to limit execution within a single DC (source and target both in that DC).
- **Decommission DC Safety**: Before decommissioning, validates remaining nodes in each policy's allowed DCs still meet redundancy requirements.
- **Config-Driven Topology**: Each node's DC/Rack comes from its startup config; edit and restart the node to change it.
- **Per-DC Balance Queries**: `/api/balance?dc=X` to check balance per DC.

### Documentation

For detailed information, please refer to: [DC Documentation](docs/dc.md)

## Quick Start

### 1. Connect Using s3file CLI

```bash
# Start interactive mode (connects to localhost:8901 by default)
s3file

# List all buckets
s3file --silent --command 'buckets'

# Create bucket and upload file using silent mode
s3file --silent --command 'mb mybucket' --command 'cd s3://mybucket' --command 'upload localfile.txt remote.txt'

# Download file using silent mode
s3file --silent --command 'cd s3://mybucket' --command 'download remote.txt localfile.txt'
```

For more detailed usage, please refer to: [s3file CLI Documentation](docs/s3file.md)

### 2. Connect Using AWS CLI

```bash
# Configure AWS CLI
aws configure --profile storefs
AWS Access Key ID [None]: <your-ak>
AWS Secret Access Key [None]: <your-sk>
Default region name [None]: us-east-1
Default output format [None]: json

# List all buckets
aws s3 ls --endpoint-url http://127.0.0.1:8901 --profile storefs

# Create bucket
aws s3 mb s3://mybucket --endpoint-url http://127.0.0.1:8901 --profile storefs

# Upload file
aws s3 cp localfile.txt s3://mybucket/ --endpoint-url http://127.0.0.1:8901 --profile storefs

# Download file
aws s3 cp s3://mybucket/localfile.txt . --endpoint-url http://127.0.0.1:8901 --profile storefs
```

### 3. Use Management Console

1. Visit `http://localhost:7946/console`
2. Log in with the default administrator account (username: admin, password: admin123, role: `super_admin`)
3. Create users, policies, and buckets
4. Manage your storage resources

## Technical Support

If you encounter problems while using StoreFS, please refer to:

1. [FAQ Documentation](docs/faq.md) - Frequently Asked Questions
2. [Troubleshooting](docs/troubleshooting.md) - Common Problem Troubleshooting
3. [GitHub Issues](https://github.com/bidzhao/storefs/issues) - Submit Issue Reports

## License

You can use and distribute this software freely, but you need to retain the original author's copyright notice and license information.

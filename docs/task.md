**[查看中文版](task_cn.md)**

# Task System

StoreFS provides a task system for long-running administrative operations. This document covers the concepts, supported task types, and how to use them.

## Overview

Tasks are used to perform background maintenance on the cluster. They are created via the Admin API and executed on a target node. Each task has a lifecycle:

```
Pending → Running → Completed / Failed / Cancelled
```

### Task Lifecycle

1. **Pending** — task is created and assigned to a node
2. **Running** — task is being executed on the assigned node
3. **Completed** — task finished successfully
4. **Failed** — task encountered an error and stopped
5. **Cancelled** — task was manually cancelled by a user

### Concurrency Rules

| Task Type | Data Scope | Concurrency Mode | Constraint |
|---|---|---|---|
| `repair` | Single node (all disks, or one specified disk) | Cluster singleton | Runs exclusively with the other maintenance tasks |
| `replacedisk` | Single node (old disk → new disk) | Cluster singleton | Runs exclusively with the other maintenance tasks |
| `rebalance` | Cluster or one DC (`dc` optional) | Cluster singleton | Runs exclusively with the other maintenance tasks (leader only) |
| `decommission` | One source node, migrating its data to other nodes | Cluster singleton | Runs exclusively with the other maintenance tasks |
| `cleanup` | Single node (all configured local disks) | Node singleton (parallel across nodes) | One cleanup per node; cluster-wide mutually exclusive with non-cleanup maintenance tasks (default Apply, `dryRun=true` read-only) |

The four non-cleanup maintenance task types (`repair`, `replacedisk`, `rebalance`, `decommission`) are **cluster-wide singletons** and are mutually exclusive with every maintenance task, including `cleanup`.

`cleanup` tasks are **cluster-wide mutually exclusive with all non-cleanup maintenance tasks**, but multiple `cleanup` tasks may run in parallel on **different nodes** (at most one cleanup task pending/running per node). Creating a `cleanup` while any non-cleanup maintenance task is pending/running, or while another `cleanup` is pending/running on the same node, is rejected with a conflict.

All five task types require **super_admin** role to create.

---

## Task: `repair`

Scans and repairs corrupted or missing file fragments on a given node.

### Scope

**Single node** (`node` required): scans that node's fragments across all configured disks, or only the specified `disk` when provided. Repair may read a valid replica/shard from other nodes for reconstruction, but it repairs files for the target node/disk and does not migrate data off the node.

### When to Use

- A disk has degraded sectors and some fragments failed CRC verification
- A node is being re-added to the cluster after an outage
- You suspect silent data corruption and want to verify fragment integrity

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `node` | string | Yes | Node name to repair |
| `disk` | string | No | Absolute path to a specific disk. If omitted, all disks on the node are repaired. |

### What It Does

1. **Counts** the records in `fragment_md` and `part_fragments` tables for the target node/disk
2. **Verifies** each fragment locally: checks file existence, size, and CRC32
3. **Repairs** invalid fragments:
   - **Replica policy (`replicas`)**: reads a valid replica from another node, copies it locally, and verifies CRC
   - **EC policy (`erasure`/`ec`)**: collects available shards from other nodes, reconstructs the missing shard via Reed-Solomon, and writes it locally
   - **Orphaned fragments**: if the object/part metadata no longer exists, the fragment is detected and reported as `orphanedFiles` but **not deleted**; use the `cleanup` task with `mode=fragment_orphans` to reclaim it (covers both `fragment_md` and `part_fragments`)

### MCP Tool

```
storefs_create_repair_task(node: "node1", disk: "/data/disk1")
```

### REST API

```
POST /api/tasks
Content-Type: application/json

{
  "type": "repair",
  "params": {
    "node": "node1",
    "disk": "/data/disk1"
  }
}
```

### Result Fields

| Field | Description |
|---|---|
| `totalFiles` | Total records scanned |
| `totalBytes` | Total bytes across all scanned fragments |
| `validFiles` | Fragments that passed CRC verification |
| `repairedFiles` | Successfully repaired fragments |
| `failedFiles` | Fragments that could not be repaired |
| `skippedFiles` | Fragments skipped due to cancellation |
| `orphanedFiles` | Orphaned fragments detected and left for `cleanup` (`mode=fragment_orphans`) |
| `successPercent` | (valid + repaired) / total × 100 |

---

## Task: `replacedisk`

Migrates all data from an old disk to a new disk on the same node. Commonly used when a physical disk is failing or being replaced.

### Scope

**Single node, one disk pair** (`nodeName` required): migrates fragments from `oldDiskPath` to `newDiskPath` on that same node. Other nodes and other disks on the same node are not scanned.

### When to Use

- A disk is reporting I/O errors and needs replacement
- You are upgrading to larger capacity disks
- You need to change the disk mount point

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `oldDiskPath` | string | Yes | Absolute path to the old disk (must match the `path` in the node's disk configuration) |
| `newDiskPath` | string | Yes | Absolute path to the new disk |
| `nodeName` | string | Yes | Node name to execute this task on |

### What It Does

1. **Counts** fragments on the old disk path from both `fragment_md` and `part_fragments` tables
2. **Creates** the new disk directory if it doesn't exist
3. **For each fragment**:
   - Computes the relative path from the old disk
   - Constructs the new path under the new disk
   - Creates intermediate directories
   - Copies the file to the new location
   - Updates the database record with the new path and `diskDir`
   - On database update failure, the copied file is rolled back (deleted)

### MCP Tool

```
storefs_create_replacedisk_task(
  oldDiskPath: "/data/old_disk",
  newDiskPath: "/data/new_disk",
  nodeName: "node1"
)
```

### REST API

```
POST /api/tasks
Content-Type: application/json

{
  "type": "replacedisk",
  "params": {
    "oldDiskPath": "/data/old_disk",
    "newDiskPath": "/data/new_disk",
    "nodeName": "node1"
  }
}
```

### Result Fields

| Field | Description |
|---|---|
| `totalFiles` | Total records to migrate |
| `totalBytes` | Total bytes across all migrated fragments |
| `successFiles` | Successfully migrated fragments |
| `failedFiles` | Fragments that failed to migrate |
| `skippedFiles` | Fragments skipped due to cancellation |
| `successPercent` | success / total × 100 |

---

## Task: `rebalance`

Rebalances disk usage across the cluster so that no disk is significantly over- or under-utilized. It runs **on the raft leader** only and is mutually exclusive with `repair`, `replacedisk`, `decommission`, and `cleanup`.

### Scope

**Cluster or one DC**:
- With `dc` set, only nodes/disks in that DC are considered as migration sources and targets.
- Without `dc`, the whole cluster is in scope, but this is allowed only when all nodes have no DC configured; a multi-DC cluster must select one DC explicitly.
- The task runs on the raft leader, while the maintenance mutex is cluster-wide.

### When to Use

- A newly added node/disk is mostly empty while existing disks are full
- Disk usage has become skewed after decommission or replacement
- You want to proactively keep disks balanced
- A multi-DC cluster needs rebalancing limited to one DC

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `dc` | string | No | Limit rebalance to one DC. Both source and target disks stay inside that DC. `none` selects nodes without a configured DC. Omit only when all nodes have no DC configured; a multi-DC cluster requires an explicit `dc`. |

The migration plan is computed automatically from the current cluster balance.

### How to Create

```bash
# MCP
storefs_create_rebalance_task()
storefs_create_rebalance_task(dc: "dc1")

# CLI
taskctl create rebalance
taskctl create rebalance --dc dc1

# REST
POST /api/tasks
Content-Type: application/json

{
  "type": "rebalance",
  "params": {
    "dc": "dc1"
  }
}
```

`params` may be empty only when all nodes have no DC configured.

In the Web Admin Console, open **Tasks → Create Task → Rebalance**. The balance panel shows the whole-cluster and per-DC deviation. Click a row to choose the execution scope; creation is disabled unless the selected scope deviation is greater than 5%. In a multi-DC cluster, the whole-cluster row is reference-only and you must choose one DC.

### What It Does

1. **Collects** per-disk usage from all online nodes.
2. **Checks balance** first; if the selected scope's maximum deviation is within 5%, the task exits immediately with `already_balanced_within_5pct` and moves no data.
3. **Plans** migrations from over-budget source disks to under-budget target disks, respecting anti-affinity and the optional `dc` scope.
4. **Migrates fragments** with a worker pool. If a source file is missing, StoreFS rebuilds the fragment from another replica or sibling shard. If a target becomes tainted or otherwise non-writable after copying, that fragment is skipped and the target is retained for later cleanup.
5. **Exits** when the deviation drops within 2%, the migration queue is exhausted, or the task is stopped by cancellation/topology changes.
6. **Reports a structured outcome** in the task result, including `balanceOutcome`, `exitReason`, and `topologyChanged`.

### Topology Changes and Automatic Re-Planning

- If the cluster topology changes during a rebalance (for example node taint/active changes, decommission/remove, node join/leave, restart, or leader change), the current task stops early with `topologyChanged=true`, `exitReason=topology_changed`, and a `stopDetail` diagnostic. Data already migrated remains consistent; unfinished target files are kept for cleanup.
- After the topology becomes stable again, the leader automatically schedules a follow-up rebalance task with `autoReplan=true` and the same `dc` scope, without requiring manual action. Repeated interruptions trigger backoff and a maximum consecutive auto-replan limit; after reaching the limit, automatic re-planning stops until a rebalance (manual or automatic) completes with `balanceOutcome=converged`.
- Creating another manual maintenance task cancels any pending automatic re-plan. A `cleanup` task cannot be created while a rebalance is pending/running or while an unresolved `completed + topology_changed` rebalance history exists (see the `cleanup` section); it becomes available again after a later rebalance completes converged.
- On leader failover, the new leader can resume the latest interrupted rebalance intent when the topology is stable and no other maintenance task is pending/running.
- `cleanup` tasks never change rebalance auto-replan timers, counters, or history.

### Result Fields

| Field | Description |
|---|---|
| `phase` | Final execution phase |
| `totalPlanned` | Number of planned migrations |
| `migratedFiles` | Successfully migrated fragments |
| `migratedBytes` | Total bytes migrated |
| `failedFiles` | Fragments that failed to migrate |
| `skippedFiles` | Fragments skipped (target tainted, etc.) |
| `targetTaintedSkips` | Fragments skipped because the target became non-writable |
| `imbalanceBefore` / `imbalanceAfter` | Max deviation before/after (×100 %) |
| `topologyChanged` | Whether the task stopped due to a topology change |
| `stopDetail` | Optional stop diagnostic (e.g. which node changed) |
| `exitReason` | `balanced` / `migrated` / `topology_changed` / `cancelled` (and other stop causes) |
| `balanceOutcome` | `converged` / `not_converged` / `unknown` |
| `noTargetDisks` | Whether no eligible target disk existed |
| `startTime` / `endTime` / `duration` | Timing information |

After a rebalance, files that completed migration are tracked by object metadata and will not be removed by `cleanup`. Interrupted or failed attempts may leave old-boot target/tmp files that can be reclaimed with the `cleanup` task after a `dryRun=true` preview.

---

## Task: `decommission`

Migrates **all** data off a node so it can be removed from the cluster. Mutually exclusive with `repair`, `replacedisk`, `rebalance`, and `cleanup`.

### Scope

**One source node, cluster-wide targets** (`nodeName` required): the named node is drained, and its fragments are migrated to eligible target nodes/disks according to storage policies and DC constraints. The task runs on the source node when it is online; when the source is offline and `forceRestore=true`, it runs on the requesting node and rebuilds fragments from other nodes.

### When to Use

- Decommissioning a server permanently
- Consolidating storage onto fewer nodes

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nodeName` | string | Yes | The node to decommission (its fragments are migrated off) |
| `forceRestore` | bool | No | When the source node is **offline**, set `true` to rebuild its fragments from sibling shards/replicas (slower than online migration). An offline source with `forceRestore=false` is rejected with `409`. |

### What It Does

1. **Validates** the source node is online (or `forceRestore` is set) and that enough eligible nodes remain to satisfy all storage policies.
2. **Marks** the node `decommission` (blocks new writes) at task start.
3. **Migrates** `completed` fragments first, then `pending`/`failure` fragments (last, with a 30-minute timeout).
4. **Verifies** the source is empty, waits for gossip propagation, re-scans, then atomically marks the node `removed` and the task `completed`.

### MCP Tool

```
storefs_create_decommission_task(
  nodeName: "node3",
  forceRestore: false
)
```

### REST API

```
POST /api/tasks
Content-Type: application/json

{
  "type": "decommission",
  "params": {
    "nodeName": "node3",
    "forceRestore": false
  }
}
```

### Result Fields

| Field | Description |
|---|---|
| `phase` | `completed` / `pending_timeout` / `migrated` / `cancelled` / `blocked` |
| `totalFragments` | Total fragments on the source node |
| `migratedFiles` / `migratedBytes` | Successfully migrated fragments / bytes |
| `failedFiles` | Fragments that failed to migrate |
| `skippedFiles` | Fragments skipped (soft-deleted buckets, etc.) |
| `pendingTotal` / `pendingMigrated` / `pendingUnmoved` | Pending-class fragment counts |
| `nodeEmpty` | Whether the source is fully drained |
| `exitReason` | `completed` / `pending_timeout` / `queue_exhausted` / `cancelled` |

---

## Task: `cleanup`

Cleans old-boot migration leftovers on the configured local disks of one node. The task type is `cleanup` and task instances are named `cleanup-<node>-<timestamp>`.

### Scope

**Single node** (`nodeName` required): scans all configured local disk roots on that node. There is no `dc` parameter and no cluster-wide scan; scanning and deletion are limited to the verified disk roots of that node. Cleanup tasks on different nodes can run in parallel, while cleanup remains cluster-wide mutually exclusive with all non-cleanup maintenance tasks and single-flight per node.

Automatic background services only clean current-boot in-memory orphan targets; they **never walk disks or delete old-boot/legacy files automatically**. Old leftovers remain on disk until you explicitly create a `cleanup` task.

### When to Use

- After an upgrade or restart, preview old-boot target/tmp files left by interrupted or failed `rebalance`, `replacedisk`, or `decommission` attempts
- Reclaim disk space occupied by unreferenced old-boot migration targets that are provably safe to delete
- Reclaim orphan `fragment_md` / `part_fragments` records and files whose owning object or multipart metadata no longer exists (`fragment_orphans`)
- Produce a bounded, read-only inventory of files that cannot be classified (`unknown_report`)

### Modes

| `mode` | `dryRun` | What happens |
|---|---|---|
| `target_orphans` (default) | `true` | Read-only preview: reports candidate old-boot target/tmp files and estimated bytes; deletes nothing |
| `target_orphans` (default) | `false` (default) | **Apply**: deletes only verified, unreferenced old-boot target/tmp files; reports deleted counts and bytes |
| `fragment_orphans` | `true` | Read-only preview: reports `fragment_md` / `part_fragments` locator rows whose owning metadata is missing |
| `fragment_orphans` | `false` (default) | **Apply**: rechecks missing owner, verifies disk root/file, deletes the file and conditionally removes the locator row; `part_fragments` candidates younger than 24h are protected as possible in-flight UploadPart candidates |
| `unknown_report` | ignored (always report-only) | Read-only report of unclassified files; never deletes or promotes files to deletable |

**Default behavior:** omitting `dryRun` means `dryRun=false` (Apply). For a first run, always use `dryRun=true` to preview.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nodeName` | string | Yes | Target node name (must be online and not decommission/removed/forgotten) |
| `mode` | string | No | `target_orphans` (default), `fragment_orphans`, or `unknown_report` |
| `dryRun` | boolean | No | Default `false` (Apply for `target_orphans` / `fragment_orphans`); `true` is read-only preview. `apply`, unknown fields, or trailing JSON are rejected |

### How to Create

```bash
# MCP — preview (recommended first)
storefs_create_cleanup_task(nodeName: "node1", mode: "target_orphans", dryRun: true)

# MCP — Apply old-boot target cleanup
storefs_create_cleanup_task(nodeName: "node1")

# MCP — preview / Apply orphan fragment cleanup
storefs_create_cleanup_task(nodeName: "node1", mode: "fragment_orphans", dryRun: true)
storefs_create_cleanup_task(nodeName: "node1", mode: "fragment_orphans")

# MCP — read-only inventory of unknown files
storefs_create_cleanup_task(nodeName: "node1", mode: "unknown_report")

# CLI — preview / Apply / fragment orphans / unknown_report
taskctl create cleanup --node-name node1 --dry-run
taskctl create cleanup --node-name node1
taskctl create cleanup --node-name node1 --mode fragment_orphans --dry-run
taskctl create cleanup --node-name node1 --mode fragment_orphans
taskctl create cleanup --node-name node1 --mode unknown_report

# REST
POST /api/tasks
Content-Type: application/json

{
  "type": "cleanup",
  "params": {
    "nodeName": "node1",
    "mode": "target_orphans",
    "dryRun": true
  }
}
```

In the Web Admin Console, open **Tasks → Create Task → Storage Cleanup**, select an online node, choose the mode, and use the DryRun switch. By default DryRun is off (Apply), and the form shows a warning notice.

### Recommended Workflow

1. Run a preview with the desired mode and `dryRun=true` (`target_orphans` or `fragment_orphans`).
2. Review `candidates`, `candidateBytes`, `scanScope`, `completion`, and `skipped` in the task output.
3. Run the default Apply (`dryRun=false`) when you accept the candidates. Review `deletedTargets` / `deletedTmps` / `bytesFreed` for `target_orphans`, or `orphanFragments` / `deletedOrphanFragments` / `deletedOrphanFragmentBytes` for `fragment_orphans`.
4. Use `mode=unknown_report` separately for unclassified files. It is always read-only.
5. If an Apply task is cancelled or fails, review the preserved partial output and create a new `cleanup` task to finish. Pending cleanup tasks on a restarted node are not taken over automatically.

### What Is Deleted and What Is Kept

For `target_orphans` Apply, a file is deleted only when all of these are true:

- It is an old-boot migration target (or its temporary file) from a terminal `rebalance`, `replacedisk`, or `decommission` task, not from a pending/running task
- No current object or multipart metadata references it
- Its ownership evidence and disk identity are valid and unchanged
- The file is a regular file under the verified disk root (no symlink or replaced directory)
- The target disk is configured with an explicit `root_id` and passes identity verification

Files that are kept and reported include: `legacy_unowned` legacy files, files without durable ownership evidence (`owner_unverified`), files whose disk identity changed or root could not be verified (`root_unverified`), files still referenced by object/part metadata (`locator_ref`), files owned by pending/running tasks (`task_running`), files whose owning task is missing (`task_missing`), non-migration owner conflicts (`owner_conflict`), symlinks/non-regular files, and current-boot files (`current_boot`).

For `fragment_orphans` Apply, a locator row and its file are deleted only when all of these are true:

- A `fragment_md` row has neither `object_md` nor `object_v_md` owner metadata, or a `part_fragments` row has no owning `parts` / `multipart_uploads` metadata (and is older than 24 hours to protect in-flight UploadPart candidates)
- The owner metadata is rechecked inside the DB transaction immediately before deletion; if an owner appears or the multipart upload is not active, the row is retained (`owner_present` / `owner_not_visible`)
- The locator row still matches the scanned path/disk snapshot (`locator_missing` / `locator_changed` are retained)
- The path is under a configured disk root with a valid `root_id` and RootIdentity; otherwise `outside_roots` / `root_unverified` / `unsafe_file` (symlink/non-regular) are retained
- The physical file is deleted through the verified root handle, then the locator row is conditionally deleted; a missing file still allows the stale locator row to be removed

Before each unlink, StoreFS rechecks the task state, object/part references, disk identity, and file ownership; if anything changed, the file is retained. `repair` detects orphan fragments but no longer deletes them; it reports them as `orphanedFiles` and leaves them for `cleanup` `mode=fragment_orphans`.

### Configuration Prerequisite

For Apply deletion, configure a unique `root_id` on every disk that should be cleaned. Without `root_id`, old-boot and orphan fragment files cannot be authorized for deletion and are retained/reported as unverified.

Do not manually delete the hidden `.s3storage-*` control directories (such as retired-source or target-attempt state); they hold safety records used by reads/writes and cleanup.

### Result Fields

| Field | Description |
|---|---|
| `mode` | `target_orphans`, `fragment_orphans`, or `unknown_report` |
| `apply` | `true` for `target_orphans` or `fragment_orphans` with `dryRun=false`; deletion fields are always 0 in read-only runs |
| `scanScope` | Requested/covered roots and per-root status, entries scanned, error if any |
| `completion` | `scanComplete`, `incomplete`, `incompleteReason` (`scanComplete=true` only means this scan loop finished, not a stable whole-disk snapshot) |
| `entriesScanned` | Total filesystem/DB locator entries examined |
| `candidates` / `candidateBytes` | Candidate count and estimated bytes for the selected mode |
| `orphanFragments` / `orphanFragmentBytes` | `fragment_orphans` candidate count and bytes |
| `deletedOrphanFragments` / `deletedOrphanFragmentBytes` | `fragment_orphans` deleted locator/file count and freed bytes |
| `unknownFiles` / `unknownBytes` | Set by `unknown_report` |
| `deletedTargets` / `deletedTmps` / `bytesFreed` | `target_orphans` deleted target/tmp counts and bytes freed (Apply mode); `bytesFreed` also reflects orphan fragment files freed |
| `skipped` | Per-reason counts of retained files (see categories above) |
| `samples` / `errors` | Bounded diagnostic samples and errors |
| `duration` | Task duration |

### Status Mapping

- **Completed**: scan finished normally, or only file-system changes (`filesystem_changed`) occurred; inspect `completion.incomplete` and `samples`/`errors`.
- **Completed with partial report**: `unknown_report` resource limits set `completion.incomplete=true`, `completion.incompleteReason=resource_limit`, and `completion.scanComplete=false`; partial reports are never merged automatically into a complete report.
- **Failed**: database error, boot lease lost, unsafe/unverifiable root, or runtime validation failure; no deletion is trusted as complete.
- **Cancelled**: admin cancellation stops further deletions and preserves the partial result with `incompleteReason=cancelled`.

### Prerequisites and Restrictions

- Creating a `cleanup` task requires `super_admin`.
- The target node must be online and not `decommission`, `removed`, or forgotten.
- Non-cleanup maintenance tasks (`repair`, `replacedisk`, `rebalance`, `decommission`) are cluster-wide singletons and mutually exclusive with `cleanup`.
- Cleanup tasks can run in parallel on different nodes, but at most one cleanup task may be pending/running per node; same-node creation is rejected with a conflict.
- Creating `cleanup` is rejected while any non-cleanup maintenance task is pending/running on any node.
- Creation is rejected with `409` while a rebalance is pending/running or while an unresolved `completed + topology_changed` rebalance history exists; after a later rebalance completes converged, creation is allowed again.
- Creating `cleanup` does not change rebalance auto-replan timers/counters or data-plane state.
- Parameters are immutable after creation. Execution does not modify object data or metadata.
- If the node restarts before a pending `cleanup` starts, that task fails and must be recreated.

---

## Managing Tasks

### List Tasks

```bash
# MCP
storefs_list_tasks(page: 1, pageSize: 20, status: "running")

# REST
GET /api/tasks?page=1&pageSize=20&status=running
```

### Get Task Details

```bash
# MCP
storefs_get_task(taskId: "123456")

# REST
GET /api/tasks/123456
```

### Cancel a Task

```bash
# MCP
storefs_cancel_task(taskId: "123456")

# REST
POST /api/tasks/123456/cancel
```

Cancelling a maintenance task stops the worker and waits for confirmed worker exit before releasing the cluster-wide maintenance mutex. If the execution node is `Unknown`/`Offline`, or a cross-node cancel cannot be bound to the current worker instance (for example during an upgrade with an older node binary), cancellation fails closed with `409` and the task remains `running`; it is never marked cancelled without confirmation.

### Force-Cancel a Task (super_admin)

```bash
# MCP
storefs_force_cancel_task(taskId: "123456")

# REST
POST /api/tasks/123456/force-cancel
```

For maintenance tasks, force-cancel does **not** skip worker-exit confirmation or fabricate a stopped state. If the worker cannot be confirmed stopped (for example the execution node is offline/unknown), the task remains active and keeps the maintenance lock. Use it only after confirming the execution node is unrecoverable. Completed/failed tasks are never overwritten.

### Delete a Task

```bash
# MCP
storefs_delete_task(taskId: "123456")

# REST
DELETE /api/tasks/123456
```

Deleting an active maintenance task first cancels it and waits for confirmed worker exit. Deletion returns `409` if cancellation/worker exit cannot be confirmed, or if deleting an unresolved `completed + topology_changed` rebalance history record that is still protected by the resume/cleanup guard.

### Clean Up Old Tasks

```bash
# MCP
storefs_cleanup_tasks(days: 30)

# REST
POST /api/tasks/cleanup
Content-Type: application/json

{ "days": 30 }
```

Only terminal tasks are removed. Protected `completed + topology_changed` rebalance records with an unresolved resume intent are retained, so the returned count may be smaller than the number of old terminal tasks.

---

## Permissions

| Action | Required Role |
|---|---|
| List / View tasks | Any authenticated user |
| Create `repair` task | `super_admin` |
| Create `replacedisk` task | `super_admin` |
| Create `rebalance` task | `super_admin` |
| Create `decommission` task | `super_admin` |
| Create `cleanup` task | `super_admin` |
| Cancel task | Any authenticated user (liveness-checked) |
| Force-cancel task | `super_admin` |
| Delete task | Any authenticated user |
| Clean up old tasks | `super_admin` |
| Backfill target_node | `super_admin` |
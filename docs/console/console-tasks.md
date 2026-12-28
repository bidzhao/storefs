**[查看中文版](console-tasks_cn.md)**

# Task Center and Maintenance Tasks

The Task Center manages long-running maintenance tasks: Rebalance, Repair, Replace Disk, Decommission, and Storage Cleanup. Task creation is restricted to `super_admin`. Tasks run asynchronously; the page returns a task ID and you can follow progress in **Active Tasks**, **History Tasks**, and the task detail dialog/page.

## 1. Task lifecycle and mutual exclusion

Status values: `pending`, `running`, `completed`, `failed`, `cancelled`.

Maintenance rules:

- The four non-cleanup maintenance types (Rebalance, Repair, Replace Disk, Decommission) are cluster-wide singletons and are mutually exclusive with **all** maintenance tasks, including Storage Cleanup.
- Storage Cleanup is cluster-wide mutually exclusive with all non-cleanup maintenance tasks, but **different nodes may run Storage Cleanup tasks in parallel** (one per node).
- Storage Cleanup creation also passes the Rebalance Resume Guard: if a rebalance is pending/running or an unresolved `completed + topology_changed` rebalance history exists, creation returns 409.
- Cancelling a maintenance task waits for the worker to confirm exit; the cancel request may take a few seconds before the task becomes `cancelled`.

## 2. Creating a Rebalance task

![Create rebalance task](../pics/console/08-create-rebalance_en.jpg)

Choose type `rebalance`. The page automatically reads cluster balance:

- In a cluster with configured DCs, select a DC row to scope the task; **All nodes** is reference-only and cannot be selected across DCs.
- The create button is enabled only when the selected scope has deviation > 5%.
- Click **Re-check** to reload balance metrics.

## 3. Creating a Repair task

![Create repair task](../pics/console/08-create-repair_en.jpg)

Choose type `repair`, then select a node and optionally a disk. Leaving disk empty repairs all disks on that node. Repair detects and repairs missing/corrupt fragments; orphan fragments (no owner metadata) are detected but **left for the Storage Cleanup task** to remove.

## 4. Creating a Replace Disk task

![Create replace disk task](../pics/console/08-create-replacedisk_en.jpg)

Choose type `replacedisk`, select the node, then choose the old disk path and new disk path. The task migrates fragments from the old disk to the new one.

## 5. Creating a Decommission task

![Create decommission task](../pics/console/08-create-decommission_en.jpg)

Choose type `decommission` and select the source node. If the source node is offline, enable `forceRestore` to rebuild fragments from other nodes (slower). When the source is online, the task copies data directly.

## 6. Creating a Storage Cleanup task

![Create Storage Cleanup task](../pics/console/08-create-cleanup_en.jpg)

Choose type `cleanup`, select the target node, and configure:

| Field | Description |
|---|---|
| Scan Mode | `target_orphans` (default), `fragment_orphans`, or `unknown_report` |
| DryRun (read-only) | Default `false` (Apply authorized deletion); set `true` for read-only preview. `unknown_report` is always report-only |

Modes:

- `target_orphans`: old-boot migration targets/tmp files with admitted ownership. `dryRun=false` deletes authorized files; `dryRun=true` only counts/reports.
- `fragment_orphans`: orphan fragment files whose owner metadata does not exist (`fragment_md` without object metadata, `part_fragments` without upload/part metadata). `part_fragments` younger than 24 hours are protected by grace. Apply rechecks owner metadata before deleting files/locator rows.
- `unknown_report`: report-only classification of unknown files; never deletes or moves files.

Unverified/legacy/unsafe files are retained and reported. Check the result JSON (`deletedOrphanFragments`, `orphanFragments`, `skipped`, `completion.incompleteReason`) after the task finishes.

## 7. Active tasks

![Active tasks](../pics/console/08-task-active_en.jpg)

Open **Tasks → Active Tasks** (`/tasks/active`). The list shows pending/running tasks with task name, type, status, node, progress, creation time, and **Cancel Task** for allowed users. Choose a refresh interval (5s/15s/30s/60s or Stop) and use **Refresh** to update immediately.

Click a task name to open the detail dialog. **Cancel Task** asks for confirmation, sends the cancel request, waits for worker exit, then refreshes the list.

## 8. History and task detail

![Task history](../pics/console/08-task-history_en.jpg)

Open **Tasks → History Tasks** (`/tasks/history`). The page lists completed/failed/cancelled tasks and provides:

- filter by task type and node
- pagination and page-size selection
- **Refresh**
- **Delete** for terminal tasks
- **Cleanup Old Tasks** to delete tasks older than a chosen number of days

![Task detail](../pics/console/08-task-detail_en.jpg)

Click a task name to open the detail dialog showing name, type, status, node, progress, times, parameters, result output JSON, and error message (if any). The dedicated detail page is also available at `/tasks/:id`.

## 9. Result interpretation

- `completed` means the executor finished; inspect the output JSON for completeness (`completion.scanComplete`, `incomplete`, skipped samples, counts).
- `failed` includes DB/filesystem/lease errors; read `errorMessage` and output errors.
- `cancelled` preserves partial output when supported; check `completion.incompleteReason` and partial counters.
- Long tasks update progress periodically; wait for a terminal state before treating results as final.

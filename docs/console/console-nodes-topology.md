**[查看中文版](console-nodes-topology_cn.md)**

# Nodes and Topology

## 1. Node list overview

![Node list - all nodes](../pics/console/07-node-list-all_en.jpg)

Open **Node List** from the top navigation (`/console/nodes`). The page contains:

- **Cluster balance summary**: reference usage, max deviation, and cluster balance status. Rebalance is needed when deviation exceeds 5% (or a tainted disk needs draining). Values are calculated by the same balance logic used by rebalance tasks.
- **View selector**: switch between **All nodes** and **Group by DC**.
- **Online Nodes** table: node name (with Leader tag), number, DC, rack, IP/ports, internal/S3 endpoints, disk count, disk usage (path, weight, usage percentage), and status/taint switch.
- **Offline Nodes** table: nodes discovered from metadata but not currently online; shows node name, DC/rack, status, and forget action for removed nodes.

Click a node name to open its **startup config snapshot** dialog:

![Node config snapshot](../pics/console/07-node-config-dialog_en.jpg)

The dialog displays the `config.yaml` snapshot captured when the node process started, with sensitive credentials masked. The snapshot is **not re-read from disk** when you click; restart the node to refresh it.

## 2. Group by DC view

![Node list - grouped by DC](../pics/console/07-node-list-dc_en.jpg)

Click **Group by DC** to organize nodes as DC → Rack → Node. Each DC header shows:

- node/rack counts
- per-DC reference usage and deviation
- balance tag (`Balanced` / `Rebalance needed`)
- comparison with cluster reference usage (`+x%` / `-x%`)

Nodes without a rack assignment are shown in a separate ungrouped region rather than a fake rack. Use this view to spot imbalance or missing topology assignments before creating a rebalance/decommission task.

## 3. Taint, active and online/offline nodes

The **Status** column shows a switch for each online node. The two states are **Active** and **Taint**:

- **Active**: normal node; eligible for new data placement and target selection.
- **Taint**: node is excluded from new writes/placement. Existing data remains; the node can be drained or handled by rebalance/decommission tasks later.

Clicking the switch opens a confirmation dialog; confirm to change the node status. The change is propagated through the cluster.

Related statuses:

- **Decommission / Removed**: shown as tags for nodes in those lifecycle states; failed/cancelled decommission may offer a **Rerun** link.
- **Forget**: available for removed offline nodes; deleting the node status record allows the node to rejoin as a fresh member. Use with care.

> Tainting a node does not delete its fragments. It changes placement/writability only.

## 4. Clear cache

Select one or more nodes with the table checkboxes, then click **Clear Cache**:

![Clear cache dialog](../pics/console/07-node-clear-cache_en.jpg)

The dialog lists target nodes and checkboxes for cache types: **User**, **Policy**, **Bucket**, **Group**, **Notification**. Select the required caches and click **Confirm**. The request is sent to all selected nodes and the result is reported per node. Use this when configuration changes (users, policies, buckets, groups, notifications) do not appear immediately on peer nodes.

## 5. Node-related task entry points

The node list is the starting point for maintenance operations:

- **Rebalance**: see [Task center](console-tasks.md) — create on the leader to balance disk usage (optional DC scope).
- **Decommission**: move all fragments off a node. For an offline source, use `forceRestore` to rebuild from other nodes (slower).
- **Replace Disk**: migrate data from an old disk path to a new disk path on one node.
- **Repair**: verify/repair fragments on a node or specific disk.
- **Cleanup**: remove authorized old-boot targets or orphan fragments on a node; supports `dryRun` preview.

## 6. Troubleshooting

- **Balance shows N/A**: the API could not read enough disk data or there are no eligible disks.
- **Node name is not clickable / no config snapshot**: only `super_admin` can view node startup config.
- **Taint switch appears unchanged**: refresh the page or check the node status API result; taint is persisted in `node_status`.
- **Offline node remains after rejoin**: verify the node is actually running and gossip membership is healthy; removed nodes require **Forget** before they can rejoin fresh.

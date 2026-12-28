**[English](console-nodes-topology.md)**

# 节点与拓扑

## 1. 节点列表总览

![节点列表 - 全部节点](../pics/console/07-node-list-all_cn.jpg)

从顶部导航进入 **Node List**（`/console/nodes`）。页面包含：

- **集群均衡摘要**：参考使用率、最大偏差和集群均衡状态。偏差超过 5%（或存在需要排水的污点盘）时需要执行 rebalance。该数值与 rebalance 任务使用同一套平衡计算逻辑。
- **视图切换**：在 **All nodes**（全部节点）和 **Group by DC**（按 DC 分组）之间切换。
- **Online Nodes** 表：节点名（可能带 Leader 标记）、编号、DC、Rack、IP/端口、内部/S3 端点、磁盘数量、磁盘用量（路径、权重、使用率）以及状态/污点开关。
- **Offline Nodes** 表：元数据中存在但当前不在线的节点；展示节点名、DC/Rack、状态和 removed 节点的 forget 操作。

点击节点名会打开**节点启动配置快照**弹窗：

![节点配置快照](../pics/console/07-node-config-dialog_cn.jpg)

弹窗展示节点进程启动时捕获的 `config.yaml` 快照，敏感凭证会做脱敏。点击节点名时**不会重新读取磁盘上的配置**；需要最新配置请重启节点。

## 2. 按 DC 分组视图

![节点列表 - 按 DC 分组](../pics/console/07-node-list-dc_cn.jpg)

点击 **Group by DC**，节点按 DC → Rack → Node 折叠展示。每个 DC 标题展示：

- 节点数和 Rack 数
- 该 DC 的参考使用率和偏差
- 均衡状态标签（Balanced / Rebalance needed）
- 与集群参考使用率的差值（`+x%` / `-x%`）

未配置 Rack 的节点会放在单独的未分组区域，而不是伪装成某个 Rack。创建 rebalance/decommission 任务前可以用该视图确认拓扑配置与组内平衡情况。

## 3. 污点、Active 与在线/离线节点

**Status** 列为每个在线节点提供开关，两个状态是 **Active** 和 **Taint**：

- **Active**：正常节点，可参与新数据放置和目标选择。
- **Taint**：节点不再接收新写入/放置。已有数据保留，后续可通过 rebalance 或 decommission 任务排水。

点击开关会弹出确认框，确认后修改节点状态，变更会通过集群同步。

相关状态：

- **Decommission / Removed**：节点处于下线/移除生命周期时以标签展示；失败或取消的 decommission 可能显示 **Rerun** 入口。
- **Forget**：仅对已 removed 的离线节点可用，删除节点状态记录后该节点可作为新成员重新加入。请谨慎操作。

> 设置污点不会删除节点上的 fragment，只改变写入与放置行为。

## 4. 清理缓存

勾选一个或多个节点后点击 **Clear Cache**：

![清理缓存弹窗](../pics/console/07-node-clear-cache_cn.jpg)

弹窗展示目标节点和缓存类型复选框：**User**、**Policy**、**Bucket**、**Group**、**Notification**。选择需要清理的缓存类型后点击 **Confirm**，请求会发送到所有选中节点并显示各节点结果。当配置变更（用户、策略、桶、组、通知）没有及时在其它节点生效时可以使用。

## 5. 相关维护任务入口

节点列表是维护任务的常见入口：

- **Rebalance**：见[任务中心](console-tasks_cn.md)，在 leader 上创建，按磁盘占用均衡（可选 DC 范围）。
- **Decommission**：将节点上的全部 fragment 迁走；源节点离线时需要 `forceRestore` 从其它节点重建（较慢）。
- **Replace Disk**：将数据从某节点的旧磁盘路径迁移到新磁盘路径。
- **Repair**：检查/修复指定节点或磁盘上的 fragment。
- **Cleanup**：清理节点上已授权的旧 boot target 或孤儿 fragment，支持 `dryRun` 预览。

## 6. 常见问题

- **均衡显示 N/A**：API 未能读取到足够的磁盘数据，或没有可参与计算的磁盘。
- **节点名不可点击 / 没有配置快照**：只有 `super_admin` 可以查看节点启动配置。
- **污点开关看起来没变化**：刷新页面或检查节点状态 API 结果；污点状态保存在 `node_status` 中。
- **节点恢复后仍显示离线**：确认节点进程和 gossip 成员关系正常；removed 节点需要先 **Forget** 才能以新成员重新加入。

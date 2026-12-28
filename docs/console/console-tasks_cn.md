**[English](console-tasks.md)**

# 任务中心与维护任务

任务中心管理长时间运行的维护任务：Rebalance、Repair、Replace Disk、Decommission 和 存储清理（Storage Cleanup）。创建任务仅 `super_admin` 可用。任务异步执行，创建后返回任务 ID，可以在 **Active Tasks**、**History Tasks** 和任务详情中查看进度。

## 1. 任务生命周期与互斥规则

状态值：`pending`、`running`、`completed`、`failed`、`cancelled`。

维护任务规则：

- 四种非清理维护任务（Rebalance、Repair、Replace Disk、Decommission）是集群级单例，并与**所有**维护任务（包括存储清理 Storage Cleanup）互斥。
- 存储清理（Storage Cleanup）与所有非清理维护任务集群级互斥，但**不同节点的 Storage Cleanup 可以并行**（同一节点单例）。
- 创建 Storage Cleanup 还会经过 Rebalance Resume Guard：存在 pending/running rebalance，或未消解的 `completed + topology_changed` 历史时，创建返回 409。
- 取消维护任务会等待 Worker 确认退出，取消请求可能需要几秒才把任务状态变为 `cancelled`。

## 2. 创建 Rebalance 任务

![创建 Rebalance 任务](../pics/console/08-create-rebalance_cn.jpg)

选择类型 `rebalance`。页面会自动读取集群均衡度：

- 集群配置了 DC 时，需要点击选择某个 DC 作为执行范围；**All nodes** 仅作参考，不能跨 DC 运行。
- 只有所选范围的偏差大于 5% 时，创建按钮才会启用。
- 点击 **Re-check** 可重新读取均衡指标。

## 3. 创建 Repair 任务

![创建 Repair 任务](../pics/console/08-create-repair_cn.jpg)

选择类型 `repair`，选择节点和可选磁盘。磁盘留空表示检查该节点全部磁盘。Repair 检测并修复缺失/损坏的 fragment；发现无归属元数据的孤儿 fragment 时会记录，但**留给 Storage Cleanup 任务清理**。

## 4. 创建 Replace Disk 任务

![创建 Replace Disk 任务](../pics/console/08-create-replacedisk_cn.jpg)

选择类型 `replacedisk`，选择节点，再选择旧磁盘路径和新磁盘路径。任务会把旧磁盘上的 fragment 迁移到新磁盘。

## 5. 创建 Decommission 任务

![创建 Decommission 任务](../pics/console/08-create-decommission_cn.jpg)

选择类型 `decommission` 和下线源节点。如果源节点离线，需要开启 `forceRestore` 从其它节点重建 fragment（较慢）；源节点在线时直接从源节点迁移。

## 6. 创建 Storage Cleanup 任务

![创建 Storage Cleanup 任务](../pics/console/08-create-cleanup_cn.jpg)

选择类型 `cleanup`，选择目标节点并配置：

| 字段 | 说明 |
|---|---|
| Scan Mode | `target_orphans`（默认）、`fragment_orphans` 或 `unknown_report` |
| DryRun (read-only) | 默认 `false`（执行授权删除）；设为 `true` 只读预览。`unknown_report` 恒为只读报告 |

模式说明：

- `target_orphans`：具有 admitted owner 的旧 boot 迁移目标/tmp 文件。`dryRun=false` 删除授权文件，`dryRun=true` 只统计和报告。
- `fragment_orphans`：归属元数据不存在的孤儿 fragment 文件（`fragment_md` 无对象元数据，`part_fragments` 无上传/分片元数据）。创建不足 24 小时的 `part_fragments` 有保护期；Apply 会在删除文件和 locator 行之前重新校验 owner 元数据。
- `unknown_report`：对无法归类的文件生成只读报告，不删除也不移动文件。

无法验证、legacy 或不安全的文件会保留并在结果中报告。任务结束后查看结果 JSON（`deletedOrphanFragments`、`orphanFragments`、`skipped`、`completion.incompleteReason` 等）。

## 7. 运行中的任务

![Active Tasks](../pics/console/08-task-active_cn.jpg)

进入 **Tasks → Active Tasks**（`/tasks/active`）。列表展示 pending/running 任务的任务名、类型、状态、节点、进度、创建时间，以及有权限用户可用的 **Cancel Task**。可选择刷新间隔（5s/15s/30s/60s 或停止）并手动 **Refresh**。

点击任务名打开详情弹窗。点击 **Cancel Task** 会先确认，再发送取消请求，等待 Worker 退出后刷新列表。

## 8. 历史任务与任务详情

![History Tasks](../pics/console/08-task-history_cn.jpg)

进入 **Tasks → History Tasks**（`/tasks/history`）。页面列出已结束（completed/failed/cancelled）任务，并提供：

- 按任务类型和节点筛选
- 分页和每页数量选择
- **Refresh**
- 终态任务的 **Delete**
- **Cleanup Old Tasks**：按输入天数清理更早的历史任务

![任务详情](../pics/console/08-task-detail_cn.jpg)

点击任务名打开详情弹窗，展示任务名、类型、状态、节点、进度、时间、参数、结果输出 JSON 以及错误信息（如有）。独立详情页路径为 `/tasks/:id`。

## 9. 结果解读

- `completed` 只表示执行器正常结束，仍需查看输出 JSON 中的完整性字段（`completion.scanComplete`、`incomplete`、跳过样本和计数）。
- `failed` 可能是 DB、文件系统或租约错误，请查看 `errorMessage` 和输出错误。
- `cancelled` 在支持时会保留部分输出，请查看 `completion.incompleteReason` 和部分计数。
- 长任务会周期性上报进度，等待终态后再把结果视为最终结果。

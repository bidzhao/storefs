**[English](task.md)**

# 任务系统

StoreFS 提供了任务系统来执行后台管理操作。本文档介绍任务的概念、支持的任务类型以及如何使用它们。

## 概述

任务用于在集群上执行后台维护操作。任务通过 Admin API 创建，在目标节点上执行。每个任务都有完整的生命周期：

```
Pending → Running → Completed / Failed / Cancelled
```

### 任务生命周期

1. **Pending（待执行）** — 任务已创建并分配到目标节点
2. **Running（运行中）** — 任务正在目标节点上执行
3. **Completed（已完成）** — 任务成功完成
4. **Failed（失败）** — 任务遇到错误终止
5. **Cancelled（已取消）** — 用户手动取消了任务

### 并发规则

| 任务类型 | 数据作用域 | 并发模式 | 限制 |
|---|---|---|---|
| `repair` | 单节点（默认全部磁盘，或指定单盘） | 集群单例 | 与其它维护任务互斥执行 |
| `replacedisk` | 单节点（旧盘 → 新盘） | 集群单例 | 与其它维护任务互斥执行 |
| `rebalance` | 全集群或单个 DC（可选 `dc`） | 集群单例 | 与其它维护任务互斥执行（仅 leader 节点） |
| `decommission` | 单个源节点，数据迁移到其他节点 | 集群单例 | 与其它维护任务互斥执行 |
| `cleanup` | 单节点（该节点全部本地配置磁盘） | 节点单例（不同节点可并行） | 同节点单例；与非 cleanup 维护任务集群级互斥（默认 Apply，`dryRun=true` 只读） |

四类非 cleanup 维护任务（`repair`、`replacedisk`、`rebalance`、`decommission`）是**集群级单例**，与包含 `cleanup` 在内的所有维护任务互斥。

`cleanup` 与所有非 cleanup 维护任务**集群级互斥**，但多个 `cleanup` 任务可以在**不同节点并行执行**（同一节点最多一个 cleanup 处于 pending/running）。存在任意节点的非 cleanup 维护任务，或同一节点已有 cleanup 处于 pending/running 时，创建会被拒绝。

创建这五种任务都需要 **super_admin** 角色权限。

---

## 任务：`repair`（修复）

扫描并修复指定节点上损坏或丢失的文件片段。

### 作用域

**单节点**（`node` 必填）：默认扫描该节点全部配置磁盘上的片段，传入 `disk` 时只扫描该磁盘。修复过程中可能读取其他节点上的有效副本/分片用于重建，但修复对象是该节点/磁盘上的文件，不会把数据迁离该节点。

### 适用场景

- 磁盘出现坏道，部分片段 CRC 校验失败
- 节点宕机后重新加入集群
- 怀疑存在静默数据损坏，需验证片段完整性

### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `node` | string | 是 | 要修复的节点名称 |
| `disk` | string | 否 | 指定磁盘的绝对路径。不指定则修复节点上所有磁盘 |

### 执行流程

1. **计数** — 统计目标节点/磁盘在 `fragment_md` 和 `part_fragments` 表中的记录数
2. **验证** — 对每个片段进行本地校验：检查文件是否存在、大小是否匹配、CRC32 是否一致
3. **修复** 无效片段：
   - **副本策略（replicas）**：从其他节点读取有效副本，拷贝到本地并验证 CRC
   - **纠删码策略（erasure/ec）**：从其他节点收集可用分片，通过 Reed-Solomon 重建缺失分片并写入本地
   - **孤立片段**：如果对象/分块元数据已不存在，仅检测并在结果中计入 `orphanedFiles`，**不删除**；请使用 `cleanup` 任务的 `mode=fragment_orphans` 回收（同时覆盖 `fragment_md` 和 `part_fragments`）

### MCP 工具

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

### 结果字段

| 字段 | 说明 |
|---|---|
| `totalFiles` | 扫描的记录总数 |
| `totalBytes` | 所有扫描片段的字节总数 |
| `validFiles` | CRC 校验通过的片段数 |
| `repairedFiles` | 成功修复的片段数 |
| `failedFiles` | 无法修复的片段数 |
| `skippedFiles` | 因取消而跳过的片段数 |
| `orphanedFiles` | 检测到并留给 `cleanup`（`mode=fragment_orphans`）处理的孤立片段数 |
| `successPercent` | (valid + repaired) / total × 100 |

---

## 任务：`replacedisk`（替换磁盘）

将旧磁盘上的所有数据迁移到同一节点的新磁盘上。通常在物理磁盘故障或需要更换时使用。

### 作用域

**单节点、单组磁盘**（`nodeName` 必填）：把该节点 `oldDiskPath` 上的碎片迁移到 `newDiskPath`，不会扫描其他节点，也不会处理该节点的其他磁盘。

### 适用场景

- 磁盘报告 I/O 错误，需要更换
- 升级到更大容量的磁盘
- 需要更改磁盘挂载点

### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `oldDiskPath` | string | 是 | 旧磁盘的绝对路径（必须与节点配置中的 `path` 一致） |
| `newDiskPath` | string | 是 | 新磁盘的绝对路径 |
| `nodeName` | string | 是 | 执行此任务的节点名称 |

### 执行流程

1. **计数** — 统计旧磁盘路径在 `fragment_md` 和 `part_fragments` 表中的记录数
2. **创建** 新磁盘目录（如果不存在）
3. **对每个片段**：
   - 计算相对于旧磁盘的路径
   - 构建新磁盘下的新路径
   - 创建中间目录
   - 将文件拷贝到新位置
   - 更新数据库记录中的路径和 `diskDir`
   - 如果数据库更新失败，回滚（删除已拷贝的文件）

### MCP 工具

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

### 结果字段

| 字段 | 说明 |
|---|---|
| `totalFiles` | 待迁移的记录总数 |
| `totalBytes` | 所有迁移片段的字节总数 |
| `successFiles` | 成功迁移的片段数 |
| `failedFiles` | 迁移失败的片段数 |
| `skippedFiles` | 因取消而跳过的片段数 |
| `successPercent` | success / total × 100 |

---

## 任务：`rebalance`（再平衡）

在集群范围内重新平衡存储占用，使各磁盘不会显著过载或空置。**仅在 raft leader 节点运行**，与 `repair`、`replacedisk`、`decommission`、`cleanup` 互斥。

### 作用域

**全集群或单个 DC**：
- 指定 `dc` 时，只在该 DC 内的节点/磁盘之间选择迁移源和目标。
- 未指定 `dc` 时作用域为全集群，但仅当所有节点都未配置 DC 时才允许；多 DC 集群必须显式选择一个 DC。
- 任务本身只在 raft leader 上执行，但维护互斥仍是集群级的。

### 适用场景

- 新增节点/磁盘大部分为空，而现有磁盘已满
- decommission 或替换磁盘后磁盘占用失衡
- 希望主动保持磁盘均衡
- 多 DC 集群需要把再平衡限定在某个 DC 内

### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `dc` | string | 否 | 限定只在单个 DC 内执行；源磁盘和目标磁盘都限制在该 DC 内。`none` 表示未配置 DC 的节点。仅当所有节点均未配置 DC 时可省略；多 DC 集群必须显式指定 `dc`。 |

迁移计划根据当前集群平衡度自动计算。

### 创建方式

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

仅当所有节点均未配置 DC 时，`params` 才可为空。

在 Web 管理控制台打开 **任务 → 创建任务 → 容量再平衡**。平衡度面板会展示全集群和各 DC 的偏差；点击某一行即可选择执行范围。只有所选范围偏差大于 5% 时才允许创建。多 DC 集群中「全部节点」行仅作参考，必须选择一个 DC。

### 执行过程

1. **采集**所有在线节点的分盘用量。
2. **检查平衡度**；若所选范围的最大偏差在 5% 以内，任务立即退出（`already_balanced_within_5pct`），不迁移数据。
3. **规划**迁移（超预算的源磁盘 → 低于预算的目标磁盘），遵循反亲和与可选 `dc` 范围。
4. **迁移** fragment（worker 池）；源文件缺失时从其它 replica 或兄弟 shard 重建；若目标在拷贝后变为 taint 或不可写，则跳过该 fragment 并保留目标文件供后续 cleanup 处理。
5. **退出**条件：偏差回到 2% 以内、迁移队列耗尽，或遇到取消/拓扑变化。
6. 任务结果包含结构化 `balanceOutcome`、`exitReason`、`topologyChanged` 等字段，便于查看执行结果。

### 拓扑变化与自动重规划

- 运行期间发生拓扑变化（如节点 taint/active 切换、decommission/removed、节点加入/退出、重启或 leader 切换），当前任务会提前停止，结果为 `topologyChanged=true`、`exitReason=topology_changed`，并附带 `stopDetail` 说明。已成功迁移的数据保持一致；未完成迁移留下的目标文件由 cleanup 任务处理。
- 拓扑恢复稳定后，leader 会自动创建后续 rebalance 任务，自动沿用原 `dc` 范围并带 `autoReplan=true`，无需人工再次创建。连续多次被拓扑打断时会有退避和最大连续自动重规划次数限制；达到限制后自动重规划停止，直到某次 rebalance（手动或自动）以 `balanceOutcome=converged` 完成才会重置。
- 成功创建其它手动维护任务时，会取消尚未执行的自动重规划。存在 pending/running rebalance 或未消解的 `completed + topology_changed` rebalance 历史时，不能创建 `cleanup` 任务（见下方 cleanup 说明）；等到后续 rebalance 收敛完成后即可恢复。
- leader 切换后，新 leader 在拓扑稳定且没有其它 pending/running 维护任务时，可恢复最近一次被中断的 rebalance 意图。
- `cleanup` 任务不会修改 rebalance 的自动重规划定时器、计数或历史记录。

### 结果字段

| 字段 | 说明 |
|---|---|
| `phase` | 最终执行阶段 |
| `totalPlanned` | 规划的迁移数 |
| `migratedFiles` | 成功迁移的 fragment 数 |
| `migratedBytes` | 迁移的总字节数 |
| `failedFiles` | 迁移失败的 fragment 数 |
| `skippedFiles` | 跳过的 fragment 数（目标被 taint 等） |
| `targetTaintedSkips` | 因目标变为不可写而跳过的 fragment 数 |
| `imbalanceBefore` / `imbalanceAfter` | 迁移前后最大偏差（×100 %） |
| `topologyChanged` | 是否因拓扑变化而停止 |
| `stopDetail` | 可选的停止诊断信息（例如哪个节点发生了变化） |
| `exitReason` | `balanced` / `migrated` / `topology_changed` / `cancelled`（及其它停止原因） |
| `balanceOutcome` | `converged` / `not_converged` / `unknown` |
| `noTargetDisks` | 是否存在可用的目标磁盘 |
| `startTime` / `endTime` / `duration` | 时间信息 |

Rebalance 完成后，已成功迁移的文件受对象元数据引用，`cleanup` 不会删除它们；被中断或失败的迁移可能在新盘留下旧 boot target/tmp 文件，可用 `cleanup` 任务先 `dryRun=true` 预览再回收。

---

## 任务：`decommission`（节点下线）

将节点上的**全部**数据迁出，使其可从集群移除。与 `repair`、`replacedisk`、`rebalance`、`cleanup` 互斥。

### 作用域

**单个源节点，目标范围为集群**（`nodeName` 必填）：被指定的节点是迁出源节点，其碎片会根据存储策略和 DC 约束迁移到集群内其他符合条件的节点/磁盘。源节点在线时任务在源节点执行；源节点离线且 `forceRestore=true` 时在发起任务的节点执行，并从其他节点重建碎片。

### 适用场景

- 永久下线一台服务器
- 将存储整合到更少的节点

### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `nodeName` | string | 是 | 要下线的节点（其 fragment 被迁出） |
| `forceRestore` | bool | 否 | 当源节点**离线**时设为 `true`：从兄弟 shard/replica 重建其 fragment（比在线迁移慢）。离线源节点且 `forceRestore=false` 会被 `409` 拒绝。 |

### 执行过程

1. **校验**源节点在线（或已设 `forceRestore`），且剩余可承载节点数满足全部存储策略的冗余要求。
2. **标记**节点为 `decommission`（任务开始即阻断写入）。
3. **迁移** `completed` fragment 优先，随后是 `pending`/`failure` fragment（最后处理，30 分钟超时）。
4. **校验**源节点已清空、等待 gossip 传播、二次扫描后，原子地将节点置为 `removed` 且任务置为 `completed`。

### MCP 工具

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

### 结果字段

| 字段 | 说明 |
|---|---|
| `phase` | `completed` / `pending_timeout` / `migrated` / `cancelled` / `blocked` |
| `totalFragments` | 源节点上的 fragment 总数 |
| `migratedFiles` / `migratedBytes` | 成功迁移的 fragment 数 / 字节数 |
| `failedFiles` | 迁移失败的 fragment 数 |
| `skippedFiles` | 跳过的 fragment 数（软删桶等） |
| `pendingTotal` / `pendingMigrated` / `pendingUnmoved` | pending 类 fragment 计数 |
| `nodeEmpty` | 源节点是否已完全清空 |
| `exitReason` | `completed` / `pending_timeout` / `queue_exhausted` / `cancelled` |

---

## 任务：`cleanup`

清理指定节点已配置本地磁盘中的旧 boot 迁移遗留文件。任务类型为 `cleanup`，任务实例名称形如 `cleanup-<节点>-<时间戳>`。

### 作用域

**单节点**（`nodeName` 必填）：扫描该节点上全部已配置的本地磁盘 root。没有 `dc` 参数，也不执行集群级扫描；扫描和删除都限制在该节点已验证的磁盘 root 内。不同节点的 cleanup 任务可以并行执行，但 cleanup 仍与所有非 cleanup 维护任务保持集群级互斥，且同节点单例。

自动后台服务只清理当前 boot 内存中的 orphan 目标；**不会自动遍历磁盘或删除旧 boot/legacy 文件**。历史遗留文件会一直占用磁盘，直到管理员显式创建 `cleanup` 任务处理。

### 适用场景

- 升级或重启后，预览之前中断/失败的 `rebalance`、`replacedisk`、`decommission` 留下的旧 boot target/tmp 文件
- 回收已确认无引用、可以安全删除的旧 boot 迁移目标磁盘空间
- 回收归属对象或 multipart 元数据已不存在的 `fragment_md` / `part_fragments` 孤儿记录及文件（`fragment_orphans`）
- 对无法归类的文件生成有界只读清单（`unknown_report`）

### 模式

| `mode` | `dryRun` | 行为 |
|---|---|---|
| `target_orphans`（默认） | `true` | 只读预览：报告候选旧 boot target/tmp 文件及估算字节，不删除任何文件 |
| `target_orphans`（默认） | `false`（默认） | **Apply**：仅删除已校验且无引用的旧 boot target/tmp 文件，返回删除数量与释放字节数 |
| `fragment_orphans` | `true` | 只读预览：报告归属元数据已不存在的 `fragment_md` / `part_fragments` locator 行 |
| `fragment_orphans` | `false`（默认） | **Apply**：重新校验归属缺失、磁盘 root/文件安全后删除文件并条件删除 locator 行；创建时间不足 24h 的 `part_fragments` 会被保护（防止误删进行中的 UploadPart 候选） |
| `unknown_report` | 忽略（恒只读） | 对无法归类的文件生成只读报告，永不删除或升级为可删除 |

**默认行为**：省略 `dryRun` 即 `dryRun=false`（Apply）。首次使用请务必设置 `dryRun=true` 预览。

### 参数

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `nodeName` | string | 是 | 目标节点名称（必须在线且非 decommission/removed/forgotten） |
| `mode` | string | 否 | `target_orphans`（默认）、`fragment_orphans` 或 `unknown_report` |
| `dryRun` | boolean | 否 | 默认 `false`（`target_orphans` / `fragment_orphans` 执行 Apply）；`true` 为只读预览；拒绝 `apply`/未知参数/尾随字段 |

### 创建方式

```bash
# MCP — 推荐先预览
storefs_create_cleanup_task(nodeName: "node1", mode: "target_orphans", dryRun: true)

# MCP — Apply 旧 boot 目标清理
storefs_create_cleanup_task(nodeName: "node1")

# MCP — 预览 / Apply 孤儿 fragment 清理
storefs_create_cleanup_task(nodeName: "node1", mode: "fragment_orphans", dryRun: true)
storefs_create_cleanup_task(nodeName: "node1", mode: "fragment_orphans")

# MCP — 未知文件只读报告
storefs_create_cleanup_task(nodeName: "node1", mode: "unknown_report")

# CLI — 预览 / Apply / fragment orphans / unknown_report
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

在 Web 管理控制台打开 **任务 → 创建任务 → 存储清理**，选择在线节点、模式和 DryRun 开关；默认 DryRun 关闭（即 Apply），表单会显示警告提示。

### 推荐操作流程

1. 先用目标 `mode` 和 `dryRun=true` 预览（`target_orphans` 或 `fragment_orphans`）。
2. 检查任务输出中的 `candidates`、`candidateBytes`、`scanScope`、`completion` 和 `skipped`。
3. 确认候选无误后执行默认 Apply（`dryRun=false`）；`target_orphans` 查看 `deletedTargets`/`deletedTmps`/`bytesFreed`，`fragment_orphans` 查看 `orphanFragments`/`deletedOrphanFragments`/`deletedOrphanFragmentBytes`。
4. 对无法归类的文件单独运行 `mode=unknown_report`；该模式恒只读。
5. Apply 任务被取消或失败时，部分结果会保留在任务输出中，可新建 `cleanup` 任务继续；节点重启后旧的 pending cleanup 任务不会自动接管，必须重新创建。

### 删除范围与保留范围

`target_orphans` Apply 只会删除同时满足以下条件的文件：

- 属于终态的 `rebalance`、`replacedisk` 或 `decommission` 任务产生的旧 boot 迁移目标（或其临时文件），不属于 pending/running 任务
- 当前对象元数据或多段上传元数据均未引用该文件
- 文件归属证据和磁盘身份校验通过且未发生变化
- 是已验证磁盘根目录下的普通文件（非 symlink，目录未被替换）
- 目标磁盘配置了显式 `root_id` 且通过身份校验

以下文件会被保留并在结果中报告：`legacy_unowned` 旧格式遗留文件、缺少持久归属证据的文件（`owner_unverified`）、磁盘身份变化或无法验证磁盘根目录的文件（`root_unverified`）、仍被对象/分片元数据引用的文件（`locator_ref`）、属于 pending/running 任务的文件（`task_running`）、归属任务已不存在的文件（`task_missing`）、归属任务类型冲突（`owner_conflict`）、symlink/非普通文件以及当前 boot 文件（`current_boot`）。

`fragment_orphans` Apply 只会删除同时满足以下条件的 locator 行及其文件：

- `fragment_md` 行对应的 `object_md` 和 `object_v_md` 均不存在，或 `part_fragments` 行对应的 `parts` / `multipart_uploads` 元数据不存在，且 `part_fragments` 创建时间超过 24 小时（避免误删进行中的 UploadPart 候选）
- 删除前在数据库事务内再次校验归属仍缺失；如果归属出现或 multipart upload 不是 active 状态，保留（`owner_present` / `owner_not_visible`）
- locator 行仍与扫描时的 path/disk 快照一致（`locator_missing` / `locator_changed` 会保留）
- 路径位于配置的磁盘 root 下且 `root_id`/RootIdentity 校验通过，否则保留（`outside_roots` / `root_unverified` / `unsafe_file`）
- 通过已验证的 root handle 删除物理文件，再条件删除 locator 行；物理文件已不存在时仍可清理残留 locator 行

每次 unlink 前都会重新校验任务状态、对象/分片引用、磁盘身份和文件归属；任何一项发生变化都会保留文件。`repair` 只检测并报告孤立片段（`orphanedFiles`），不再执行删除，统一交给 `cleanup` 的 `mode=fragment_orphans` 处理。

### 配置前提

要在 Apply 模式删除文件，需要给每个待清理磁盘配置唯一且稳定的 `root_id`。未配置 `root_id` 时，旧 boot 文件和孤儿 fragment 文件都无法获得删除授权，会被保留并报告为未验证。

不要手工删除隐藏的 `.s3storage-*` 控制目录（例如 retired-source 或 target-attempt 状态目录），它们保存了读写和清理所需的安全记录。

### 结果字段

| 字段 | 说明 |
|---|---|
| `mode` | `target_orphans`、`fragment_orphans` 或 `unknown_report` |
| `apply` | `target_orphans` 或 `fragment_orphans` 且 `dryRun=false` 时为 `true`；只读运行的删除字段恒为 0 |
| `scanScope` | 请求/实际覆盖的根目录、各 root 状态、扫描条目数及错误 |
| `completion` | `scanComplete`、`incomplete`、`incompleteReason`（`scanComplete=true` 仅表示本次定义范围扫描结束，不代表全盘稳定快照） |
| `entriesScanned` | 扫描的文件系统/DB locator 条目总数 |
| `candidates` / `candidateBytes` | 当前模式的候选数量及估算字节 |
| `orphanFragments` / `orphanFragmentBytes` | `fragment_orphans` 模式的孤儿 fragment 候选数量及字节 |
| `deletedOrphanFragments` / `deletedOrphanFragmentBytes` | `fragment_orphans` 模式删除的 locator/文件数量及释放字节 |
| `unknownFiles` / `unknownBytes` | `unknown_report` 模式返回的未知文件统计 |
| `deletedTargets` / `deletedTmps` / `bytesFreed` | `target_orphans` Apply 模式删除的目标文件数、临时文件数及释放字节；`bytesFreed` 同时统计孤儿 fragment 文件释放字节 |
| `skipped` | 各类保留原因的数量（见上方保留范围） |
| `samples` / `errors` | 有界诊断样本与错误 |
| `duration` | 任务耗时 |

### 状态映射

- **completed（已完成）**：扫描正常结束，或仅遇到文件系统变化（`filesystem_changed`）；请查看 `completion.incomplete`、`samples`/`errors`。
- **completed（部分报告）**：`unknown_report` 触发资源上限时 `completion.incomplete=true`、`completion.incompleteReason=resource_limit`、`completion.scanComplete=false`；部分报告不会自动合并为完整报告。
- **failed（失败）**：数据库错误、boot lease 丢失、磁盘根目录不安全/无法验证或运行时校验失败；不会把不完整结果当作完整删除成功。
- **cancelled（已取消）**：管理员取消后停止后续删除并保留部分结果，`incompleteReason=cancelled`。

### 前提与限制

- 创建 `cleanup` 任务需要 `super_admin`。
- 目标节点必须在线，且不能处于 `decommission`、`removed` 或已 forget 状态。
- 四类非 cleanup 维护任务（`repair`、`replacedisk`、`rebalance`、`decommission`）为集群级单例，与 `cleanup` 互斥。
- `cleanup` 可以在不同节点并行执行，但同一节点同一时刻只能有一个 pending/running 的 cleanup 任务；同节点重复创建会被拒绝。
- 任意节点存在非 cleanup 维护任务 pending/running 时，创建 `cleanup` 会被拒绝。
- 存在 pending/running rebalance 或未消解 `completed + topology_changed` rebalance 历史时，创建会返回 `409` 被拒绝；等待后续 rebalance 收敛完成后才允许创建。
- 创建 `cleanup` 不会修改 rebalance 自动重规划定时器/计数，也不会修改数据面状态。
- 参数创建后不可修改；执行不会修改对象数据或元数据。
- 节点在 pending cleanup 启动前重启时，该任务会失败，需要重新创建。

---

## 任务管理

### 列出任务

```bash
# MCP
storefs_list_tasks(page: 1, pageSize: 20, status: "running")

# REST
GET /api/tasks?page=1&pageSize=20&status=running
```

### 查看任务详情

```bash
# MCP
storefs_get_task(taskId: "123456")

# REST
GET /api/tasks/123456
```

### 取消任务

```bash
# MCP
storefs_cancel_task(taskId: "123456")

# REST
POST /api/tasks/123456/cancel
```

取消维护任务会通知执行器停止，并等待 Worker 确认退出后才释放集群级维护互斥。若执行节点为 `Unknown`/`Offline`，或跨节点取消无法绑定到当前 Worker 实例（例如滚动升级期间对旧版本节点的取消），会 fail-closed 返回 `409`，任务保持 `running`，不会在未确认退出时标记为 `cancelled`。

### 强制取消任务（super_admin）

```bash
# MCP
storefs_force_cancel_task(taskId: "123456")

# REST
POST /api/tasks/123456/force-cancel
```

对于维护任务，强制取消**不会**跳过 Worker 退出确认，也不会伪造已停止状态。若 Worker 无法确认退出（例如执行节点离线/未知），任务保持活跃并继续占用维护互斥；仅在确认执行节点不可恢复后使用。`completed`/`failed` 终态不会被覆盖。

### 删除任务

```bash
# MCP
storefs_delete_task(taskId: "123456")

# REST
DELETE /api/tasks/123456
```

删除活跃维护任务会先取消并等待 Worker 确认退出。若取消/Worker 退出无法确认，或删除尚未消解的 `completed + topology_changed` rebalance 历史记录（仍受恢复/清理保护），返回 `409`。

### 清理旧任务

```bash
# MCP
storefs_cleanup_tasks(days: 30)

# REST
POST /api/tasks/cleanup
Content-Type: application/json

{ "days": 30 }
```

只删除终态任务。尚未消解恢复意图的 `completed + topology_changed` rebalance 记录会被保留（受保护历史），因此返回的清理数量可能小于旧终态任务数。

---

## 权限

| 操作 | 所需角色 |
|---|---|
| 列出/查看任务 | 任意已认证用户 |
| 创建 `repair` 任务 | `super_admin` |
| 创建 `replacedisk` 任务 | `super_admin` |
| 创建 `rebalance` 任务 | `super_admin` |
| 创建 `decommission` 任务 | `super_admin` |
| 创建 `cleanup` 任务 | `super_admin` |
| 取消任务 | 任意已认证用户（受 liveness 检查） |
| 强制取消任务 | `super_admin` |
| 删除任务 | 任意已认证用户 |
| 清理旧任务 | `super_admin` |
| 回填 target_node | `super_admin` |
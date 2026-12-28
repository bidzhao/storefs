**[English](dc.md)**

# 数据中心（DC）感知

StoreFS 支持 **数据中心（Data Center, DC）感知**能力，可以将数据副本和纠删码分片放置在不同的物理位置，提高对机房级或机架级故障的容错能力。本文档涵盖架构设计、配置方法、策略约束、放置算法、拓扑管理和运维操作。

---

## 概述

### 什么是 DC 感知？

DC 感知允许为集群中的每个节点打上 **数据中心**（`dc`）和 **机架**（`rack`）标签。存储策略可以进一步约束数据的放置范围——例如"副本必须跨越至少 2 个 DC"或"该桶的所有分片必须留在 `dc1` 内"。

核心概念：

| 概念 | 说明 |
|---|---|
| **DC（数据中心）** | 物理位置分组。不同 DC 的节点在地理上分离，网络延迟较高。 |
| **Rack（机架）** | DC 内的子分组（物理机架）。目前由放置引擎隐式使用，策略不直接配置。 |
| **`none`** | 未配置 DC/Rack 时的默认值。`dc=="none"` 的节点被视为一个特殊的未命名 DC。 |
| **策略 DC 约束** | 策略可以指定数据允许存放的 DC 列表（`[]`=不限，`["dc1"]`=单 DC，`["dc1","dc2"]`=多 DC）。 |

### 设计决策

- **Rack 是隐式的**：策略不直接配置机架。机架分配由节点拓扑自动推导，放置引擎用于细粒度分布。
- **节点级硬反亲和**：同一个 fragment 的分片/副本绝不会落在同一节点上（强制保证）。对象级反亲和为软约束。
- **向后兼容**：策略中 `dc=[]` 表示遗留哈希环行为——不做 DC 限制，零回归问题。

---

## 配置

### 节点配置

每个节点在 YAML 配置文件中声明其 DC 和 Rack：

```yaml
cluster:
  node:
    name: node1
    dc: "dc1"        # 数据中心（默认："none"）
    rack: "rack-a"   # DC 内的机架（默认："none"）
    ...
```

DC/Rack 名称规则：

| 规则 | 说明 |
|---|---|
| 长度 | 1–32 个字符 |
| 字符 | 仅 `[a-z0-9_-]`（小写字母、数字、连字符、下划线） |
| 首字符 | 必须是字母（`a-z`） |
| 保留名 | `none`——未配置 DC/Rack 时使用，不允许显式分配 |
| 规范化 | 运行时自动 trim 空白 + 转小写 |

无效组合：`dc=="none" && rack!="none"` 会被拒绝（没有 DC 的节点不能配置 Rack）。

### 策略配置

策略携带一个 `dc` 字段，为允许存放数据的 DC 名称 JSON 数组：

```json
{
  "name": "cross-dc-replica",
  "type": "replicas",
  "replicas": 3,
  "dc": ["dc1", "dc2"]
}
```

| `dc` 值 | 行为 |
|---|---|
| `[]`（空） | 遗留模式——不做 DC 限制。放置使用全集群哈希环。 |
| `["none"]` | 数据仅放在 `dc=="none"` 的节点上（未配置 DC 的节点）。 |
| `["dc1"]` | 所有分片/副本必须放在 `dc1` 内的节点上。 |
| `["dc1", "dc2"]` | 分片/副本在列出的 DC 间分布。 |

### 冗余校验

创建策略时，StoreFS 会校验允许 DC 内的可用节点数是否满足冗余要求：

- **无 DC 约束（`[]`）**：按全集群配置节点数校验。
- **单 DC（`["dc1"]`）**：按 `dc1` 内配置的节点数校验。
- **多 DC**：按所有列出 DC 的配置节点数之和校验。
- 校验使用 **配置节点数**（包含 taint/离线节点），而非仅活跃节点。

如果策略需要 N 个副本/分片但允许 DC 内的配置节点数不足 N，创建操作会被拒绝并返回 `400` 错误。（策略的放置字段——`type`/`dc`/`replicas`/`dataShards`/`parityShards`——创建后不可变，故此冗余校验仅在创建时进行。）**此创建时校验使用配置节点数；实际写入使用下方更严格的在线且可写节点校验。**

---

### 写入时在线节点要求与写入成功语义

> **重要**：创建策略时校验的是“配置节点数”；实际写入时执行更严格的运行时校验，只统计当前**在线且可写**节点。因此，策略可能创建成功，但后续写入时如果可用节点不足，仍然会失败。

可写目标节点必须同时满足：

- 当前处于活跃集群环中且**在线**（离线或已离开 gossip 的节点不计入）。
- 状态为**可写**：不是 `taint`、`removed`、`forgotten` 或 `decommission`。
- 当策略配置了非空 `dc` 约束时，节点必须属于策略允许的 DC 集合。

每次 fragment 写入（包括 PutObject、CopyObject、PostObject 以及 Multipart UploadPart）均适用：

- **副本策略（`replicas = N`）**：
  - 至少需要 `N` 个在线且可写的合格节点。
  - 选择 `N` 个不同节点作为目标。
  - **全部 `N` 个副本都写入成功，本次写入才算成功**。任意目标节点离线、写入失败或超时，本次写入失败，并回滚/清理已经写入的 fragment；不存在部分成功状态。
- **纠删码策略（`dataShards = k`，`parityShards = m`）**：
  - 至少需要 `k + m` 个在线且可写的合格节点。
  - 选择 `k + m` 个不同节点（每个节点写一个 shard）。
  - **全部 `k + m` 个 shard 都写入成功，本次写入才算成功**。任意 shard 写入失败都会导致本次写入失败并清理部分 fragment。
  - 读取容错与写入语义不同：对象成功提交后，读取阶段可通过 Reed-Solomon 重建容忍最多 `m` 个 shard 缺失/损坏，但这**不意味着写入时允许部分 shard 成功**。

如果策略允许的 DC 内（无 DC 约束时为全集群）在线且可写的合格节点不足，写入会被拒绝，不会提交新对象。节点动态加入/退出只影响后续写入的目标选择；已有数据不会自动迁移，容量/分布不均衡由 `rebalance` 任务兜底。

---

## 放置算法

放置引擎（placement logic）执行 **三级确定性分配**：

### 第一级：DC 均分

分片/副本在策略允许的 DC 间 **均匀分布**。当总副本数不能整除时，余数槽位通过 key 哈希偏移分配。

```
示例：6 个副本，dc=["dc1", "dc2"]
→ dc1 分配 3 个，dc2 分配 3 个

示例：5 个副本，dc=["dc1", "dc2"]
→ dc1 分配 3 个（余数），dc2 分配 2 个
```

### 第二级：机架选择

在每个 DC 内，节点按机架分组。引擎使用 `hash(key + RackSalt)` 作为起始点，然后循环选择 N 个不同的机架：

- **机架数 ≥ 需要**：选择 N 个不同机架（每个机架放 1 个分片）。
- **机架数 < 需要**：保证每个机架至少 1 个分片，剩余按节点数填充。

### 第三级：节点选择

在选定的机架内，通过哈希环遍历选择具体节点。

### 快速路径

对于单 DC、单 rack 场景，引擎使用优化的快速路径，跳过多级计算。

---

## 拓扑管理

每个节点的拓扑（DC/Rack）**唯一权威来源是节点启动配置文件中的 `dc` 和 `rack` 字段**。不存在待确认值、两阶段确认或审批步骤。

### 拓扑如何生效

启动时，`applyTopologyOnStartup` 会比较 config 中的 `dc`/`rack` 与 `node_status` 表中已存的生效值：

- **首次启动 / 新节点** — 将 config 值写入 `node_status`。
- **config 未变化** — 什么都不做（幂等，不广播）。
- **config 已变化** — 将新值写入 `node_status`，然后广播拓扑变更通知，使所有节点刷新缓存。

修改节点 DC/Rack 的方法：编辑 config，重启节点。变更在该节点下次启动时立即生效。

> **数据不会自动迁移。** 修改已持有 fragment 的节点的 DC/Rack 只改变后续写入的放置语义。如果现有数据需要与新拓扑对齐，请之后再运行 `rebalance`（可用 `dc` 限定范围）或 `decommission`。

### API 端点

| 端点 | 方法 | 认证 | 说明 |
|---|---|---|---|
| `/api/topology/status` | GET | 需要 | 返回所有节点的生效 DC/Rack（只读） |
| `/api/topology/notify` | POST | 不需要（内部） | 通知其他节点拓扑已变化 |

### 状态响应格式

```json
{
  "success": true,
  "nodes": [
    {
      "nodeName": "node1",
      "dc": "dc1",
      "rack": "rack-a",
      "status": "active"
    }
  ]
}
```

### 拓扑变更通知

当节点启动时应用了变更后的拓扑，它会通过 REST API 向所有其他节点广播通知。每个接收节点从数据库刷新本地拓扑缓存，不重建哈希环。

### 周期性哈希探测

每分钟，每个节点计算拓扑内容的哈希值（node_name + dc + rack + status）。如果与上次探测的哈希不同，则从数据库刷新拓扑缓存。这作为 gossip 通知丢失时的兜底机制。

---

## Admin API：集群平衡度

集群平衡度端点支持可选的 `dc` 参数来查询单 DC 平衡度：

```
GET /api/balance?dc=dc1
```

| 参数 | 说明 |
|---|---|
| `dc`（可选） | 限定到指定 DC。省略 = 全集群。`dc=none` = 未配置 DC 的节点。 |

### 响应格式

```json
{
  "success": true,
  "referenceUsage": 72.5,
  "deviation": 12.3,
  "eligibleCount": 3,
  "needsRebalance": true,
  "scopeDc": "",
  "scopeProvided": false,
  "byDc": [
    {"dc": "dc1", "referenceUsage": 70.1, "deviation": 8.2, "eligibleCount": 5, "needsRebalance": true, "vsCluster": -2.4},
    {"dc": "dc2", "referenceUsage": 78.9, "deviation": 15.6, "eligibleCount": 3, "needsRebalance": false, "vsCluster": 6.4}
  ]
}
```

当提供了 `dc` 作用域时，顶层指标已经代表该 DC，`byDc` 为空（避免重复）。

### 参数校验

查询参数中的 DC 名称遵循与策略 DC 相同的规则（`^[a-z][a-z0-9_-]{0,31}$`，`none` 保留）。非法名称返回 `400`。

---

## 运维任务的 DC 感知

所有四种运维任务（rebalance、decommission、repair、replacedisk）都遵守 DC 约束。

### 带 DC 作用域的 Rebalance

`rebalance` 任务接受可选的 `dc` 参数：

```json
{
  "type": "rebalance",
  "params": {
    "dc": "dc1"
  }
}
```

| `dc` 值 | 执行范围 |
|---|---|
| 省略 / 空 | **仅当所有节点未配置 DC**（`dc=="none"`）时有效。集群有 ≥1 个实际 DC 时，省略 `dc` 将被拒绝——必须显式指定一个 DC。 |
| `"dc1"` | 仅在 `dc1` 内执行——源和目标节点都必须属于 `dc1` |
| `"none"` | 仅处理 `dc=="none"` 的节点；若无此类节点则失败 |

### 带 DC 安全校验的 Decommission

在 decommission 节点之前，StoreFS 会校验每个策略允许 DC 内的剩余可用节点数是否仍满足冗余要求。如果策略将数据约束到 `dc1`，`dc1` 内剩余节点必须仍然达到副本/分片数量要求。

```json
{
  "type": "decommission",
  "params": {
    "nodeName": "node3",
    "forceRestore": false
  }
}
```

### Repair 和 ReplaceDisk

- **Repair**：本地重建天然 DC 兼容，因为它从同一 fragment 的兄弟分片读取（这些分片已经遵守 DC 约束）。
- **ReplaceDisk**：在同一节点内的磁盘间操作，DC 不相关。

---

## MCP 工具

MCP 服务器提供以下 DC 相关工具：

### 策略管理

```
storefs_create_policy(
  name: "cross-dc-policy",
  type: "replicas",
  replicas: 3,
  dc: ["dc1", "dc2"]    // DC 约束
)

storefs_update_policy(
  policyId: "123",
  dc: ["dc1", "dc2", "dc3"]
)

storefs_get_policy(policyId: "123")   // 返回中包含 DC
storefs_list_policies()                // 显示每个策略的 DC 约束
```

### 节点状态与拓扑

```
storefs_list_node_status()             // 包含 dc/rack

storefs_get_topology()                 // 获取拓扑（DC/Rack）状态
```

### 集群平衡度

```
storefs_get_cluster_balance()           // 全集群
storefs_get_cluster_balance(dc: "dc1")  // 限定到 dc1
```

### 任务创建

```
storefs_create_rebalance_task(dc: "dc1")   // 仅在 dc1 内 rebalance
```

---

## REST API 参考

### 创建带 DC 约束的策略

```
POST /api/policies
Content-Type: application/json

{
  "name": "multi-dc-erasure",
  "type": "ec",
  "dataShards": 4,
  "parityShards": 2,
  "dc": ["dc1", "dc2"]
}
```

### 创建策略时设置 DC 约束

> **说明**：策略创建后仅 `name` 可修改。`type`、`dc`、`replicas`、
> `dataShards`/`parityShards` 均不可变——如需调整 DC 约束，请新建策略并将桶指向它。

```
POST /api/policies
Content-Type: application/json

{
  "name": "multi-dc-erasure",
  "type": "ec",
  "dataShards": 4,
  "parityShards": 2,
  "dc": ["dc1", "dc2", "dc3"]
}
```

### 创建带 DC 作用域的 Rebalance 任务

```
POST /api/tasks
Content-Type: application/json

{
  "type": "rebalance",
  "params": {
    "dc": "dc1"
  }
}
```

---

## 示例场景

### 场景一：双 DC 部署

集群节点分布在两个数据中心：

```yaml
# node1 配置 (dc1)
cluster:
  node:
    name: node1
    dc: "dc1"
    rack: "rack-1a"
    ...
  seeds: ["192.168.1.10:7946"]

# node3 配置 (dc2)
cluster:
  node:
    name: node3
    dc: "dc2"
    rack: "rack-2a"
    ...
```

创建跨 DC 策略：

```bash
curl -X POST http://localhost:7946/api/policies \
  -H "Content-Type: application/json" \
  -d '{
    "name": "cross-dc-replica",
    "type": "replicas",
    "replicas": 3,
    "dc": ["dc1", "dc2"]
  }'
```

在此策略下放置的数据，其副本将跨两个 DC 分布。

### 场景二：修改节点的 DC

1. 编辑节点 config（`dc` / `rack`）并重启：

```yaml
cluster:
  node:
    name: node3
    dc: dc2
    rack: rack-2b
```

```bash
./s3storage -config config3.yaml
# 启动时新 DC/Rack 写入 node_status，并广播给其他节点
```

2. 验证生效拓扑：

```bash
curl http://localhost:7946/api/topology/status
# node3 现在报告 dc="dc2" rack="rack-2b"
```

3. 如果 node3 上的现有数据需要与新拓扑对齐，请运行 rebalance 或 decommission —— 仅改拓扑不会迁移数据。

### 场景三：在单个 DC 内执行 Rebalance

当只有某个 DC 需要重新平衡时（例如向 `dc1` 添加了新磁盘）：

```bash
curl -X POST http://localhost:7946/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "type": "rebalance",
    "params": { "dc": "dc1" }
  }'
```

这确保数据迁移保持在 `dc1` 内部，不会跨 DC 搬运数据。

### 场景四：在受约束 DC 内 Decommission 节点

尝试 decommission `dc1` 中的最后一个节点，而策略要求 3 个副本都在 `dc1` 内时，会被拒绝：

```bash
curl -X POST http://localhost:7946/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "type": "decommission",
    "params": { "nodeName": "node3" }
  }'
# 响应：400 — dc1 内节点数不足以满足策略要求
```

---

## 数据库 Schema

### `policies` 表

```sql
CREATE TABLE policies (
    ...
    dc            VARCHAR(256) NOT NULL DEFAULT '[]' COMMENT '允许的 DC JSON 数组 ([] = 不限制)',
    ...
);
```

### `node_status` 表

```sql
CREATE TABLE node_status (
    node_name               VARCHAR(128) NOT NULL,
    status                  VARCHAR(32)  NOT NULL DEFAULT 'active',
    dc                      VARCHAR(32)  NOT NULL DEFAULT 'none',
    rack                    VARCHAR(32)  NOT NULL DEFAULT 'none',
    topology_updated_at     DATETIME NULL COMMENT '上次实际 DC/Rack 变更时间',
    PRIMARY KEY (node_name)
);
```

---

## 内部架构

### 核心组件

| 组件 | 文件 | 职责 |
|---|---|---|
| **配置** | `internal/config/config.go` | `Node.DC`、`Node.Rack` 字段；YAML 解析 |
| **DB 层** | `internal/db/node_status.go` | `normalizeDCName()`、`UpsertNodeTopology()` |
| **哈希环与缓存** | `internal/store/ring.go` | `topologyCache`、`RefreshTopologyCache()`、`NodeTopology()`、周期性哈希探测 |
| **放置引擎** | placement logic | 三级确定性分配（DC → Rack → Node） |
| **策略** | `internal/db/policy_crud.go`、`internal/store/policy.go` | `DCSlice()`、`SetDCSlice()`、冗余校验 |
| **Rebalance** | `internal/task/rebalance_executor.go` | `ValidateScopeDC()`、`rebalanceScopeDC()`、DC 过滤磁盘采集 |
| **Decommission** | `internal/task/decommission_plan.go` | `policyDCResolver`、per-DC 冗余检查 |
| **Admin API** | `internal/admin/api/node.go`、`policy.go` | `/api/topology/*`、`/api/balance?dc=`、策略 DC CRUD |
| **Gossip** | `internal/gossip/gossip.go` | `SendTopologyChangeNotification()` |

### 数据流：放置

```
Policy.dc → Ring.topologyCache（DC/Rack 查找）
    ↓
DC 均分（均匀分配 + 余数哈希偏移）
    ↓
机架选择（hash(key+salt) 起始，循环 N 个不同机架）
    ↓
节点选择（机架内哈希环遍历）
```

### 数据流：拓扑变更

```
节点启动 config（dc/rack）→ applyTopologyOnStartup()
    ↓
UpsertNodeTopology(DB) → dc/rack = config 值
    ↓
SendTopologyChangeNotification() → REST POST 到所有对端
    ↓
每个对端：RefreshTopologyCache() → 重读 DB，更新 topologyCache
```

---

## 故障排查

### 策略 DC 校验失败

**现象**：`400 — not enough nodes: policy needs N nodes but only M configured in dc(s) [...]`

**原因**：策略允许的 DC 内配置节点数不足以满足所需的副本/分片数。

**解决方法**：
- 向允许的 DC 添加更多节点，或
- 放宽 DC 约束（向策略中添加更多 DC），或
- 减少副本/分片数量。

### Rebalance 报告 "no disks collected in dc X"

**现象**：`rebalance` 配合 `dc=X` 立即失败。

**原因**：没有可访问的节点具有 `dc==X`。可能因为：
- 该 DC 的所有节点都离线了，或
- DC 名称拼写错误（规范化后大小写敏感）。

**解决方法**：检查 `/api/topology/status` 确认节点 DC 分配。

### Decommission 被 DC 约束阻止

**现象**：Decommission 任务被拒绝，提示 DC 相关错误。

**原因**：移除源节点后，一个或多个策略 DC 内的剩余节点不满足冗余要求。

**解决方法**：先向受影响的 DC 添加节点。策略的 DC 约束创建后不可变，无法就地放宽——请新建一个允许更多 DC 的策略并将桶指向它。

### 拓扑变更未生效

**现象**：修改 config 中的 `dc`/`rack` 后，生效 DC 没有变化。

**原因**：拓扑仅在节点启动时应用，单纯修改 config 不会生效。

**解决方法**：用更新后的 config 重启节点，然后通过 `GET /api/topology/status` 确认。


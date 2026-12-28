**[中文版](dc_cn.md)**

# Data Center (DC) Awareness

StoreFS supports **Data Center (DC) awareness** to place data replicas and EC shards across different physical locations, improving fault tolerance against rack- or DC-level failures. This document covers the architecture, configuration, policy constraints, placement algorithm, topology management, and maintenance operations.

---

## Overview

### What is DC Awareness?

DC awareness allows you to assign each cluster node a **data center** (`dc`) and **rack** (`rack`) label. Storage policies can then constrain where data is placed — for example, "replicas must span at least 2 DCs" or "all shards for this bucket must stay in `dc1`".

Key concepts:

| Concept | Description |
|---|---|
| **DC (Data Center)** | A physical location group. Nodes in different DCs are separated by distance / network latency. |
| **Rack** | A sub-group within a DC (physical rack). Currently used for placement granularity but not configurable via policy. |
| **`none`** | Default value when no DC/Rack is configured. `dc=="none"` nodes are treated as belonging to a special unnamed DC. |
| **Policy DC constraint** | A policy can specify which DCs its data may reside in (`[]`=unrestricted, `["dc1"]`=single-DC, `["dc1","dc2"]`=multi-DC). |

### Design Decisions

- **Rack is implicit**: Policies do not configure racks directly. Rack assignment is derived from the node topology and used by the placement engine for fine-grained distribution.
- **Hard anti-affinity at node level**: A single fragment's shards/replicas never land on the same node (enforced). Object-level anti-affinity is soft.
- **Backward compatibility**: `dc=[]` in a policy means legacy hash-ring behavior — no DC restriction, zero regression.

---

## Configuration

### Node Configuration

Each node declares its DC and rack in the YAML config file:

```yaml
cluster:
  node:
    name: node1
    dc: "dc1"        # data center (default: "none")
    rack: "rack-a"   # rack within the DC (default: "none")
    ...
```

Rules for DC/Rack names:

| Rule | Detail |
|---|---|
| Length | 1–32 characters |
| Characters | `[a-z0-9_-]` only (lowercase letters, digits, hyphen, underscore) |
| First character | Must be a letter (`a-z`) |
| Reserved name | `none` — used when no DC/Rack is set; cannot be explicitly assigned |
| Normalization | Trim whitespace + lowercase at runtime |

Invalid combinations: `dc=="none" && rack!="none"` is rejected (a node without a DC cannot have a rack).

### Policy Configuration

Policies carry a `dc` field as a JSON array of allowed DC names:

```json
{
  "name": "cross-dc-replica",
  "type": "replicas",
  "replicas": 3,
  "dc": ["dc1", "dc2"]
}
```

| `dc` value | Behavior |
|---|---|
| `[]` (empty) | Legacy mode — no DC restriction. Placement uses the full cluster hash ring. |
| `["none"]` | Data only on nodes with `dc=="none"` (unconfigured DC nodes). |
| `["dc1"]` | All shards/replicas must be placed on nodes in `dc1`. |
| `["dc1", "dc2"]` | Shards/replicas are distributed across the listed DCs. |

### Redundancy Validation

When creating or updating a policy, StoreFS validates that enough nodes exist in the allowed DCs:

- **No DC constraint (`[]`)**: checks against total cluster node count.
- **Single DC (`["dc1"]`)**: checks against configured nodes in `dc1`.
- **Multiple DCs**: checks against the sum of all listed DCs' configured nodes.
- The check uses **configured node count** (includes taint/offline nodes), not just active ones.

If the policy requires `N` replicas/shards but fewer than `N` nodes are available in the allowed DCs, policy creation is rejected with a `400` error. (A policy's placement fields — `type`/`dc`/`replicas`/`dataShards`/`parityShards` — are immutable after creation, so this redundancy check only applies at create time.) **This creation-time check uses configured nodes; runtime writes use a stricter online writable node check described below.**

---

### Write-Time Online Node Requirement and Write Success Semantics

> **Important**: Policy creation checks the configured node count. Object writes perform a stricter runtime check using the currently online, writable nodes. A policy can therefore be created successfully even if a later write fails because too few eligible nodes are available at that time.

An eligible write target must satisfy all of the following:

- It is currently **online** in the active cluster ring (offline or gossip-left nodes do not count).
- It is **writable**: not `taint`, `removed`, `forgotten`, or `decommission`.
- It belongs to the policy's allowed DC set when the policy has a non-empty `dc` constraint.

For every fragment write (including PutObject, CopyObject, PostObject, and Multipart UploadPart):

- **Replicas (`replicas = N`)**:
  - At least `N` online writable eligible nodes are required.
  - The request selects `N` distinct nodes.
  - **All `N` replica writes must succeed** for the write to succeed. If any target is offline, fails, or times out, the write fails and already-written fragments are rolled back/cleaned up; there is no partial-success state.
- **Erasure Coding (`dataShards = k`, `parityShards = m`)**:
  - At least `k + m` online writable eligible nodes are required.
  - The request selects `k + m` distinct nodes (one shard per node).
  - **All `k + m` shard writes must succeed** for the write to succeed. Any shard write failure fails the write and partial fragments are cleaned up.
  - Read tolerance is different: after the object is committed, reads can tolerate up to `m` missing or corrupt shards via Reed-Solomon reconstruction, but this does **not** allow partial shard success during writes.

If fewer eligible online writable nodes are available in the allowed DCs (or in the cluster for unrestricted policies), the write is rejected without committing the new object. Dynamic node join/leave affects target selection for future writes only; existing data is not migrated automatically, and capacity/distribution imbalance is handled by the `rebalance` task.

---

## Placement Algorithm

The placement engine (`internal/store/placement.go`) performs **three-level deterministic allocation**:

### Level 1: DC Distribution

Shards/replicas are **evenly distributed** across the policy's allowed DCs. Remainder slots (when total replicas doesn't divide evenly) are assigned via key-hash offset.

```
Example: 6 replicas, dc=["dc1", "dc2"]
→ dc1 gets 3, dc2 gets 3

Example: 5 replicas, dc=["dc1", "dc2"]
→ dc1 gets 3 (remainder), dc2 gets 2
```

### Level 2: Rack Selection

Within each DC, nodes are grouped by rack. The engine selects racks using `hash(key + RackSalt)` as a starting point, then cycles through N distinct racks:

- **Racks ≥ needed**: picks N different racks (one shard per rack).
- **Racks < needed**: guarantees at least 1 shard per rack, then fills remaining by node count.

### Level 3: Node Selection

Within the selected rack, a hash ring walk selects specific nodes.

### Quick Path

For single-DC, single-rack scenarios, the engine uses an optimized fast path that skips multi-level computation.

---

## Topology Management

Each node's topology (DC/Rack) has a **single source of truth: the `dc` and `rack` fields in the node's startup config file**. There is no pending value, no two-phase confirmation, and no approve step.

### How Topology Is Applied

On startup, `applyTopologyOnStartup` compares the config `dc`/`rack` with the values stored in `node_status`:

- **First start / new node** — the config values are written to `node_status`.
- **Config unchanged** — nothing happens (idempotent; no broadcast).
- **Config changed** — the new values are written to `node_status`, then a topology-change notification is broadcast so every node refreshes its cache.

To change a node's DC/Rack: edit the config, restart the node. The change takes effect immediately on that node's next startup.

> **Data is not migrated automatically.** Changing the DC/Rack of a node that already holds fragments only changes placement semantics for future writes. Run a `rebalance` (optionally scoped with `dc`) or `decommission` afterwards if the existing data must align with the new topology.

### API Endpoints

| Endpoint | Method | Auth | Description |
|---|---|---|---|
| `/api/topology/status` | GET | Yes | Returns all nodes' effective DC/Rack (read-only) |
| `/api/topology/notify` | POST | No (internal) | Notifies other nodes that topology changed |

### Status Response Format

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

### Topology Change Notification

When a node applies a changed topology on startup, it broadcasts a notification to all other nodes via REST API. Each receiving node refreshes its local topology cache from the database without rebuilding the hash ring.

### Periodic Hash Probe

Every minute, each node computes a content hash of the topology (node_name + dc + rack + status). If the hash changes compared to the last probe, the topology cache is refreshed from the database. This serves as a fallback in case gossip notifications are lost.

---

## Admin API: Cluster Balance

The cluster balance endpoint supports an optional `dc` parameter to query per-DC balance:

```
GET /api/balance?dc=dc1
```

| Parameter | Description |
|---|---|
| `dc` (optional) | Filter to a specific DC. Omitted = whole cluster. `dc=none` = unconfigured nodes only. |

### Response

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

When a `dc` scope is provided, the top-level metrics already represent that DC, and `byDc` is empty (to avoid duplication).

### Validation

DC names in the query parameter follow the same rules as policy DC names (`^[a-z][a-z0-9_-]{0,31}$`, `none` reserved). Invalid names return `400`.

---

## Maintenance Tasks with DC Awareness

All four maintenance tasks (rebalance, decommission, repair, replacedisk) respect DC constraints.

### Rebalance with DC Scope

The `rebalance` task accepts an optional `dc` parameter:

```json
{
  "type": "rebalance",
  "params": {
    "dc": "dc1"
  }
}
```

| `dc` value | Execution scope |
|---|---|
| Omitted / empty | All nodes **only when every node has no DC configured** (`dc=="none"`). If the cluster has ≥1 actual DC, omitting `dc` is rejected — you must specify a single DC. |
| `"dc1"` | Only within `dc1` — both source and target nodes must be in `dc1` |
| `"none"` | Only nodes with `dc=="none"`; fails if no such nodes exist |

### Decommission with DC Safety

Before decommissioning a node, StoreFS validates that enough eligible nodes remain in each policy's allowed DCs to satisfy redundancy requirements. If a policy constrains data to `dc1`, the remaining nodes in `dc1` must still meet the replica/shard count.

```json
{
  "type": "decommission",
  "params": {
    "nodeName": "node3",
    "forceRestore": false
  }
}
```

### Repair and ReplaceDisk

- **Repair**: Local reconstruction is naturally DC-compatible since it reads from sibling shards within the same fragment (which already obey DC constraints).
- **ReplaceDisk**: Operates on disks within a single node, so DC is irrelevant.

---

## MCP Tools

The MCP server provides the following DC-related tools:

### Policy Management

```
storefs_create_policy(
  name: "cross-dc-policy",
  type: "replicas",
  replicas: 3,
  dc: ["dc1", "dc2"]    // DC constraint
)

storefs_update_policy(
  policyId: "123",
  dc: ["dc1", "dc2", "dc3"]
)

storefs_get_policy(policyId: "123")   // returns DC in response
storefs_list_policies()                // shows DC constraint per policy
```

### Node Status & Topology

```
storefs_list_node_status()             // includes dc/rack

storefs_get_topology()                 // get topology (DC/Rack) status
```

### Cluster Balance

```
storefs_get_cluster_balance()           // whole cluster
storefs_get_cluster_balance(dc: "dc1")  // filter to dc1
```

### Task Creation

```
storefs_create_rebalance_task(dc: "dc1")   // rebalance within dc1 only
```

---

## REST API Reference

### Create Policy with DC Constraint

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

### Set DC Constraint at Policy Creation

> **Note**: after a policy is created only its `name` can be changed. `type`,
> `dc`, `replicas`, and `dataShards`/`parityShards` are immutable — to change the
> DC constraint, create a new policy and point the bucket at it.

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

### Create Rebalance Task with DC Scope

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

## Example Scenarios

### Scenario 1: Two-DC Deployment

A cluster with nodes spread across two data centers:

```yaml
# node1 config (dc1)
cluster:
  node:
    name: node1
    dc: "dc1"
    rack: "rack-1a"
    ...
  seeds: ["192.168.1.10:7946"]

# node3 config (dc2)
cluster:
  node:
    name: node3
    dc: "dc2"
    rack: "rack-2a"
    ...
```

Create a cross-DC policy:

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

Data placed under this policy will have replicas spread across both DCs.

### Scenario 2: Change a Node's DC

1. Edit the node's config (`dc` / `rack`) and restart it:

```yaml
cluster:
  node:
    name: node3
    dc: dc2
    rack: rack-2b
```

```bash
./s3storage -config config3.yaml
# On startup the new DC/Rack is written to node_status and broadcast to peers
```

2. Verify the effective topology:

```bash
curl http://localhost:7946/api/topology/status
# node3 now reports dc="dc2" rack="rack-2b"
```

3. If existing data on node3 must align with the new topology, run a rebalance or decommission — the topology change alone does not migrate data.

### Scenario 3: Rebalance Within a Single DC

When only one DC needs rebalancing (e.g., after adding new disks to `dc1`):

```bash
curl -X POST http://localhost:7946/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "type": "rebalance",
    "params": { "dc": "dc1" }
  }'
```

This ensures data migration stays within `dc1` and does not cross DC boundaries.

### Scenario 4: Decommission a Node in a Constrained DC

Attempting to decommission the last node in `dc1` when a policy requires 3 replicas all in `dc1` will fail:

```bash
curl -X POST http://localhost:7946/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "type": "decommission",
    "params": { "nodeName": "node3" }
  }'
# Response: 400 — not enough nodes in dc1 to satisfy policy
```

---

## Database Schema

### `policies` Table

```sql
CREATE TABLE policies (
    ...
    dc            VARCHAR(256) NOT NULL DEFAULT '[]' COMMENT 'JSON array of allowed DCs ([] = unrestricted)',
    ...
);
```

### `node_status` Table

```sql
CREATE TABLE node_status (
    node_name       VARCHAR(128) NOT NULL,
    status          VARCHAR(32)  NOT NULL DEFAULT 'active',
    dc              VARCHAR(32)  NOT NULL DEFAULT 'none',
    rack            VARCHAR(32)  NOT NULL DEFAULT 'none',
    topology_updated_at   DATETIME NULL COMMENT 'last actual DC/Rack change time',
    PRIMARY KEY (node_name)
);
```

---

## Internal Architecture

### Key Components

| Component | File | Responsibility |
|---|---|---|
| **Config** | `internal/config/config.go` | `Node.DC`, `Node.Rack` fields; YAML parsing |
| **DB Layer** | `internal/db/node_status.go` | `normalizeDCName()`, `UpsertNodeTopology()` |
| **Ring & Cache** | `internal/store/ring.go` | `topologyCache`, `RefreshTopologyCache()`, `NodeTopology()`, periodic hash probe |
| **Placement** | Placement engine in placement logic | Three-level deterministic allocation (DC → Rack → Node) |
| **Policy** | `internal/db/policy_crud.go`, `internal/store/policy.go` | `DCSlice()`, `SetDCSlice()`, redundancy validation |
| **Rebalance** | `internal/task/rebalance_executor.go` | `ValidateScopeDC()`, `rebalanceScopeDC()`, DC-filtered disk collection |
| **Decommission** | `internal/task/decommission_plan.go` | `policyDCResolver`, per-DC redundancy check |
| **Admin API** | `internal/admin/api/node.go`, `policy.go` | `/api/topology/*`, `/api/balance?dc=`, policy DC CRUD |
| **Gossip** | `internal/gossip/gossip.go` | `SendTopologyChangeNotification()` |

### Data Flow: Placement

```
Policy.dc → Ring.topologyCache (DC/Rack lookup)
    ↓
DC distribution (even split + remainder hash offset)
    ↓
Rack selection (hash(key+salt) start, cycle N distinct racks)
    ↓
Node selection (hash ring walk within rack)
```

### Data Flow: Topology Change

```
node startup config (dc/rack) → applyTopologyOnStartup()
    ↓
UpsertNodeTopology(DB) → dc/rack = config values
    ↓
SendTopologyChangeNotification() → REST POST to all peers
    ↓
Each peer: RefreshTopologyCache() → re-read DB, update topologyCache
```

---

## Troubleshooting

### Policy DC validation fails

**Symptom**: `400 — not enough nodes: policy needs N nodes but only M configured in dc(s) [...]`

**Cause**: The policy's allowed DCs have fewer configured nodes than the required replicas/shards.

**Fix**:
- Add more nodes to the allowed DCs, or
- Relax the DC constraint (add more DCs to the policy), or
- Reduce the replica/shard count.

### Rebalance reports "no disks collected in dc X"

**Symptom**: `rebalance` with `dc=X` fails immediately.

**Cause**: No reachable nodes have `dc==X`. May happen if:
- All nodes in that DC are offline, or
- The DC name is misspelled (case-sensitive after normalization).

**Fix**: Check `/api/topology/status` to verify node DC assignments.

### Decommission blocked by DC constraint

**Symptom**: Decommission task rejected with DC-related error.

**Cause**: After removing the source node, remaining nodes in one or more policy DCs don't meet redundancy requirements.

**Fix**: Add nodes to affected DCs first. A policy's DC constraint is immutable after creation, so you cannot widen it in place — instead create a new policy allowing more DCs and point the bucket at it.

### Topology change not taking effect

**Symptom**: After editing the config `dc`/`rack`, the effective DC doesn't change.

**Cause**: Topology is applied only on node startup. The config edit alone does nothing.

**Fix**: Restart the node with the updated config. Verify with `GET /api/topology/status`.


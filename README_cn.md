**[English](README.md)**

<p align="center">
  <img src="docs/pics/logo.jpg" height="100" alt="StoreFS Logo">
</p>
# StoreFS - 分布式S3兼容存储系统

## 索引
- [概览](#概览)
- [安装与部署](#安装与部署)
- [管理控制台](#管理控制台)
- [用户角色与用户组](#用户角色与用户组)
- [S3 API](#s3-api)
- [Admin API](#admin-api)
- [s3file CLI](#s3file-cli)
- [Gateway (NFS/SMB)](#gateway-nfssmb-1)
- [监控](#监控)
- [MCP for AI Agent](#mcp-for-ai-agent)
- [目录搜索](#目录搜索)
- [湖仓（Iceberg）](#湖仓iceberg)
- [通知系统](#通知系统)
- [IAM 与 STS](#iam-与-sts)
- [桶日志](#桶日志)
- [审计日志](#审计日志)
- [运行日志](#运行日志)
- [任务系统](#任务系统)
- [数据中心（DC）感知](#数据中心dc感知)
- [快速开始](#快速开始)
- [技术支持](#技术支持)
- [许可证](#许可证)

## 概览

StoreFS是一个基于Go语言实现的分布式S3兼容存储系统，采用gossip协议实现集群成员管理和通信。系统支持动态节点管理、数据分布和容错功能，为用户提供高性能、可扩展的对象存储服务。
本项目使用Claude Code自动化生成全部代码和文档。
<p align="center">
  <img src="docs/pics/storefs.jpg" alt="StoreFS Banner">
</p>

### 核心特点

- **S3兼容API**：兼容AWS S3 API，支持使用AWS CLI和其他S3工具
- **分布式架构**：通过gossip协议实现节点发现和通信
- **动态扩展**：支持自由添加/删除节点，无需停机维护
- **高性能存储**：优化的存储引擎，支持多种存储介质
- **RDMA加速**：get、put和multipart upload均支持RDMA，用于高吞吐对象传输
- **容错机制**：节点故障时，数据会自动恢复
- **负载均衡**：请求会自动分发到可用节点
- **Web管理控制台**：提供直观的Web界面管理用户、策略、桶和对象
- **多语言支持**：管理控制台支持中文和英文
- **安全特性**：支持对象版本控制（保留历史版本，防止意外删除）、对象锁定（WORM模型，提供治理和合规两种模式）、桶级别 AES-256-CTR 加密、SSE-C（客户端提供加密密钥）以及 SSE-KMS（通过 KMS 的外部密钥管理，当前支持 KMIP 1.2+，后续可扩展云服务），全方位保护数据安全。**MFA（TOTP）**：管理控制台双重身份验证，支持个人访问令牌（PAT）用于程序化访问。
- **Gzip压缩传输**：PutObject 和 Multipart Upload 支持通过 Content-Encoding 头传输 gzip 压缩的请求体。
- **s3file CLI**：交互式 S3FS 模式，像操作本地文件系统一样浏览对象，支持 Ctrl+C 取消操作。
- **任务管理**：后台任务系统，用于执行长时间运行的管理操作——修复损坏的文件片段、替换故障磁盘、再平衡集群磁盘占用、节点下线——支持进度追踪和取消操作。
- **节点污点标记**：将节点标记为污点（taint）以阻止新数据写入，或重新激活节点——适用于节点维护、磁盘替换或故障排查场景。
- **事件通知**：基于 Webhook 的桶级别事件通知，当对象创建或删除时自动触发。支持可配置的事件类型、对象键前缀/后缀过滤、HMAC-SHA256 签名验证、指数退避重试，以及原生和 AWS S3 兼容两种负载格式。
- **目录搜索**：基于 OpenSearch 的全文检索和向量（语义）搜索，覆盖所有存储对象。支持混合搜索、SQL 模式查询、常见文档格式的自动内容提取，以及按权限过滤搜索结果。
- **湖仓（Iceberg）**：内置基于 Apache Iceberg 的开放格式分析湖仓，支持 **Apache Iceberg table protocol v1/v2/v3**（v2 支持 position/equality delete 文件行级删除；v3 支持 Row Lineage、Schema 默认值、原生加密元数据与 Puffin Deletion Vector）。提供完整的 Iceberg REST Catalog（命名空间、表、视图、提交、事务）、湖仓维护（快照过期 / 孤儿文件清理 / 元数据压缩）、专属 Web 控制台与 MCP 工具 —— 可直接对接 Apache Spark、Flink、Trino、DuckDB。
- **IAM（身份与访问管理）**：与 AWS IAM 兼容的身份管理 —— 用户、组、策略、角色（含信任策略）、OIDC 身份提供方与账户，支持细粒度 `iam:` action 门控与基于身份策略的 S3 授权。详见 [IAM 文档](docs/iam_cn.md)。
- **STS（安全令牌服务）**：与 AWS STS 兼容的短时临时凭证签发，通过 `AssumeRole`、`GetSessionToken`、`GetCallerIdentity` 与 `AssumeRoleWithWebIdentity`（OIDC Web 身份联邦）实现，支持会话策略。详见 [STS 文档](docs/sts_cn.md)。
- **桶日志（Bucket Logging）**：与 S3 兼容的服务器访问日志，将请求记录攒批并作为对象投递到指定日志桶（单桶 `?logging` 或全局开关），支持 Standard（26 字段）与 Journal 两种日志格式、SimplePrefix/PartitionedPrefix 对象 key 与 best-effort 投递。详见 [桶日志文档](docs/bucketlogging_cn.md)。
- **运行日志**：统一的运行日志系统，支持按模块设置级别、Console 与滚动文件 Appender、可选缓冲批量写入，以及面向 ELK/Filebeat 的 JSON 输出。详见 [运行日志文档](docs/logging_cn.md)。
- **DC（数据中心）感知**：为每个节点分配数据中心（`dc`）和机架标签；存储策略可约束副本/EC 分片跨 DC 放置。支持按 DC 的 rebalance、decommission DC 安全校验、以启动配置为准的拓扑（节点 DC/Rack 来自其启动 config）以及按 DC 查询平衡度。详见 [DC 文档](docs/dc_cn.md)。

### 核心概念

- **User（用户）**：系统的使用者，拥有唯一的身份标识。每个用户都有角色（`user`、`group_admin` 或 `super_admin`），通常归属于一个用户组。用户通过访问密钥（AK）和秘密密钥（SK）进行身份验证。

- **Role（角色）**：决定用户的管理范围和存储访问行为。普通用户管理自己的资源，用户组管理员管理本组内的用户和资源，超级管理员管理全局系统配置但不直接访问 S3 对象数据。

- **Group（用户组）**：用于组织用户、委派管理权限和配置共享的默认策略。用户组可以设置默认策略，在创建桶且未显式选择策略时自动使用。

- **Policy（策略）**：定义了用户对桶（Bucket）和对象（Object）的访问权限。策略可以精确控制用户的操作权限，如读写、列出桶内容、删除对象等。

- **Bucket（桶）**：存储对象的容器。每个桶有唯一的名称，用户可以在桶中创建、删除和管理对象。桶可以配置访问策略，控制哪些用户可以访问。

- **Versioning（版本控制）**：桶级别的配置，启用后会保留对象的历史版本。当对象被覆盖或删除时，会创建新的版本或删除标记，允许恢复到之前的版本。

- **Object Lock（对象锁定）**：桶级别的WORM（Write Once, Read Many）配置，支持两种锁定模式：
  - **Governance Mode（治理模式）**：特定权限用户可以覆盖或删除锁定对象
  - **Compliance Mode（合规模式）**：任何用户都不能覆盖或删除锁定对象，直到保留期结束
  - 支持默认保留策略，自动应用于新上传的对象

- **Encryption（加密）**：桶级别的 AES-256-CTR 加密（默认：开启）。上传到加密桶的每个对象都会自动生成唯一的 AES-256 密钥并加密存储。可以通过管理控制台或管理 API 在创建或编辑桶时开启或关闭加密。
  - **SSE-S3**：使用桶管理密钥的服务端加密（AES-256-CTR）。
  - **SSE-C**：使用客户端提供的密钥进行服务端加密。
  - **SSE-KMS**：通过 KMS（当前支持 KMIP 1.2+，后续可扩展云服务）使用外部密钥管理服务进行加密。支持集中式密钥创建、轮转和管理。每个对象的数据密钥（DEK）由 KMS 主密钥（CMK）加密保护。

- **ACL（访问控制列表）**：S3 兼容的桶级别访问控制，支持五种权限（FULL_CONTROL、WRITE、READ、READ_ACP、WRITE_ACP）和三种授权对象类型（CanonicalUser、AllUsers、AuthenticatedUsers）。可通过 S3 XML API 或 Admin JSON API 管理。详细信息，请参考：[ACL 文档](docs/acl_cn.md)

- **Tagging（标签）**：可附加到桶（最多 50 个）和对象（最多 10 个）上的键值对元数据，用于分类、访问控制和成本跟踪。支持通过 S3 API 进行获取/设置/删除操作，启用版本控制时支持版本感知的标签管理。

- **S3 Select（对象内容选择）**：允许使用 SQL 表达式查询结构化对象内容（CSV 和 JSON），无需下载整个对象。支持 SELECT、WHERE、LIMIT、聚合函数（COUNT、SUM、AVG、MIN、MAX）以及多种 SQL 函数（SUBSTRING、TRIM、UPPER、LOWER 等）。支持 GZIP 解压缩。

- **Taint（节点污点标记）**：节点的一种状态，标记节点为不健康或维护中。被标记为污点的节点会被排除在新数据写入和对象放置之外，但已有数据仍可正常读取。节点可以由管理员手动标记为污点（用于维护或故障排查），也可在磁盘满时自动标记。

- **Task（任务）**：一种后台管理操作，在目标节点上执行长时间运行的后台维护活动。任务的生命周期为 Pending（待执行）→ Running（运行中）→ Completed（已完成）/ Failed（失败）/ Cancelled（已取消）。支持的任务类型包括 `repair`（扫描并修复损坏的文件片段）、`replacedisk`（将旧磁盘数据迁移到新磁盘）、`rebalance`（再平衡集群磁盘占用，在 leader 节点运行）和 `decommission`（将节点上的全部数据迁出）。

- **Notification（桶通知）**：桶级别的 Webhook 配置，当匹配的对象事件发生时自动发送 HTTP POST 请求。支持两种负载格式（native 和 AWS S3 兼容）、事件类型过滤、对象键前缀/后缀过滤，以及带指数退避的自动重试。通知持久化到投递队列，提供至少一次投递保证和 3 天 TTL。

- **IAM**：与 AWS 兼容的身份与访问管理。IAM 用户/组与 legacy StoreFS 用户/组相互区分（按身份类型与组 path 识别）；IAM 主体默认**无隐式 S3 权限** —— 只能通过身份策略、桶策略与 ACL 显式授权。角色携带信任策略供 STS assume，OIDC 身份提供方启用 Web 身份联邦。详见 [IAM 文档](docs/iam_cn.md)。

- **STS**：与 AWS 兼容的临时凭证。`AssumeRole` 将会话限定到角色的权限，`GetSessionToken` 为调用者自身身份签发凭证，会话策略只能收窄交集，`AssumeRoleWithWebIdentity` 用经验证通过的 OIDC ID Token 换取角色凭证。详见 [STS 文档](docs/sts_cn.md)。

- **桶日志（Bucket Logging）**：与 S3 兼容的服务器访问日志。请求记录被攒批并作为日志对象投递到日志桶，投递目标按单桶 `?logging` 或全局集群开关解析。投递为 best-effort，绝不阻塞原始请求。详见 [桶日志文档](docs/bucketlogging_cn.md)。

- **数据中心（DC）**：节点级拓扑标签（`dc` 和 `rack`，默认均为 `none`），用于标识节点所在的物理位置。存储策略可约束数据放置——不限制（`[]`）、单 DC 或多 DC——使副本/EC 分片优先跨 DC、再跨机架、最后跨节点分布。支持按 DC 的 rebalance、decommission 时的 DC 安全校验、以启动配置为准的拓扑变更（编辑启动 config 并重启）以及按 DC 查询平衡度。详见 [DC 文档](docs/dc_cn.md)。

### 集群架构

StoreFS集群由多个节点组成，节点之间通过gossip协议进行通信，同时使用基于 Raft 的 leader 选举层来协调集群级别的单例服务（审计日志分区清理、生命周期扫描器）：

- **Gossip 协议**：节点发现、成员管理及污点状态传播，基于 HashiCorp Memberlist
- **Raft Leader 选举**：基于共识的单一 leader 运行集群级服务；失去 quorum 则无 leader（防止 split-brain）
- **动态节点管理**：支持自由添加/删除节点，无需停机维护
- **数据分布**：对象数据会根据策略分布到多个节点上
- **容错机制**：节点故障时，数据会自动恢复
- **负载均衡**：请求会自动分发到可用节点
- **DC/机架拓扑**：节点带有 `dc` 和 `rack` 标签，策略可约束副本和 EC 分片跨数据中心的放置

![](docs/pics/arch_cn.jpg)

## 安装与部署

### 1. 配置文件详解

StoreFS使用YAML格式的配置文件（config.yaml），以下是配置项的详细说明：

```yaml
cluster:
  name: mycluster              # 集群名称，所有节点必须使用相同的名称
  db:                          # 数据库配置（使用TiDB作为元数据存储）
    host: "127.0.0.1"          # 数据库主机地址
    port: 9030                 # MySQL查询端口
    user: "root"               # 数据库用户名
    password: ""               # 数据库密码
    database: "mydb"           # 数据库名称
    timeout: 10s               # 连接超时时间
  node:                        # 当前节点配置
    name: node1                # 节点名称，必须唯一
    num: 1                     # 节点编号，必须唯一
    ip: 127.0.0.1              # 节点IP地址
    port: 7946                 # 复用端口。admin rest api，admin web console, 以及节点通信端口（gossip协议）都使用这个端口
    raftport: 17946            # raft端口，用于leader选举
    internal_port: 27946       # 节点间文件操作的内部端口
    internal_io_buffer_size: 65536      # 内部传输 I/O 缓冲区大小（字节，4KB..4MB，默认 64KB）
    internal_conn_pool_size: 16         # 每个对端节点保留的最大空闲连接数；-1 禁用连接池（上限 1024）
    internal_conn_idle_timeout: 60s     # 空闲连接最大可复用年龄（惰性过期，须 < 10m）
    disks:                     # 节点的磁盘配置
      - path: /path/to/disk1   # 磁盘路径
        weight: 1              # 磁盘权重，用于数据分布策略
      - path: /path/to/disk2
        weight: 1
    s3:                        # S3 API配置
      host: 127.0.0.1          # S3 API主机地址
      port: 8901               # S3 API端口
  seeds:                       # 集群种子节点列表（用于节点发现）
    - 127.0.0.1:7946
    - 127.0.0.1:7947
    - 127.0.0.1:7948
```

> **内部传输调优参数（均为可选，缺省即用默认值）**：
> - `internal_io_buffer_size` — 内部 FileClient/FileServer 传输缓冲区（4KB–4MB，默认 64KB）。调大可减少 2MB 分片的系统调用次数，但会提高每连接内存。
> - `internal_conn_pool_size` — 每个对端节点保留的**最大空闲**内部连接数（默认 16；`-1` 禁用连接池、每请求拨号/关闭；上限 1024）。它不是并发上限。
> - `internal_conn_idle_timeout` — 空闲连接最大可复用年龄（默认 60s；须 < 10m）。采用**惰性过期**：过期连接只在下次被借出时才关闭，若长时间无请求，连接最长可保留到服务端 10 分钟的单请求截止时间。
> 这三项在 FileClient 创建时读取一次；运行中修改需重建 client（重启 / 节点重新加入）才能生效。

> **重要 — 种子节点启动顺序**：`seeds` 列表中的节点必须**最先**启动，其它不在 `seeds` 中的节点才能加入集群。启动时每个节点会联系 `seeds` 中的地址加入集群；若没有任何种子节点在线，非种子节点加入会失败（静默失败、不重试），无法成为集群成员。请务必先启动种子节点，再启动其余节点。

### 2. 物理机/云虚拟机部署

#### 步骤1：部署数据库

StoreFS使用TiDB作为元数据存储，需要先部署TiDB。TiDB 使用 MySQL 协议，因此可直接用 MySQL 客户端连接。

```bash
# 使用 tiup 启动单节点 TiDB 集群（本地开发 / 单节点部署）
tiup playground

# TiDB 默认监听 MySQL 协议端口 4000；确认其就绪
mysql -h 127.0.0.1 -P 4000 -uroot -e "SELECT 1"

# 初始化元数据。发布包把 SQL 文件放在 configs/ 目录：
#   init.sql    核心表（bucket/对象/分片/IAM 等）+ 创建 mydb + 初始管理员
#               （admin / admin123，AK/SK 为 admin-ak / admin-sk）
#   catalog.sql 目录搜索表（使用搜索/catalog 功能时需要）
#   iceberg.sql Iceberg 湖仓目录表（使用湖仓功能时需要）
# 所有语句幂等（CREATE TABLE IF NOT EXISTS），可重复执行。
mysql -h 127.0.0.1 -P 4000 -uroot < configs/init.sql
mysql -h 127.0.0.1 -P 4000 -uroot < configs/catalog.sql
mysql -h 127.0.0.1 -P 4000 -uroot < configs/iceberg.sql
```

#### 步骤2：准备配置文件

为每个节点创建配置文件（如config1.yaml、config2.yaml等），确保每个节点的`node.name`和`node.num`唯一。

#### 步骤3：启动StoreFS节点

```bash
# 下载对应平台的StoreFS二进制文件
例如 storefs_linux_x86_64

# 启动节点1（必须是 seeds 中的节点——先启动种子节点）
./storefs_linux_x86_64 -config config1.yaml

# 启动节点2（在另一个终端）
./storefs_linux_x86_64 -config config2.yaml

# 启动节点3（在另一个终端）
./storefs_linux_x86_64 -config config3.yaml
```

> **启动顺序要求**：先启动 `seeds` 列表中的至少一个节点（例如 `127.0.0.1:7946` 是种子时先启动 config1.yaml）。不在 `seeds` 中的节点只有在种子节点已在线时才能加入集群。

### 3. Linux二进制版本说明

提供两个Linux二进制版本：

#### `storefs_linux`（标准版）
- **运行要求**：无特殊依赖！可在任何Linux系统上运行
- **功能**：仅普通S3功能
- **适用场景**：不需要RDMA或目标系统缺少libibverbs时

#### `storefs_linux_rdma`（RDMA版）
- **重要警告**：如果目标系统没有安装 `libibverbs`，程序会立即崩溃！
- **运行要求**：目标系统必须安装 `libibverbs`
- **功能**：get、put和multipart upload均支持RDMA + 普通S3功能
- **适用场景**：需要高性能RDMA数据传输时

**检查系统是否有libibverbs**：
```bash
ldconfig -p | grep libibverbs
```
如果有输出，说明系统有libibverbs，可以使用`storefs_linux_rdma`！

### 4. Docker Compose部署

StoreFS提供了Docker Compose部署方式，快速启动一个3节点集群：

```bash
# 为Docker Volumes创建目录
./create_dirs.sh
```

```bash
# 启动Docker Compose
docker-compose up -d
```

Docker Compose会自动启动：
- 1个TiDB数据库容器
- 3个StoreFS节点容器
- 端口映射：节点1(7946/8901)、节点2(7947/8902)、节点3(7948/8903)

> **注意**：Docker Compose 的 `seeds` 列表包含全部三个节点，compose 的依赖顺序会一起启动容器——所有节点相互加入。若你自定义了 `seeds` 列表（例如只把 node1 作为种子），请按上述启动顺序要求先启动种子节点，再启动非种子节点。

```bash
# 停止Docker Compose
docker-compose stop
```

```bash
# 清除Docker Compose容器
docker-compose down
rm -rf configs/db-init/
```

### 4. RDMA支持（仅Linux）

StoreFS支持RDMA（远程直接内存访问）用于高性能数据传输，get、put和multipart upload均支持RDMA。RDMA绕过操作系统内核和TCP/IP协议栈，实现极低延迟和极高吞吐量的数据传输。

RDMA支持的主要特性：
- GetObject、PutObject和multipart UploadPart均支持RDMA
- RDMA READ用于put和multipart upload操作（服务器直接从客户端内存读取）
- RDMA WRITE用于get操作（服务器直接写入客户端内存）
- WebSocket控制通道用于RDMA连接建立
- 零拷贝数据传输
- 支持硬件RDMA和Soft-RoCE（软件仿真）

**注意**：RDMA支持仅适用于Linux。在macOS、Windows或其他操作系统上无法使用。

有关RDMA设置、配置和使用的详细文档，请参考：
- [RDMA 文档](docs/rdma_cn.md) - 详细的中文RDMA文档

## 管理控制台

### 管理控制台介绍

StoreFS提供了一个基于Vue.js的Web管理控制台，位于`web`目录下。控制台提供了直观的用户界面，用于管理用户、策略、桶和对象。

### 访问方式

访问`http://localhost:7946/console`，默认管理员账户为：
- 用户名：admin
- 密码：admin123
- 角色：`super_admin`（超级管理员）

### 功能特性

Web 管理控制台提供 StoreFS 全生命周期的浏览器管理能力：用户、用户组与访问密钥，存储策略与桶管理，对象浏览、上传、版本、对象详情与 Multipart 分块上传，桶 ACL、Bucket Policy、生命周期、日志与事件通知，节点状态、集群均衡与拓扑，维护任务中心，系统配置，IAM/STS、Catalog/Iceberg、审计日志以及中英文界面切换。

### 控制台文档

完整的使用步骤、截图和示例请参阅 Web 控制台文档：

- [控制台总览](docs/console/console-overview_cn.md) — 入口、界面布局、角色权限、导航与文档索引
- [账号与登录](docs/console/console-account_cn.md) — 登录、密码、MFA、AccessKey 与个人访问令牌
- [桶与对象](docs/console/console-buckets-objects_cn.md) — 桶列表、对象浏览、上传、对象详情与 Multipart Parts
- [桶设置](docs/console/console-bucket-settings_cn.md) — 桶 ACL、策略、生命周期、日志与通知
- [用户与存储策略](docs/console/console-access-control_cn.md) — 存储策略、用户组、用户与传统 AccessKey
- [IAM 与 STS](docs/console/console-iam_cn.md) — IAM 用户、组、策略、角色、OIDC Provider 及 STS 使用
- [节点与拓扑](docs/console/console-nodes-topology_cn.md) — 节点列表、DC/Rack 视图、均衡、污点与节点操作
- [任务中心](docs/console/console-tasks_cn.md) — Rebalance、Repair、ReplaceDisk、Decommission 与 Cleanup 任务
- [系统配置](docs/console/console-system-config_cn.md) — 生命周期、清理、Catalog、Iceberg、桶日志与 KMS 配置
- [Catalog 与 Iceberg](docs/console/console-catalog-iceberg_cn.md) — Catalog 搜索、Iceberg Catalog、Namespace、表与维护
- [审计日志](docs/console/console-audit-logs_cn.md) — 审计日志查询、详情与故障排查

## 用户角色与用户组

### 概要介绍

StoreFS 使用基于角色的访问控制（RBAC）并结合用户组进行权限隔离。用户属于某个用户组，并拥有 `user`、`group_admin` 或 `super_admin` 三种角色之一。用户组可用于按团队或租户委派管理权限，并可配置默认策略，供组内用户创建桶且未显式选择策略时使用。

### 角色权限

| 角色 | 管理控制台 / Admin API 权限 | S3 API 与对象数据权限 | 作用范围 |
|------|----------------------------|-----------------------|----------|
| `user` | 管理自己的桶、对象、个人资料和访问密钥 | 可按桶策略访问自己拥有的桶 | 当前用户及其拥有的桶 |
| `group_admin` | 管理同组内的用户、桶、对象和用户组设置；可在组内分配 `user` 和 `group_admin` 角色 | 可按桶策略访问同组用户拥有的桶 | 当前用户组 |
| `super_admin` | 管理所有用户组、用户、策略、桶、节点和全局系统资源；可创建或分配 `super_admin` 用户 | 不能直接访问 S3 API 桶或读写对象数据；数据操作应委派给普通用户或用户组管理员 | 全局系统范围 |

> 注意：桶策略仍然控制具体的 S3 操作，例如读、写、列出和删除。角色用于定义管理边界以及用户可以操作的桶所有权范围。

## ACL（访问控制列表）

StoreFS 支持与 S3 兼容的 ACL 用于桶级别权限管理，为不同用户提供细粒度的访问控制。ACL 定义了五种权限（FULL_CONTROL、WRITE、READ、READ_ACP、WRITE_ACP），支持三种授权对象类型（CanonicalUser、AllUsers、AuthenticatedUsers）。可通过 S3 XML API（GetBucketAcl / PutBucketAcl）或 Admin JSON API 进行管理。

详细信息，请参考：[ACL 文档](docs/acl_cn.md)

## 标签管理（Tagging）

StoreFS 支持与 S3 兼容的桶和对象标签功能。标签是键值对，可用于分类、访问控制和成本跟踪。桶最多支持 50 个标签，对象最多支持 10 个标签。启用版本控制时标签是版本感知的，可通过 S3 XML API（GetBucketTagging / PutBucketTagging / DeleteBucketTagging）进行管理。复制操作可通过 `x-amz-tagging-directive` 请求头控制标签行为，分块上传初始化时也可指定标签。

详细信息，请参考：[标签文档](docs/tagging_cn.md)

## S3 API

### 概要介绍

StoreFS实现了S3 API的核心功能，兼容AWS S3的客户端和工具。您可以使用AWS CLI、S3 SDK或其他支持S3协议的工具与StoreFS进行交互。

### 已实现的API接口

详细的API接口文档请参考：[S3 API 文档](docs/s3_cn.md)

主要实现的API接口包括：

- **桶操作**：创建桶、列出桶、删除桶
- **对象操作**：上传对象、下载对象、删除对象、列出对象
- **分块操作**：创建分块上传、上传分块、完成分块上传、取消分块上传、列出分块、列出分块上传
- **版本控制操作**：获取桶版本控制状态、设置桶版本控制状态
- **对象锁定操作**：获取桶对象锁定配置、获取对象保留配置
- **标签操作**：获取/设置/删除桶标签，获取/设置/删除对象标签（版本感知）
- **S3 Select 操作**：使用 SQL 查询对象内容（CSV/JSON 输入输出，GZIP 解压缩）
- **ACL 操作**：获取/设置桶 ACL（S3 XML API）
- **事件通知**：对象创建和删除操作会自动触发事件并投递到已配置的 Webhook 端点（详见[通知文档](docs/notification_cn.md)）

### 公共URI读取

StoreFS支持对标记为公开的桶中的对象进行公开读取访问。当桶设置为公开时，可以通过HTTP GET请求直接访问对象，无需身份验证。

#### 启用公开访问

可以在创建桶或稍后更新时将桶标记为公开：
- 管理API：在桶创建/更新请求中将`isPublic`字段设置为`true`
- 管理控制台：在桶设置中切换"公开"开关

#### 公共URI格式

可以使用路径样式或虚拟主机样式URI访问公共桶中的对象：

**路径样式**：
```
http://<s3主机>:<s3端口>/<桶名称>/<对象键>
```
示例：`http://127.0.0.1:8901/my-bucket/documents/report.pdf`

**虚拟主机样式**：
```
http://<桶名称>.<s3主机>:<s3端口>/<对象键>
```
示例：`http://my-bucket.127.0.0.1:8901/documents/report.pdf`

#### 工作原理

当StoreFS接收到对象的GET请求时：
1. 如果桶是公开的，则无需身份验证直接提供对象
2. 如果桶不是公开的，则回退到正常的身份验证检查

公开访问仅适用于对象的GET请求。所有其他操作（上传、删除、列出等）仍需要适当的身份验证和授权。

## Admin API

### 概要介绍

StoreFS提供了一套RESTful Admin API，用于管理系统的用户、策略、桶和节点。这些API主要用于Web管理控制台和自动化运维。

### 已实现的API接口

详细的API接口文档请参考：[Admin API 文档](docs/admin-api_cn.md)

主要实现的API接口包括：

- **认证**：登录、登出、修改密码
- **用户管理**：创建/删除用户、修改用户信息、管理访问密钥
- **策略管理**：创建/删除/重命名/改组策略（type、DC、副本数、EC k/m 创建后固定；改组仅 super_admin）
- **用户组管理**：创建/更新/删除用户组，配置默认策略
- **桶管理**：创建/删除桶、修改桶属性、列出桶内容（支持 ACL 感知的权限字段：`userPermission`、`canReadAcl`、`canWrite`）
- **对象管理**：管理桶中的对象、获取对象元数据、列出对象版本
- **分块管理**：列出、获取、完成、取消分块上传；获取分块片段信息
- **桶 ACL 管理**：通过 JSON API 获取/设置桶 ACL
- **桶通知管理**：创建/更新/删除/列出桶 Webhook 通知，测试 Webhook 端点
- **KMS 管理**：管理多个 KMS 服务配置、测试 KMS 连接、检查 KMS 健康状态、创建/列出/更新/删除/轮转 KMS 密钥
- **节点管理**：查看节点状态、获取/更新节点状态（active/taint/decommission/removed）、forget 已 removed 节点、获取集群均衡快照、查询 Raft leader
- **任务管理**：列出任务类型、创建/取消/强制取消/清理后台任务（repair、替换磁盘、再平衡、节点下线）、回填 target_node
- **健康检查**：检查集群健康状态

## s3file CLI

### 概要

s3file 是一个用于与 S3 兼容存储服务交互的命令行工具，支持交互式和静默两种模式。它适用于 StoreFS、MinIO、AWS S3 以及所有 S3 兼容服务。

### 功能特性

- **交互式 Shell 模式**：像操作本地文件系统一样浏览 S3 存储
- **静默模式**：编程方式执行命令
- **多供应商支持**：适用于 StoreFS、MinIO、AWS S3 以及所有 S3 兼容服务
- **分页支持**：轻松浏览大型目录
- **命令历史**：浏览之前执行过的命令
- **自动补全**：命令的 Tab 补全功能
- **通配符支持**：使用 * 和 ? 进行模糊匹配

### 文档

详细文档请参考：[s3file CLI 文档](docs/s3file_cn.md)

## Gateway (NFS/SMB)

### 概要介绍

StoreFS 提供 NFSv3 和 SMB 3.1.1 协议网关，让您可以将 S3 存储桶挂载为标准 POSIX 文件系统进行访问。这使得遗留应用程序、文件服务器和操作系统无需任何 S3 SDK 集成即可与 StoreFS 对象存储进行交互。

### 主要特性

- **NFSv3 网关**：完整的 NFSv3 协议实现，支持 MOUNT 协议，支持 `none`、`sys` 和 `krb5` 认证
- **SMB 3.1.1 网关**：完整的 SMB 3.1.1 协议，兼容 SMB 2.1，支持 NTLMSSP 认证和访客访问
- **统一 VFS 层**：两个网关共享通用的虚拟文件系统，将 POSIX 操作转换为 S3 对象操作
- **S3 ↔ NFS/SMB 互操作**：通过一个协议写入的数据可立即通过其他协议访问
- **用户映射**：NFS/SMB 客户端身份映射到 StoreFS 用户进行认证和授权
- **只读模式**：两个网关均可配置为只读导出
- **目录模拟**：S3 扁平命名空间通过零字节标记对象呈现为层次化文件系统

### 配置示例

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

### 快速挂载

```bash
# NFS 挂载（Linux）
sudo mount -t nfs -o vers=3,port=2049,noresvport <storefs-host>:/ /mnt/storefs

# SMB 挂载（Linux）
sudo mount -t cifs //<storefs-host>:4445/storefs /mnt/storefs \
  -o username=<user>,password=<pass>,vers=3.1.1
```

### 文档

详细的架构、配置、使用和故障排除信息，请参考：[Gateway (NFS/SMB) 文档](docs/gateway_cn.md)

## 监控

StoreFS 提供了基于 Prometheus + Grafana + Alertmanager 的完整监控与告警系统。

### 主要功能

- **指标采集**：每个 StoreFS 节点暴露 `/metrics` 端点，包含系统级指标（CPU、内存、磁盘、网络）、操作计数器（对象上传/下载、分块上传、碎片操作）和 Go 运行时指标。
- **热点桶检测**：基于滑动窗口算法（2 分钟窗口）实时跟踪热点桶 Top-K，覆盖上传、下载、UploadPart 和 CompleteMultipart 操作。
- **预置 Grafana 仪表盘**：包含两个预配置仪表盘——单节点详细视图和集群汇总视图。
- **告警规则**：预定义的 Prometheus 告警规则，涵盖节点宕机、磁盘使用率、CPU/内存阈值和 goroutine 数量。
- **通知渠道**：Alertmanager 配置包含 Slack、Email 和 Webhook 通知模板（默认全部关闭，按需启用）。

### 文档

详细信息请参考：[监控指南](docs/metrics_cn.md)

## TiDB 元数据部署

StoreFS 的元数据（桶、对象、分片、IAM、任务、审计日志）全部存放在 TiDB 中，因此 TiDB 位于每个 S3 请求的关键路径上。生产环境建议至少部署 3 个 PD 与 3 个 TiKV 成员，并让每个 StoreFS 节点连接自己所属 DC 的 TiDB server；多 DC 的 DDL 改造（放置策略、热点表 HASH 分区、预建审计分区）必须在**首次启动之前**完成。

生产架构、分步部署与多 DC DDL 指南详见 [TiDB 生产部署](docs/tidb_cn.md)。

## MCP for AI Agent

StoreFS 提供了 [MCP（模型上下文协议）](https://modelcontextprotocol.io) 服务器，让 AI 助手（特别是 **Claude Code**）能够通过自然语言管理集群。您无需记忆 API 端点和请求格式，只需描述您的需求即可。

### 主要功能

- **自然语言管理**：通过对话管理用户、分组、桶、策略和对象
- **40+ 工具**：六大类工具覆盖集群管理、用户管理、存储策略、桶操作、对象管理和 S3 数据操作
- **自动语言检测**：根据输入自动在英文和中文间切换响应语言
- **安全认证**：管理员操作使用 Bearer token，S3 数据操作使用 AWS Signature V4
- **文件操作**：通过自然语言指令直接上传、下载和复制文件

### 前提条件

- **Node.js >= 18**
- **StoreFS v0.3.7 及以上版本**

### 文档

详细信息请参考：[MCP 服务器指南](docs/mcp_cn.md)

## 目录搜索

StoreFS 提供 **目录搜索（Catalog）** 功能，支持对集群中所有存储对象进行全文检索和向量（语义）搜索，基于 OpenSearch 构建。

### 主要特性

- **全文检索**：对对象名（3×）、内容文本、标签、元数据和内容类型进行加权搜索
- **向量搜索（k-NN）**：使用 OpenSearch 的 k-NN 插件（HNSW，余弦相似度）进行语义相似度搜索
- **混合搜索**：通过 RRF（倒数排序融合）结合全文检索和向量搜索，获得最佳结果
- **SQL 模式搜索**：使用简单 SQL 语法查询，如 `SELECT * WHERE tag='key:value' AND size>=1000`
- **内容提取**：自动从 PDF、DOCX、XLSX、HTML、EPUB、MOBI、纯文本、音频（Whisper）和视频/图像（视觉 LLM）中提取文本
- **权限感知**：搜索结果自动按用户的桶权限过滤
- **MCP 集成**：通过自然语言搜索目录

### 架构

目录搜索由三个组件组成：
- **目录搜索引擎**：内置在 StoreFS 服务器中 — 查询 OpenSearch 并验证结果时效性
- **CatalogBuilder**：独立程序，扫描元数据数据库、提取内容、生成向量嵌入并将文档写入 OpenSearch 索引。支持水平扩展。
- **OpenSearch**：多节点搜索后端，带 k-NN 插件

### 文档

详细信息请参考：[目录搜索文档](docs/catalog_cn.md)

## 湖仓（Iceberg）

StoreFS 内置**湖仓（Lakehouse）**：基于 **Apache Iceberg** 构建的开放格式分析数据湖，通过符合规范的 **Iceberg REST Catalog** 对外提供服务。任何 Iceberg 原生引擎 —— Apache Spark、Flink、Trino、DuckDB —— 都可以通过 HTTP 接入，创建命名空间与表、提交事务，并直接通过 StoreFS 的 S3 兼容对象存储读写数据文件。

### 主要特性

- **Iceberg REST Catalog**：完整实现 Apache Iceberg REST 协议 v1，支持 **Apache Iceberg table protocol v1/v2/v3**（表格式版本 1/2/3）—— 命名空间、表、视图、配置、建表、提交、事务、扫描规划（含 v2 position/equality delete 文件与 v3 Puffin Deletion Vector）；支持多 Catalog 隔离与动态 warehouse 桶解析
- **湖仓维护**：快照过期、孤儿文件清理、表（元数据）压缩 —— 全部安全设计并支持 `dry_run`
- **Web 控制台**：专属 Iceberg 配置、表列表与表详情页面
- **MCP 工具**：通过自然语言管理 catalog、命名空间与表

### 架构

湖仓完全由 StoreFS 自身提供：

- **REST Catalog（控制面）**：位于管理端口（`:7946`）的 `/api/iceberg/{catalog}/v1/...`；所有路由都需要 Bearer token（读要求 warehouse 桶 READ，写要求 WRITE），仅 `GET /api/iceberg/health` 公开
- **对象存储（数据面）**：标准 StoreFS S3 API（`:8901`）存放 Iceberg 元数据（`*.metadata.json`、manifest-list、manifest）与数据（Parquet）文件，位于 warehouse 桶（默认 `lakehouse`）
- **原生写入路径**：`LazyDispatcherStore` 通过进程内对象层写入 Iceberg 对象，支持动态 warehouse 桶解析
- **提交引擎**：幂等、恰好一次的提交，原子 CAS 表头切换

### 文档

详细信息请参考：[湖仓文档](docs/lakehouse_cn.md)

## 通知系统

StoreFS 提供基于 Webhook 的事件通知系统，当桶中的对象被创建或删除时，自动向已配置的端点发送 HTTP POST 请求。该系统与 AWS S3 事件通知兼容。

### 主要特性

- **实时事件**：自动检测并分发对象创建（PutObject、CopyObject、CompleteMultipartUpload）和删除事件
- **可配置事件类型**：按特定事件类型过滤（如 `s3:ObjectCreated:Put`、`s3:ObjectRemoved:Delete`）或使用通配符（`s3:ObjectCreated:*`、`*`）
- **对象键过滤**：使用前缀和后缀过滤，限制哪些对象触发通知
- **两种负载格式**：原生格式（简化的 StoreFS 格式）和 AWS S3 兼容格式
- **HMAC-SHA256 签名**：可选的密钥签名，用于 Webhook 端点验证
- **自动重试**：失败投递使用指数退避重试（1秒 → 5秒 → 30秒 → 5分钟 → 30分钟）
- **持久化队列**：事件持久化到数据库表，提供至少一次投递保证
- **MCP 集成**：通过自然语言创建和管理通知

### 文档

详细信息请参考：[通知系统文档](docs/notification_cn.md)

## IAM 与 STS

StoreFS 提供与 AWS IAM 兼容的身份与访问管理服务，以及与 AWS STS 兼容的安全令牌服务。您可以管理用户、组、策略、角色、OIDC 身份提供方与账户，并为委托或联邦访问签发短时临时凭证。

### 主要特性（IAM）

- **用户与组**：大小写不敏感的 IAM 用户（身份类型 `iam`）与组（path 非 `/`），每用户最多 2 个访问密钥，支持内联策略与附加 AWS 托管策略（`AmazonS3FullAccess`、`AmazonS3ReadOnlyAccess`、`IAMReadOnlyAccess` 等）
- **角色与信任策略**：角色携带 `AssumeRolePolicyDocument`（声明谁可以 assume）、`MaxSessionDuration` 与标签；通过 STS assume
- **OIDC 身份提供方**：注册受信任的 OpenID Connect 签发方（URL + 客户端 ID + 指纹），用于 Web 身份联邦
- **策略引擎**：三值评估（`Deny > Allow > NoMatch`），支持 ABAC（`aws:PrincipalTag`、`s3:ResourceTag`、OIDC 派生 claims）与 IAM 管理自身的 `iam:<Action>` 门控
- **账户**：默认账户作用域，支持 `GetAccountSummary` 配额统计
- **无隐式权限**：IAM 主体仅能通过显式身份策略 `Allow`、同账户桶策略 `Allow` 或显式 ACL grant 获得授权

### 主要特性（STS）

- **AssumeRole**：限定为角色权限的临时凭证
- **GetSessionToken**：代表调用者自身身份的临时凭证
- **GetCallerIdentity**：返回当前凭证所属的账户/ARN/用户 ID
- **AssumeRoleWithWebIdentity**：在密码学验证（OIDC discovery、JWKS、RS256/384/512 或 ES256/384/512 签名、`exp`/`nbf`/`iat`/`sub`/`aud` 校验）通过后，用 OIDC ID Token 换取角色凭证
- **会话策略**：交集语义，只能收窄角色的权限
- **过期机制**：默认 3600 秒会话时长，受角色 `MaxSessionDuration` 封顶；过期会话返回 `ExpiredToken`

### 文档

详细信息请参考：[IAM 文档](docs/iam_cn.md) 与 [STS 文档](docs/sts_cn.md)

## 桶日志

StoreFS 提供与 S3 兼容的**服务器访问日志（Bucket Logging）**。启用后，针对桶的请求记录会被攒批并作为日志对象投递到指定日志桶。

### 主要特性

- **Standard 与 Journal 格式**：AWS 26 字段 Standard 记录，或精简的 8 字段 Journal 格式（仅写操作，支持可选的前缀/后缀 key 过滤）
- **SimplePrefix / PartitionedPrefix key**：`[前缀]YYYY-MM-DD-hh-mm-ss-<唯一串>` 或分区的 `账户/区域/桶/日期` 布局
- **投递目标解析**：单桶 `?logging` 配置优先；全局集群开关（默认关闭）兜底其余桶
- **Best-effort 投递**：日志记录与投递绝不阻塞或影响原始请求；投递失败仅告警并丢弃
- **递归保护**：对某桶自身日志目标桶的写入请求永不记录
- **日志桶策略**：投递要求日志桶策略授权日志服务主体（`logging.s3.amazonaws.com`），并带 `aws:SourceArn`/`aws:SourceAccount` 条件

### 文档

详细信息请参考：[桶日志文档](docs/bucketlogging_cn.md)

## 审计日志

StoreFS 提供完整的审计日志系统，记录集群上所有管理操作和 S3 数据操作。每个 API 请求都会被捕获，包含详细的元数据，包括操作者、操作的资源、时间、客户端 IP、HTTP 状态码和处理耗时。

### 主要特性

- **自动捕获**：每个 Admin API 和 S3 API 请求都会自动记录，无需修改应用程序
- **丰富的元数据**：记录用户身份、操作类型、资源、客户端 IP、状态码、耗时、请求 ID 等
- **多输出目标**：支持数据库（TiDB）、syslog（本地/远程）和文件输出
- **异步处理**：审计条目通过缓冲通道在后台处理，从不阻塞请求处理
- **批量插入**：数据库输出使用批量插入（100 条或 1 秒窗口），高效存储
- **请求追踪**：每个请求携带唯一的 `X-Request-ID` 头部，用于跨集群的分布式追踪
- **可配置过滤**：排除健康检查或设置最小耗时阈值，减少噪音
- **自动清理**：基于日期的分区存储，可配置保留期和自动清理
- **操作检测**：自动从 HTTP 方法和路径检测 50+ 种 Admin API 操作和 30+ 种 S3 操作
- **Snowflake ID**：每个审计条目使用全局唯一、可按时间排序的 ID

### 文档

详细信息请参考：[审计日志文档](docs/auditlog_cn.md)

## 运行日志

StoreFS 提供统一的运行日志系统，支持 Console 与滚动文件 Appender、按模块设置日志级别、可选缓冲批量写入，以及面向 ELK/Filebeat 的可选 JSON 输出。运行日志用于记录进程、存储和后台任务行为，与用于合规审计 API 操作的审计日志相互独立。

### 主要特性

- **日志级别**：`trace`、`debug`、`info`、`warn`、`error`、`fatal`，全局默认 `info`。
- **按模块级别**：支持点分模块名，例如 `store.fallback: debug`，并按最长前缀继承父级级别。
- **Appender**：Console（`stdout`/`stderr`，text 或 JSON）和滚动文件 Appender。
- **滚动文件**：本地时间每天 0 点滚动、大小阈值滚动、备份保留、gzip 压缩以及崩溃安全保护恢复。
- **路由**：通过 `loggers_config` 为 root 或特定 logger 指定 Appender。
- **缓冲写入**：可选全局 `logging.buffer` 合并批量写入，减少 syscall 开销。
- **默认安全行为**：`cluster.node` 下完全不配置 `logging:` 时，日志以 `info` 级别输出到 stderr，不创建任何文件或目录。

### 文档

详细配置示例、模块列表与 ELK 接入方式请参考：[运行日志文档](docs/logging_cn.md)。

## 任务系统

StoreFS 提供了任务系统用于在集群上执行后台管理操作，例如修复损坏的文件片段和替换故障磁盘。

### 任务类型

- **修复任务**（`repair`）：扫描并修复指定节点上损坏或丢失的文件片段。支持副本和纠删码（EC）两种策略——自动从健康节点重建数据。
- **替换磁盘任务**（`replacedisk`）：将旧磁盘上的所有数据迁移到同一节点的新磁盘上。用于物理磁盘故障或需要升级时。
- **再平衡任务**（`rebalance`）：在集群范围内重新平衡存储占用，使各磁盘不会显著过载或空置。仅在 raft leader 节点运行。
- **节点下线任务**（`decommission`）：将节点上的全部数据迁出，使其可从集群移除。源节点离线时需设 `forceRestore=true` 从兄弟 shard/replica 重建其片段。

### 主要特性

- **后台执行**：任务在后台异步执行，支持进度追踪
- **按节点并发**：不同节点上的同类型任务可以同时运行
- **支持取消**：运行中的任务可以安全取消；super_admin 可强制取消（绕过执行节点 liveness 检查）
- **仅超级管理员**：修复、替换磁盘、再平衡和节点下线操作需要 `super_admin` 角色
- **MCP 集成**：通过自然语言创建和管理任务

### 文档

详细信息请参考：[任务系统文档](docs/task_cn.md)

## 数据中心（DC）感知

StoreFS 支持 **数据中心（DC）感知**能力，可以将数据副本和纠删码分片放置在不同的物理位置，提高对机房级或机架级故障的容错能力。每个节点可以分配 `dc` 和 `rack` 标签；存储策略可以约束数据的放置范围。

### 主要特性

- **策略 DC 约束**：策略可以指定数据允许存放的 DC 列表（`[]`=不限，`["dc1"]`=单 DC，`["dc1","dc2"]`=多 DC）。冗余校验确保允许的 DC 内有足够的节点数。
- **三级放置算法**：确定性分配 —— DC 均分（均匀分配 + 余数偏移）→ Rack 选择（基于哈希）→ 节点选择（哈希环遍历）。
- **Rebalance DC 作用域**：rebalance 任务接受可选的 `dc` 参数，将执行范围限定在单个 DC 内（源和目标都在该 DC 内）。
- **Decommission DC 安全校验**：decommission 前校验每个策略允许 DC 内的剩余节点数是否仍满足冗余要求。
- **以启动配置为准的拓扑**：节点 DC/Rack 来自其启动 config；编辑并重启节点即可变更。
- **按 DC 查询平衡度**：`/api/balance?dc=X` 可按 DC 查看集群平衡度。

### 文档

详细信息请参考：[DC 文档](docs/dc_cn.md)

## 快速开始

### 1. 使用 s3file CLI 连接

```bash
# 启动交互式模式（默认连接到 localhost:8901）
s3file

# 列出所有存储桶
s3file --silent --command 'buckets'

# 使用静默模式创建存储桶并上传文件
s3file --silent --command 'mb mybucket' --command 'cd s3://mybucket' --command 'upload localfile.txt remote.txt'

# 使用静默模式下载文件
s3file --silent --command 'cd s3://mybucket' --command 'download remote.txt localfile.txt'
```

更详细的使用方法请参考：[s3file CLI 文档](docs/s3file_cn.md)

### 2. 使用AWS CLI连接

```bash
# 配置AWS CLI
aws configure --profile storefs
AWS Access Key ID [None]: <your-ak>
AWS Secret Access Key [None]: <your-sk>
Default region name [None]: us-east-1
Default output format [None]: json

# 列出所有桶
aws s3 ls --endpoint-url http://127.0.0.1:8901 --profile storefs

# 创建桶
aws s3 mb s3://mybucket --endpoint-url http://127.0.0.1:8901 --profile storefs

# 上传文件
aws s3 cp localfile.txt s3://mybucket/ --endpoint-url http://127.0.0.1:8901 --profile storefs

# 下载文件
aws s3 cp s3://mybucket/localfile.txt . --endpoint-url http://127.0.0.1:8901 --profile storefs
```

### 3. 使用管理控制台

1. 访问`http://localhost:7946/console`
2. 使用默认管理员账户登录（用户名：admin，密码：admin123，角色：`super_admin`）
3. 创建用户、策略和桶
4. 管理您的存储资源

## 技术支持

如果您在使用StoreFS过程中遇到问题，请参考：

1. [FAQ文档](docs/faq_cn.md) - 常见问题解答
2. [故障排除](docs/troubleshooting_cn.md) - 常见问题排查
3. [GitHub Issues](https://github.com/bidzhao/storefs/issues) - 提交问题报告

## 许可证

您可以自由使用和分发本软件，但需要保留原作者的版权声明和许可信息。

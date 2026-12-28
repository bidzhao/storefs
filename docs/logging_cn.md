**[English](logging.md)**

# 运行日志文档

## 概览

StoreFS 使用基于 Zap 的统一分级运行日志系统。运行日志用于帮助运维人员了解进程启动、请求处理、存储操作、后台任务、清理、运维任务和错误。

运行日志与[审计日志](auditlog_cn.md)是两套不同系统：审计日志记录 S3/Admin API 操作事件用于合规和审计；运行日志用于进程诊断。

主要特性：

- 日志级别：`trace`、`debug`、`info`、`warn`、`error`、`fatal`。
- 支持按模块设置级别，模块名称支持点分层级继承（例如 `store.fallback: debug`）。
- 支持 Console 和滚动 File Appender。
- 默认输出纯文本；可选 JSON 输出用于 ELK/Filebeat。
- 文件支持每天 0 点滚动、大小阈值滚动、备份清理和 gzip 压缩。
- 支持可选的全局缓冲批量写入，降低高频日志的 syscall 开销。
- 不再每条日志附加 `version`、`service`、节点名、caller 或源码位置。

## 默认行为

如果 `config.yaml` 的 `cluster.node` 下完全没有 `logging:` 配置，StoreFS 会使用安全的默认值：

- 全局级别：`info`
- 一个 Console Appender，向 `stderr` 输出纯文本
- 不创建任何日志文件或日志目录
- 不启动滚动定时器、压缩或文件清理任务

默认只输出 `info`、`warn`、`error`、`fatal`，`debug` 和 `trace` 默认隐藏。修改配置后需要重启进程生效。

只有显式配置 `file` Appender 时才会写入日志文件。

## 配置说明

运行日志在 `config.yaml` 中按节点配置，位于 `cluster.node.logging` 下。

```yaml
cluster:
  node:
    logging:
      level: info

      buffer:
        enabled: false
        size: 64KB
        flush_interval: 200ms
        flush_on_error: true

      modules:
        store: info
        store.fallback: debug
        store.read: debug
        db: warn

      appenders:
        console:
          type: console
          stream: stderr
          format: text

        file:
          type: file
          path: logs/storefs.log
          format: text
          daily: true
          max_size: 100MB
          max_backups: 10
          max_age: 30d
          compress: true

      loggers_config:
        root:
          appenders: [console, file]
        store.cleanup:
          appenders: [file]
```

### `cluster.node.logging.level`

全局最低输出级别。支持（大小写不敏感）：`trace`、`debug`、`info`、`warn`、`warning`、`error`、`fatal`。

默认：`info`。

### `cluster.node.logging.modules`

可选的模块级别覆盖。模块名使用点分层级名称，按最长前缀匹配。

示例：

```yaml
cluster:
  node:
    logging:
      level: info
      modules:
        store: info
        store.fallback: debug   # 只覆盖 store.fallback 及其子模块
        store.read: debug
        gossip.memberlist: debug
```

父级设置会自动作用于子模块，例如 `store: info` 作用于 `store.read`、`store.write`、`store.cleanup` 等；更具体的 `store.fallback: debug` 会覆盖父级。前缀匹配按点号边界生效：`store` 匹配 `store.read`，但不会错误匹配 `storehouse`。

### `cluster.node.logging.buffer`

可选全局 Appender 缓冲配置，对所有已配置 Appender 统一生效；每个 Appender 在运行时拥有独立的 buffer、锁和 flush 定时器，互不共享状态。

```yaml
cluster:
  node:
    logging:
      buffer:
        enabled: true       # 默认 false
        size: 64KB          # 达到该大小后批量 flush
        flush_interval: 200ms
        flush_on_error: true # ERROR/FATAL 立即 flush
```

- `enabled: false`（默认）：每条日志立即写入。
- `enabled: true`：合并批量写入以减少 syscall；在缓冲区满、定时器到期、`ERROR/FATAL`（开启 `flush_on_error` 时）、滚动前以及 `Sync`/`Close`/`Fatalf` 时 flush。
- 开启缓冲后，进程异常崩溃可能丢失尚未 flush 的缓冲区尾部日志；如需每条日志立即落盘，请保持关闭。
- `size` 支持整数 MiB 或 `KB`、`MB`、`GB` 等单位。

### `cluster.node.logging.appenders`

命名的输出目标。省略该配置时，默认使用 Console Appender（`stderr`、`text`）。

#### Console Appender

```yaml
appenders:
  console:
    type: console
    stream: stderr   # stderr（默认）| stdout
    format: text     # text（默认）| json
```

#### File Appender

```yaml
appenders:
  file:
    type: file
    path: logs/storefs.log
    format: text       # text（默认）| json
    daily: true        # 默认 true：本地时间每天 00:00 滚动
    max_size: 100MB    # 0 表示不按大小滚动；整数单位为 MiB
    max_backups: 10    # 0 表示不按数量清理
    max_age: 30d       # 0 表示不按时间清理；整数单位为天
    compress: true     # 备份 gzip 压缩
```

文件滚动行为：

- **每日滚动**：本地时间 00:00 滚动，并在每次写入前检查日期作为保护。空的 active 文件不会生成备份，只更新日期状态。
- **大小滚动**：写入前若当前文件非空且写入后会超过 `max_size`，则先滚动再写入。大小阈值为软阈值，文件最多可因一个缓冲批次或单条超大日志略微超过 `max_size`。
- **备份命名**：`<path>.<YYYY-MM-DD>.<seq>`，例如 `storefs.log.2026-12-27.1`；压缩后带 `.gz` 后缀。进程重启后序号会继续递增，避免覆盖已有备份。
- **保留策略**：`max_backups` 保留最新 N 个正式备份；`max_age` 清理超过保留时长的备份。两者同时配置时，满足任一超限条件即删除；受保护备份不参与计数和删除。
- **压缩**：gzip 先写临时文件，完成后原子替换为 `.gz`；只有验证压缩文件完整一致后才删除原备份。
- **相对路径**：相对 `path` 相对于 StoreFS 二进制文件所在目录解析，不是进程当前工作目录。容器或 systemd 部署建议使用绝对路径，或确保二进制目录可写。
- **文件独占**：同一路径只能由一个 StoreFS 进程使用；不支持外部 logrotate 或手动 rename/替换 active 文件。
- **故障保护**：滚动或创建新 active 失败时，File Appender 会保留原数据进入受保护/降级状态，并持久化 `.protected` 标记。重启时会对受保护备份进行保守核验/恢复；无法确认安全时会启动失败，而不是删除或覆盖日志。不要手动删除 `.protected` 标记或受保护备份。

### `cluster.node.logging.loggers_config`

配置 logger 名称到 Appender 名称的路由。级别和路由是两套独立机制：级别决定是否产生日志事件，路由决定发送给哪些 Appender。

```yaml
cluster:
  node:
    logging:
      loggers_config:
        root:
          appenders: [console, file]
        store.cleanup:
          appenders: [file]
```

- `root` 是默认路由。
- 特定 logger 的配置是**替换** `root` 路由，而不是合并。
- 路由使用与模块级别相同的点分边界最长前缀匹配。
- 路由引用的 Appender 必须存在于 `cluster.node.logging.appenders`，否则启动校验失败。
- 未配置 `loggers_config`（或未配置 `root`）时，默认将全部 Appender 绑定到 `root`。

## 输出格式

### Text（默认）

默认文本包含带数字时区偏移的本地时间、级别、`[module]` 和消息：

```text
2026-12-27 21:20:41.024 +08:00 info [main] Node stops gracefully
2026-12-27 21:47:28.361 +08:00 warn [store.cleanup] node node2 not found for fragment 0; keeping metadata
```

不会在每条日志中附加 `main.go:580` 这类源码位置，也不再附加公共的 `version`、`service` 和输出节点字段。集中采集多节点日志时，可在 Filebeat/Logstash 侧通过 host 信息补充节点标识。

### JSON（用于 ELK/Filebeat）

将 Appender 的 `format` 设置为 `json` 后，每行输出一个 JSON 对象：

```json
{"level":"info","@timestamp":"2026-12-27T21:20:41.024+08:00","msg":"Node stops gracefully","module":"main"}
```

`@timestamp` 为带时区偏移的 RFC3339 时间。JSON 格式面向 ELK 结构化采集，默认仍为纯文本。

Filebeat 示例：

```yaml
filebeat.inputs:
  - type: filestream
    paths:
      - /var/log/storefs/storefs.log
    parsers:
      - ndjson:
          target: ""
          add_error_key: true
```

## 配置示例

### 1. 仅使用默认控制台输出

无需配置 `logging:`，默认以 `info` 级别输出到 `stderr`。

### 2. 控制台 + 本地滚动文件

```yaml
cluster:
  node:
    logging:
      level: info
      modules:
        store: info
        store.fallback: debug
      appenders:
        console:
          type: console
          stream: stderr
          format: text
        file:
          type: file
          path: /var/log/storefs/node1.log
          format: text
          daily: true
          max_size: 100MB
          max_backups: 14
          max_age: 30d
          compress: true
      loggers_config:
        root:
          appenders: [console, file]
```

### 3. ELK JSON 输出

```yaml
cluster:
  node:
    logging:
      level: info
      appenders:
        file:
          type: file
          path: /var/log/storefs/node1.log
          format: json
          daily: true
          max_size: 200MB
          max_backups: 14
          compress: true
      loggers_config:
        root:
          appenders: [file]
```

### 4. 清理日志只写文件

```yaml
cluster:
  node:
    logging:
      level: info
      modules:
        store: info
      appenders:
        console:
          type: console
          stream: stderr
          format: text
        file:
          type: file
          path: logs/storefs.log
          format: text
          daily: true
          max_size: 100MB
      loggers_config:
        root:
          appenders: [console, file]
        store.cleanup:
          appenders: [file]
```

### 5. 开启缓冲批量写入

```yaml
cluster:
  node:
    logging:
      level: info
      buffer:
        enabled: true
        size: 64KB
        flush_interval: 200ms
        flush_on_error: true
      appenders:
        file:
          type: file
          path: logs/storefs.log
          format: text
```

## 常用模块

模块名称对应代码结构，也支持任意合法的点分名称：

| 模块 | 典型用途 |
|---|---|
| `main` | 进程启动/停止 |
| `store`、`store.read`、`store.write`、`store.fallback`、`store.cleanup`、`store.file`、`store.multipart`、`store.bucket`、`store.iam` | 对象存储数据路径、fallback、清理、文件服务、IAM 元数据 |
| `s3`、`s3.object`、`s3.bucket`、`s3.multipart`、`s3.engine`、`s3.select` | S3 API 处理 |
| `db` | 数据库操作 |
| `admin`、`admin.api`、`admin.api.icebergadmin` | Admin API |
| `task`、`task.manager`、`task.rebalance`、`task.decommission`、`task.repair`、`task.cleanup` | 运维任务执行 |
| `lifecycle`、`audit`、`notify` | 后台服务 |
| `gossip`、`gossip.memberlist`、`leaderelection`、`leaderelection.raft` | 集群成员和 Raft |
| `catalog`、`catalogbuilder`、`iceberg`、`iceberg.objects` | 目录搜索和湖仓 |
| `nfs`、`smb`、`rdma`、`nvrdma`、`sts`、`client` | 网关和集成客户端 |

可直接配置父模块控制整体级别（如 `store: warn`），再配置子模块开启局部调试（如 `store.fallback: debug`）。

## 第三方组件

- memberlist 日志归入 `gossip.memberlist` 模块，并按 memberlist 的级别标签映射；默认 `info` 级别下隐藏 `[DEBUG]`，需要时可配置 `gossip.memberlist: debug` 查看。
- Raft 日志归入 `leaderelection.raft` 模块，按 hclog 级别直接映射。

## 常见问题

- **没有生成文件**：确认 `cluster.node.logging.appenders` 中显式配置了 `type: file` 和 `path`。完全不配置 `logging` 时只输出控制台。
- **看不到 DEBUG 日志**：默认全局级别为 `info`；请将对应模块或全局级别设为 `debug`（`trace` 级别用于 trace 日志）。
- **某个模块日志缺失**：同时检查级别（`cluster.node.logging.level`/`cluster.node.logging.modules`）和路由（`cluster.node.logging.loggers_config`）；模块单独路由会替换 `root`。
- **输出是 JSON**：该 Appender 配置了 `format: json`；改为 `text` 可输出人类可读文本。
- **时间带本地时区**：时间戳包含当前进程本地时区偏移，可直接按 `+HH:MM`/`Z` 解析。
- **启动时文件错误**：无效路径、不可写目录、重复文件路径或受保护备份状态无法确认时会主动启动失败，避免静默丢失日志。
- **某个 Appender 失败**：Console 和 File Appender 互相隔离；一个失败会向原始 stderr 报错，不影响另一个继续输出。

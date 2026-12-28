**[查看中文版](logging_cn.md)**

# Runtime Logging Documentation

## Overview

StoreFS uses a unified, leveled runtime logging system built on Zap. Runtime logs help operators understand startup, request processing, storage operations, background tasks, cleanup, maintenance, and errors.

Runtime logging is separate from the [Audit Log](auditlog.md): audit logs record S3/Admin API events for compliance and auditing, while runtime logs are process diagnostics.

Key features:

- Log levels: `trace`, `debug`, `info`, `warn`, `error`, `fatal`.
- Per-module level configuration with dotted-name inheritance (for example `store.fallback: debug`).
- Console and rolling file appenders.
- Plain-text output by default; optional JSON output for ELK/Filebeat.
- Daily and size-based file rotation with backup retention and gzip compression.
- Optional buffered batch writes for high-volume logging.
- No per-line `version`, `service`, `node`, caller, or source-code location fields.

## Default Behavior

If the `config.yaml` file contains no `cluster.node.logging` section, StoreFS uses safe defaults:

- Global level: `info`
- One console appender writing plain text to `stderr`
- No log files or directories are created
- No rotation timer, compression, or file cleanup runs

Only `info`, `warn`, `error`, and `fatal` messages are emitted by default; `debug` and `trace` messages are hidden until enabled. Configuration changes take effect after restarting the process.

You must explicitly configure a `file` appender to write logs to disk.

## Configuration Reference

Runtime logging is configured per node under `cluster.node.logging` in `config.yaml`.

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

Global minimum level. Accepted values (case-insensitive): `trace`, `debug`, `info`, `warn`, `warning`, `error`, `fatal`.

Default: `info`.

### `cluster.node.logging.modules`

Optional per-module level overrides. Module names are dotted hierarchical names; the longest matching prefix wins.

Examples:

```yaml
cluster:
  node:
    logging:
      level: info
      modules:
        store: info
        store.fallback: debug   # overrides only store.fallback and its children
        store.read: debug
        gossip.memberlist: debug
```

Parent levels apply to child modules automatically: `store: info` applies to `store.read`, `store.write`, `store.cleanup`, and so on. A more specific entry such as `store.fallback: debug` overrides the parent. Prefix matching is dot-boundary aware: `store` matches `store.read`, but not `storehouse`.

### `cluster.node.logging.buffer`

Optional global buffering applied to every configured appender. Each appender creates its own independent buffer, lock, and flush timer.

```yaml
cluster:
  node:
    logging:
      buffer:
        enabled: true       # default false
        size: 64KB          # flush when buffer reaches this size
        flush_interval: 200ms
        flush_on_error: true # flush immediately on ERROR/FATAL
```

- `enabled: false` (default): every record is written immediately.
- `enabled: true`: writes are batched to reduce syscall overhead; buffers are flushed when full, on the interval, on `ERROR/FATAL` (when `flush_on_error` is true), on rotation, and on `Sync`/`Close`/`Fatalf`.
- Buffered logs can be lost if the process crashes before the buffer is flushed. Use disabled buffering when immediate durability of every log line is required.
- Buffer size accepts integer MiB or units such as `KB`, `MB`, `GB`.

### `cluster.node.logging.appenders`

Named output targets. If this section is omitted, a default console appender (`stderr`, `text`) is used.

#### Console Appender

```yaml
appenders:
  console:
    type: console
    stream: stderr   # stderr (default) | stdout
    format: text     # text (default) | json
```

#### File Appender

```yaml
appenders:
  file:
    type: file
    path: logs/storefs.log
    format: text       # text (default) | json
    daily: true        # default true: rotate at local 00:00
    max_size: 100MB    # 0 disables size rotation; integer means MiB
    max_backups: 10    # 0 disables count-based retention
    max_age: 30d       # 0 disables age-based retention; integer means days
    compress: true     # gzip rotated backups
```

File rotation behavior:

- **Daily rotation**: rotates at local midnight, with a write-time date check as a safety net. An empty active file is not backed up; only its date state is updated.
- **Size rotation**: rotates before a write when the current file is non-empty and the write would exceed `max_size`. Rotation granularity is soft, so a file can exceed `max_size` by at most one buffered batch (or one oversized record).
- **Backup naming**: `<path>.<YYYY-MM-DD>.<seq>`, for example `storefs.log.2026-12-27.1`; compressed backups use the `.gz` suffix. Sequence numbers continue across process restarts so existing backups are never overwritten.
- **Retention**: `max_backups` keeps the newest N normal backups; `max_age` removes backups older than the configured duration. When both are configured, a backup is removed if either condition applies. Protected backups are excluded from both counting and deletion.
- **Compression**: backups are gzip-compressed through a temporary file and atomically renamed to `.gz`; the original backup is removed only after the compressed file is verified.
- **Relative paths**: a relative `path` is resolved against the directory containing the StoreFS binary, not the process working directory. For container or systemd deployments, use an absolute path or ensure the binary directory is writable.
- **File ownership**: one log file path must be used by only one StoreFS process. External logrotate or manual rename/replacement of the active file is not supported.
- **Failure protection**: if a roll fails or a new active file cannot be created, the file appender keeps the original data recoverable, may enter a protected/degraded write state, and writes durable `.protected` marker metadata. On restart, protected backups are verified/recovered conservatively; if recovery cannot be proven safe, startup can fail instead of deleting or overwriting logs. Do not manually delete `.protected` files or protected backups.

### `cluster.node.logging.loggers_config`

Routes logger names to appender names. Levels and routing are independent: levels decide whether a record is produced; routing decides which appenders receive it.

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

- `root` is the default route.
- A specific logger entry **replaces** the root route (it is not merged).
- Routing uses the same dot-boundary longest-prefix matching as module levels.
- Every referenced appender must exist in `cluster.node.logging.appenders`, otherwise configuration validation fails at startup.
- When `loggers_config` (or `root`) is omitted, all configured appenders are bound to `root`.

## Output Format

### Text (Default)

Text output includes a local timestamp with numeric timezone offset, level, `[module]`, and message:

```text
2026-12-27 21:20:41.024 +08:00 info [main] Node stops gracefully
2026-12-27 21:47:28.361 +08:00 warn [store.cleanup] node node2 not found for fragment 0; keeping metadata
```

Source code locations such as `main.go:580` and common `version`, `service`, and emitter `node` fields are not added to every log line. If you centralize logs across nodes, add node identity in Filebeat/Logstash metadata.

### JSON (For ELK/Filebeat)

Set `format: json` on an appender to emit one JSON object per line:

```json
{"level":"info","@timestamp":"2026-12-27T21:20:41.024+08:00","msg":"Node stops gracefully","module":"main"}
```

`@timestamp` is RFC3339 with timezone offset. JSON output is intended for structured shipping to ELK; plain-text output remains the default.

Filebeat example:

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

## Usage Examples

### 1. Default Console Only

No `logging:` section is required. Logs go to `stderr` at `info` level.

### 2. Console + Local Rolling File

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

### 3. ELK JSON Output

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

### 4. Send Cleanup Logs Only to File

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

### 5. Enable Buffered Writes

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

## Common Modules

Module names follow the code structure and support arbitrary dotted children:

| Module | Typical Use |
|---|---|
| `main` | Process startup/shutdown |
| `store`, `store.read`, `store.write`, `store.fallback`, `store.cleanup`, `store.file`, `store.multipart`, `store.bucket`, `store.iam` | Object storage data path, fallback, cleanup, file service, IAM metadata |
| `s3`, `s3.object`, `s3.bucket`, `s3.multipart`, `s3.engine`, `s3.select` | S3 API handlers |
| `db` | Database operations |
| `admin`, `admin.api`, `admin.api.icebergadmin` | Admin API |
| `task`, `task.manager`, `task.rebalance`, `task.decommission`, `task.repair`, `task.cleanup` | Maintenance task execution |
| `lifecycle`, `audit`, `notify` | Background services |
| `gossip`, `gossip.memberlist`, `leaderelection`, `leaderelection.raft` | Cluster membership and Raft |
| `catalog`, `catalogbuilder`, `iceberg`, `iceberg.objects` | Catalog and lakehouse |
| `nfs`, `smb`, `rdma`, `nvrdma`, `sts`, `client` | Gateways and integrations |

Use parent module names for broad control (for example `store: warn`) and specific child names for focused debugging (`store.fallback: debug`).

## Third-Party Components

- memberlist logs are routed to module `gossip.memberlist` and mapped from memberlist severity tags. `[DEBUG]` messages are hidden at the default `info` level; enable with `gossip.memberlist: debug` if needed.
- Raft logs are routed to module `leaderelection.raft` with direct level mapping.

## Troubleshooting

- **No file is written**: verify that `cluster.node.logging.appenders` contains an explicit `type: file` appender with `path`. Omitting `logging` intentionally writes only to console.
- **DEBUG messages do not appear**: default global level is `info`; configure the module or global level to `debug` (or `trace` for trace messages).
- **A module's logs are missing**: check both its level (`cluster.node.logging.level`/`cluster.node.logging.modules`) and its route (`cluster.node.logging.loggers_config`). A specific route replaces `root`.
- **Output is JSON**: the appender has `format: json`; remove it or set `format: text` for human-readable output.
- **Timestamps use local timezone**: timestamps show the current process local timezone offset; use `+HH:MM`/`Z` to interpret them.
- **File startup failure**: invalid paths, unwritable directories, duplicate file paths, or unverifiable protected backup state make startup fail deliberately instead of silently losing logs.
- **Appender failure**: console and file appenders are isolated; a failure in one is reported to raw stderr and does not stop the other from writing.

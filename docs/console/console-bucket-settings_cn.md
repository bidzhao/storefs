**[English](console-bucket-settings.md)**

# 桶设置

打开某个桶后，在桶对象页面切换到对应标签页（或访问对应的 `/buckets/:id/...` 页面）进行设置。各标签页独立保存。请确认当前账号对桶有写/管理权限；只读账号可以查看但不能保存。

## 1. Bucket ACL

![桶 ACL](../pics/console/04-bucket-acl_cn.jpg)

ACL 标签页展示桶的授权列表：

- `canonical_user`：指定的 StoreFS 用户（例如桶所有者）
- `all_users`：匿名/公开用户
- `authenticated_users`：任意已认证用户

权限包括 `FULL_CONTROL`、`WRITE`、`READ`、`READ_ACP`、`WRITE_ACP`。

添加授权：

1. 点击 **Add Grant**。
2. 选择授权类型和用户（canonical user 时选择用户），再选择权限。
3. 点击 **Confirm**，可重复添加多条。
4. 点击 **Save** 保存完整授权列表。

所有者的 `FULL_CONTROL` 授权不能从表格删除；其他授权可以在保存前删除。公开 ACL 容易暴露对象，请结合 Bucket Policy 和公开访问设置一起检查。

## 2. Bucket Policy

![Bucket Policy](../pics/console/04-bucket-policy_cn.jpg)

Bucket Policy 标签页以 JSON 方式编辑桶策略。

- 点击 **Format** 可以格式化合法 JSON。
- 在文本框中编辑策略内容。
- 点击 **Save** / **Create** 进行校验并保存；非法 JSON 或非法策略语法会被拒绝。
- 已存在策略时，点击 **Clear** 并确认可以清空策略。

策略采用 AWS 风格字段：`Version`、`Statement`、`Effect`、`Principal`、`Action`、`Resource`，以及可选的 `Condition`。策略评估会与 ACL、IAM 权限共同生效，Public Access Block 可能会限制公开 Allow 语句。

## 3. Lifecycle

![生命周期](../pics/console/04-bucket-lifecycle_cn.jpg)

Lifecycle 标签页列出当前桶的生命周期规则，包括规则 ID、状态、前缀、标签过滤、过期时间、历史版本处理等。

- 点击 **Add Rule** 新建规则，填写基本信息、过滤条件（前缀/标签/大小等）和过期/历史版本策略。
- 通过行内编辑操作修改规则。
- 点击 **Delete All** 并确认可删除全部规则。
- 点击 **Refresh** 重新加载规则。

生命周期由集群生命周期扫描器异步执行。可在 **System Config → Lifecycle** 配置扫描间隔（需要 `super_admin`）。对象锁/法律保留和版本状态会影响过期行为和删除标记。

## 4. Bucket Logging

![桶日志](../pics/console/04-bucket-logging_cn.jpg)

Bucket Logging 标签页用于开启当前桶的 S3 服务端访问日志。

1. 选择或填写保存访问日志对象的**目标桶**。目标桶必须未加密（服务端会拒绝加密目标桶），且日志服务需要有写入权限。
2. 设置目标前缀（例如 `access-logs/`）以及可选的日志滚动配置。
3. 点击 **Enable** / **Save**。
4. 配置完成后页面切换为描述视图，提供 **Edit** 和 **Clear** 操作。

`super_admin` 可在 **System Config → Bucket Logging** 配置全局日志默认参数和目标桶。桶日志投递采用 best-effort 方式，不会阻塞正常 S3 请求。

## 5. Notifications

![桶通知](../pics/console/04-bucket-notification_cn.jpg)

Notifications 标签页管理对象事件的 Webhook 通知。

- 点击 **Add Notification** 打开弹窗。
- 填写目标 **URL**，可使用 **Test** 测试连通性。
- 可选填写 HMAC **Secret**。
- 选择一个或多个事件，例如：
  - `s3:ObjectCreated:*`
  - `s3:ObjectCreated:Put`
  - `s3:ObjectCreated:Copy`
  - `s3:ObjectCreated:CompleteMultipartUpload`
  - `s3:ObjectRemoved:*`
  - `s3:ObjectRemoved:Delete`
  - `*`
- 可选设置前缀/后缀过滤和负载格式（`Native` 或 `AWS Compat`）。
- 打开启用开关并点击 **Save**。

列表展示 URL、事件标签、格式、启用开关以及编辑/删除操作。切换开关可更新状态；删除规则后不再投递新事件。

## 6. 权限与常见问题

- **保存失败 / Forbidden**：当前账号没有该桶的写权限或 ACL 管理权限。
- **桶日志被拒绝**：目标桶已加密或不满足日志目标要求。
- **Policy 保存失败**：检查 JSON 引号、字段拼写，以及 Resource ARN 是否匹配桶名。
- **Lifecycle 没有立即删对象**：生命周期是周期性任务，请检查规则状态、前缀/标签和扫描器配置。

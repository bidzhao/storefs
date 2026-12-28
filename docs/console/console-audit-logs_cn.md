**[English](console-audit-logs.md)**

# 审计日志

## 1. 显示条件与前提

只有集群开启审计且配置了数据库输出（`enabled` + `hasDBOutput`）时，顶部才会显示 **Audit Log** 菜单，且仅管理员角色（`group_admin`、`super_admin`）可用。审计日志记录 S3/Admin API 请求和管理操作，用于故障排查与合规审计。

## 2. 查询审计日志

![审计日志列表](../pics/console/11-audit-list_cn.jpg)

从顶部导航进入 **Audit Log**（`/console/audit-logs`），可使用以下筛选条件：

- **Time Range**：开始和结束时间。
- **User Identity**：按用户名或 `anonymous` 筛选。
- **Operation Type**：按操作类型/路径关键字筛选。
- **Status Code**：按 HTTP 状态码筛选。

点击 **Search** 应用筛选，点击 **Reset** 清空条件。表格展示时间、用户身份、操作类型、资源类型、请求路径、状态码、耗时以及 **Detail** 操作。底部提供分页。

## 3. 查看审计详情

![审计日志详情](../pics/console/11-audit-log-detail_cn.jpg)

点击某一行的 **Detail** 打开详情弹窗，展示：

- 时间、用户身份、操作类型、资源类型、状态码、耗时
- HTTP 方法和路径
- Query String（如有）
- 来源 IP 和 Request ID
- Bucket Name 和 Object Key（如适用）
- Error Code 和 Action Details（如有）

Request ID 可用于与应用日志关联，便于进一步排查。

## 4. 常见场景

- **定位谁删除了对象**：按操作类型/路径关键字（`object`/`DELETE`）和时间范围筛选，然后在详情中查看桶名和对象 Key。
- **检查失败的管理请求**：按非 2xx 状态码筛选，定位权限或参数错误。
- **排查任务操作**：按 `/api/tasks` 路径/操作关键字筛选，查看任务创建、取消、删除请求。
- **导出与保留**：审计日志保留策略和输出配置由集群审计配置管理，不在本页面修改。

## 5. 常见问题

- **看不到 Audit Log 菜单**：审计未开启或未配置数据库输出，请联系管理员检查审计配置。
- **列表为空**：扩大时间范围或清空筛选；高负载下审计写入可能略有延迟。
- **打开页面返回 403**：只有管理员角色可以查看审计日志，普通用户无权访问。
- **详情缺少 Query/Body**：敏感字段可能被审计脱敏逻辑省略或截断。

**[English](console-overview.md)**

# StoreFS Web Admin Console 使用指南

StoreFS Web Admin Console 是 StoreFS 集群的浏览器管理界面，用来管理桶和对象、用户与访问策略、节点与磁盘均衡、后台维护任务、系统配置、Catalog/Iceberg 数据服务以及审计日志。

## 1. 访问与登录

在浏览器中打开 `http://<节点地址>:<节点端口>/console/`。默认节点端口为 `7946`（与集群通信复用同一端口）。登录成功后，控制台会把登录态保存在当前浏览器中，并跳转到 **Bucket List**（`/buckets`）。

控制台会话与当前浏览器配置绑定，30 分钟无操作后过期。会话过期后的下一次点击或 API 请求会返回登录页。

## 2. 界面布局

![控制台总览](../pics/console/01-overview-home_cn.jpg)

控制台主要分为四个区域：

| 区域 | 作用 |
|---|---|
| 顶部导航 | 切换主要模块：Home、System Config、Tasks、Node List、Audit Log、Catalog、Iceberg、Identity & Access、Help Center |
| 左侧菜单 | 显示当前模块下的子页面 |
| 主内容区 | 列表、表单、详情页和弹窗 |
| 右上角 | 切换语言（English / 中文）、打开用户菜单（个人信息、修改密码、MFA、退出登录） |

部分顶部菜单与集群配置和当前角色有关：

- **System Config** 仅 `super_admin` 可见。
- **Tasks** 所有登录用户可见；**Create Task** 仅 `super_admin` 可进入。
- **Node List** 登录用户可见；taint、清理缓存、节点配置快照、decommission/forget 等操作另有权限校验。
- **Audit Log** 仅在开启数据库审计输出且用户为管理员时显示。
- **Catalog** 和 **Iceberg** 在 System Config 中启用对应功能后显示。
- **Identity & Access（IAM）** 仅在账号具备 IAM 管理权限时显示。

## 3. 角色与权限

控制台是 StoreFS Admin API 的客户端。菜单是否显示只是使用提示，服务端仍会对每个请求重新校验权限。

| 角色 | 典型范围 |
|---|---|
| `super_admin` | 集群管理：系统配置、存储策略、用户和组、维护任务创建、节点操作、IAM 管理及管理员菜单 |
| `group_admin` | 管理本组用户和桶；在组授权范围内创建存储策略和桶 |
| `user` | 操作自己有权限的桶和对象；管理个人资料、AccessKey 和 Personal Access Token |
| IAM 管理员 | 具备 `canManageIAM`（或 `super_admin`）的用户可进入 IAM 页面；每个 `/api/iam/*` 请求都会独立鉴权 |

如果页面没有出现在导航中，请同时检查当前角色以及 Catalog、Iceberg、审计、IAM 等功能是否已启用。

## 4. 通用交互

- 列表页的 **Refresh** 用于重新加载数据，适合在其他操作人修改集群后使用。
- 列表支持排序、分页和筛选（例如桶列表的组/用户筛选，任务历史的任务类型/节点筛选）。
- 标签颜色用于区分状态：完成/启用、运行中、需要注意、失败/取消。
- 删除、取消、设置污点、清理缓存等操作会弹出确认框，确认前请看清目标节点或对象。
- 密码、SecretKey 和一次性令牌默认隐藏，不要把生产密钥粘贴到截图或聊天中。

## 5. 文档索引

建议按以下顺序阅读：

1. [账号与登录](console-account_cn.md)
2. [桶与对象](console-buckets-objects_cn.md)
3. [桶设置](console-bucket-settings_cn.md)
4. [用户、组与存储策略](console-access-control_cn.md)
5. [IAM 与 STS](console-iam_cn.md)
6. [节点与拓扑](console-nodes-topology_cn.md)
7. [任务中心](console-tasks_cn.md)
8. [系统配置](console-system-config_cn.md)
9. [Catalog 搜索与 Iceberg](console-catalog-iceberg_cn.md)
10. [审计日志](console-audit-logs_cn.md)

API 级别细节可继续查阅帮助中心里的 `admin-api.md` 和 `s3.md`。

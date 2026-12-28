**[English](console-access-control.md)**

# 用户、组与存储策略

本文介绍 StoreFS 应用层的身份和存储策略。AWS 兼容的 IAM 用户、角色、策略和 OIDC Provider 请参阅 [IAM 与 STS](console-iam_cn.md)。

## 1. 存储策略

![策略列表](../pics/console/05-policy-list_cn.jpg)

进入 **Policy → Policy List**。列表展示策略名、类型、所属组、副本数或 EC 数据/校验分片数、创建时间。

点击 **Add Policy** 创建策略：

![创建策略](../pics/console/05-policy-create_cn.jpg)

| 字段 | 说明 |
|---|---|
| Policy Name | 策略名，组内唯一 |
| Policy Type | `Replicas`（副本）或 `Erasure Coding`（纠删码） |
| Group | 全局策略或指定组；桶只能使用全局或自己可见的组策略 |
| Data Centers | 可选的 DC 允许列表；留空表示不限制 DC |
| Replicas | 副本策略的副本数 |
| Data Shards / Parity Shards | EC 策略的数据分片数和校验分片数 |

注意：

- 策略类型、DC 列表、副本数和 EC 分片参数在**创建后冻结**；编辑已有策略只能改名称（`super_admin` 还可以调整所属组）。
- 组的默认策略不能从该组移走。
- 仍有桶使用的策略不能删除。
- 副本/EC 参数必须与符合 DC 范围的节点数量兼容。

## 2. 用户组

![用户组列表](../pics/console/05-group-list_cn.jpg)

进入 **Group → Group List**（`/console/groups`；新增/编辑需要管理员权限）。

- 用户组包含名称和可选的**默认存储策略**；桶未显式选择策略时使用该默认策略。
- **Add Group** 创建组（超级管理员）。
- **Edit** 修改名称和默认策略；只要仍有策略属于该组，**Delete** 会被拒绝。
- `group_admin` 用户绑定到某个组，只能管理本组范围内的用户和桶。

## 3. 用户

![用户列表](../pics/console/05-user-list_cn.jpg)

进入 **User → User List**（`/console/users`）。列表展示用户名、邮箱、角色、分组、bypass 标志、创建时间和操作（Edit、Delete、Reset、Access Keys）。

![创建用户](../pics/console/05-user-create_cn.jpg)

点击 **Add User** 填写：

| 字段 | 说明 |
|---|---|
| Username | 登录用户名 |
| Email | 可选邮箱；填写时需唯一 |
| Password | 初始密码，需满足表单提示的密码规则 |
| Role | `User`、`Group Admin` 或 `Super Admin`（可分配角色取决于当前操作人） |
| Group | 非超级管理员用户必选 |
| Bypass Governance Retention | 可选的治理保留绕过标志 |

创建用户时会自动生成初始 AccessKey/SecretKey。点击用户行的 **Access Keys** 查看：

![用户 AccessKey 弹窗](../pics/console/05-access-keys_cn.jpg)

- 弹窗展示 AccessKey ID 和掩码后的 SecretKey，点击眼睛图标可以查看。
- **Delete** 删除当前密钥对；没有密钥时弹窗会提供 **Create Access Key** 生成新密钥。
- **Reset** 允许管理员为用户设置新密码。

> 上面的应用用户与 IAM 页面中的 IAM 用户属于不同身份模型。需要 StoreFS 应用账号与配额时使用用户/组/策略页面；需要 AWS 兼容主体、策略、角色和 STS 时使用 IAM。

## 4. 权限与清理建议

- 接入或下线客户端时及时轮换/删除 AccessKey。
- 删除策略或用户组前，先删除相关桶或解除引用。
- 前端角色限制只是提示，所有 Admin API 请求都会在服务端重新鉴权。

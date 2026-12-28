**[English](console-iam.md)**

# IAM 与 STS

Identity & Access（IAM）页面提供 AWS 兼容的身份管理。只有具备 IAM 管理权限的账号（`super_admin` 或 `canManageIAM=true`）能看到该菜单；后端会对每个 `/api/iam/*` 请求独立鉴权。

## 1. IAM 概览

![IAM 概览](../pics/console/06-iam-overview_cn.jpg)

概览页展示当前账号的 IAM 计数：Users、Groups、Policies、Roles、Access Keys、OIDC Providers，并提供主要页面的快捷入口。

## 2. IAM 用户

![IAM 用户](../pics/console/06-iam-users_cn.jpg)

进入 **IAM → Users**。列表展示用户名、路径、所属组、AccessKey 数量和创建时间。

- 点击 **Create User**，填写用户名、可选路径（例如 `/automation/`）和邮箱。
- 点击用户名进入详情页，包含 **Overview**、**Access Keys** 和 **Permissions**（内联/附加策略）标签页。
- AccessKey 在用户详情页创建和管理，创建时展示 Secret。
- 删除用户前确认其密钥、组关系和策略不再需要；删除会级联清理 IAM 子资源。

IAM 用户的 ARN 形如 `arn:aws:iam::000000000000:user/automation/ci-deploy`。

## 3. IAM 组

![IAM 组](../pics/console/06-iam-groups_cn.jpg)

进入 **IAM → Groups**。IAM 组通过非根路径（例如 `/teams/`）与传统 StoreFS 用户组区分；路径为 `/` 的传统组不会显示在这里。

- 点击 **Create Group**，填写组名和可选路径。
- 点击组名进入详情页，包含 **Overview**、**Members** 和 **Permissions**（内联/附加策略）标签页。
- 在 Members 标签添加用户到组，或移除不再需要权限的成员。
- 删除组会同时清理成员关系和策略，确认后执行。

## 4. IAM 策略

![IAM 策略](../pics/console/06-iam-policies_cn.jpg)

进入 **IAM → Policies** 浏览托管策略。列表展示策略名、ARN 和类型（AWS Managed 或 Customer Managed）。

- 可用类型筛选切换 All、AWS Managed、Customer Managed。
- 点击策略名在详情弹窗中查看 JSON 文档。
- AWS 托管策略在控制台中只读；内联策略在用户/组/角色详情页的 Permissions 标签页中管理，可新增、编辑和删除 JSON 文档。

## 5. IAM 角色与信任策略

![IAM 角色](../pics/console/06-iam-roles_cn.jpg)

进入 **IAM → Roles**。列表展示角色名、路径、内联策略数、附加策略数和创建时间。

- 点击 **Create Role**，填写角色名、路径、描述、**Max Session Duration**（秒，最小 900）和 JSON **Trust Policy**。
- 点击角色名进入 **Role Detail**，包含 **Overview**、**Trust Relationships** 和 **Permissions** 标签页。

![IAM 角色详情](../pics/console/06-iam-role-detail_cn.jpg)

在 **Trust Relationships** 标签页点击 **Edit Trust Policy** 修改角色信任策略 JSON；在 **Permissions** 标签页管理内联策略和附加托管策略。确认后可以在列表页删除角色。

使用 Web Identity 联邦的信任策略示例如下：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::000000000000:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity"
    }
  ]
}
```

## 6. OIDC Provider

![OIDC Provider](../pics/console/06-iam-oidc-providers_cn.jpg)

进入 **IAM → OIDC Providers** 管理供 `AssumeRoleWithWebIdentity` 使用的签发方白名单。

- 点击 **Create OIDC Provider**，填写签发方 URL（例如 `https://token.actions.githubusercontent.com`）和可选的 Client IDs。
- 列表展示 Provider URL 和 Client IDs；仍有角色引用该 Provider 时不能删除（服务端返回冲突）。
- StoreFS 会通过该签发方发现 JWKS，并验证角色信任该 Provider 时提交的令牌。

## 7. STS 与控制台的关系

Web 控制台**没有独立的 STS 页面**。STS 临时凭证通过 AWS 兼容 API 或 SDK/CLI 获取，例如：

- `sts:AssumeRole`：按角色信任策略扮演 IAM 角色
- `sts:GetSessionToken`：为已认证用户获取临时凭证
- `sts:AssumeRoleWithWebIdentity`：用 OIDC ID Token 换取角色临时凭证
- `sts:GetCallerIdentity`：查看当前调用者身份

控制台负责配置配套 IAM 对象：角色、信任策略、最大会话时长、权限和 OIDC Provider。随后在 AWS SDK/CLI 或应用中配置 StoreFS 端点并调用 STS。

## 8. 注意事项

- 如果看不到 Identity & Access 菜单，说明当前账号没有 `canManageIAM`/IAM 管理员权限。
- IAM 对象按账号隔离，请确认登录的是拥有这些 IAM 用户/角色的账号。
- JSON 策略和信任策略必须格式正确，ARN、Action、Principal 字段填写准确，否则服务端会拒绝保存。

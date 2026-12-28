**[English](console-account.md)**

# 账号、登录与个人访问令牌

## 1. 登录

![登录页](../pics/console/02-login_cn.jpg)

打开 `/console/login`，输入用户名和密码。登录成功后控制台跳转到桶列表。登录页也提供语言切换。

如果账号需要修改初始密码，首次登录会跳转到 **Change Password**。请先完成改密再使用其他页面。

## 2. 修改密码

![修改密码](../pics/console/02-change-password_cn.jpg)

点击右上角用户菜单中的 **Change Password**，或直接访问 `/console/change-password`。

1. 输入旧密码。
2. 输入新密码并再次确认。
3. 点击 **Confirm**。

改密成功后旧登录令牌会被撤销，下次登录请使用新密码。

## 3. 多因素认证（MFA）

![MFA 设置](../pics/console/02-mfa-settings_cn.jpg)

点击用户菜单中的 **Two-Factor Authentication**（或访问 `/console/mfa`）。

- 点击 **Enable MFA** 生成二维码和备用码。
- 用认证器扫描二维码，输入 6 位验证码并确认。
- 妥善保存备用码，用于认证器不可用时恢复访问。
- 如需关闭 MFA，在关闭弹窗中输入当前密码和有效验证码。

开启 MFA 后，密码登录会要求输入验证码。脚本或无头客户端建议改用 Personal Access Token，而不是交互式 MFA。

## 4. 个人资料与 AccessKey

![个人资料与 AccessKey](../pics/console/02-profile-access-keys_cn.jpg)

从用户菜单进入 **Profile**（`/console/profile`）。第一张卡片展示用户名、角色、邮箱、所属组和创建时间。

**Access Keys** 卡片管理 S3 客户端（`aws s3api`、SDK、StoreFS MCP 的 S3 工具等）使用的 AccessKey/SecretKey：

1. 卡片显示当前 AccessKey ID 和掩码后的 SecretKey，点击眼睛图标可临时查看。
2. 点击复制图标可以复制 ID 或密钥。
3. **Delete Access Keys** 会在确认后删除当前密钥对；删除后卡片会显示 **Create Access Key** 按钮。
4. 点击 **Create Access Key** 生成新的密钥对。SecretKey 默认以密码形式隐藏，请在离开页面前保存。

![删除后的 AccessKey 区域](../pics/console/02-access-key-empty_cn.jpg)

![重新生成 AccessKey](../pics/console/02-access-key-created_cn.jpg)

## 5. Personal Access Token（PAT）

![PAT 列表](../pics/console/02-profile-pat_cn.jpg)

PAT 用于脚本和 MCP 客户端等自动化场景。在 Profile 页面的 **Personal Access Tokens** 卡片中管理。

1. 点击 **Create Token**。
2. 输入描述（例如 `console-docs-demo`），选择有效期：7 天、30 天、90 天、1 年、2 年、5 年或永久。

![创建 PAT 弹窗](../pics/console/02-pat-create-dialog_cn.jpg)

3. 点击 **Confirm**。完整 Token **只在创建时显示一次**，请立即复制保存。

![PAT 创建结果](../pics/console/02-pat-created_cn.jpg)

列表中展示描述、前缀（`stfs_` 开头）、创建时间和过期时间。点击删除图标可以撤销令牌，撤销后令牌立即失效。

MCP 客户端可以用 `storefs_login_with_pat(pat="stfs_...")` 登录。PAT 不依赖交互式 MFA，适合自动化环境。

## 6. 语言、会话与退出

- 右上角语言菜单可切换 English / 中文，选择会保存在当前浏览器。
- 控制台 30 分钟无操作后会话过期。
- 从用户菜单选择 **Logout** 会在服务端注销当前 JWT，并清除本地登录态。

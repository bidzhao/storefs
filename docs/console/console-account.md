**[查看中文版](console-account_cn.md)**

# Account, Login and Personal Access Tokens

## 1. Signing in

![Login page](../pics/console/02-login_en.jpg)

Open `/console/login` and enter your username and password. On success the console redirects to the bucket list. The sign-in page also provides a language switch.

If the account must change its password, the first login is redirected to **Change Password**. Complete the password change before continuing.

## 2. Changing your password

![Change password](../pics/console/02-change-password_en.jpg)

Open the user menu at the top right and choose **Change Password**, or go to `/console/change-password`.

1. Enter the old password.
2. Enter the new password and confirm it.
3. Click **Confirm**.

After the change the old login token is revoked. Use the new password on the next sign-in.

## 3. Multi-factor authentication (MFA)

![MFA settings](../pics/console/02-mfa-settings_en.jpg)

Open the user menu and choose **Two-Factor Authentication** (or `/console/mfa`).

- Click **Enable MFA** to generate a QR code and backup codes.
- Scan the QR code with an authenticator app, enter the 6-digit code, and confirm.
- Store the backup codes securely; they are used to recover access when the authenticator is unavailable.
- To disable MFA, open the disable dialog, enter the current password and a valid code.

When MFA is enabled, password login asks for a verification code. Headless tools and scripts should use a Personal Access Token instead of interactive MFA.

## 4. Profile: user information and AccessKeys

![Profile and AccessKeys](../pics/console/02-profile-access-keys_en.jpg)

Open **Profile** from the user menu (`/console/profile`). The first card shows your username, role, email, group, and creation time.

The **Access Keys** card manages the AccessKey/SecretKey pair used by S3 clients (including `aws s3api`, SDKs, and StoreFS MCP S3 tools):

1. The current AccessKey ID and masked SecretKey are displayed. Click the eye icon to reveal the secret temporarily.
2. Use the copy icons to copy the ID or secret.
3. **Delete Access Keys** removes the current pair after confirmation. When no pair exists, the card offers **Create Access Key**.
4. Click **Create Access Key** to generate a new pair. The SecretKey is shown only as a masked input; save it before closing the page.

![Empty access keys](../pics/console/02-access-key-empty_en.jpg)

![Access key created](../pics/console/02-access-key-created_en.jpg)

## 5. Personal Access Tokens (PAT)

![PAT list](../pics/console/02-profile-pat_en.jpg)

PATs are long-lived tokens for scripts and MCP clients. Open **Personal Access Tokens** in Profile.

1. Click **Create Token**.
2. Enter a description (for example `console-docs-demo`) and choose an expiry: 7 days, 30 days, 90 days, 1 year, 2 years, 5 years, or forever.

![Create PAT dialog](../pics/console/02-pat-create-dialog_en.jpg)

3. Click **Confirm**. The full token is displayed **only once**; copy it immediately.

![Created PAT](../pics/console/02-pat-created_en.jpg)

The list shows the description, prefix (`stfs_` prefix), creation time, and expiry time. Click the delete icon to revoke a token. A revoked token can no longer be used.

For MCP login, call `storefs_login_with_pat(pat="stfs_...")`. PATs bypass interactive MFA and are recommended for automated clients.

## 6. Language, session and logout

- Use the language menu at the top right to switch between English and 中文. The choice is stored in the browser.
- The console session times out after 30 minutes of inactivity.
- Choose **Logout** from the user menu to revoke the current JWT on the server and clear the local session.

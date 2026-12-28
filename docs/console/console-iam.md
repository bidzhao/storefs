**[查看中文版](console-iam_cn.md)**

# IAM and STS

The Identity & Access (IAM) section provides AWS-compatible identity management. It is visible only to accounts with IAM administration permission (`super_admin` or a user returned with `canManageIAM=true`). The backend independently authorizes every `/api/iam/*` request.

## 1. IAM overview

![IAM overview](../pics/console/06-iam-overview_en.jpg)

The overview shows the current account's IAM counts: Users, Groups, Policies, Roles, Access Keys, and OIDC Providers, plus quick links to the main IAM pages.

## 2. IAM users

![IAM users](../pics/console/06-iam-users_en.jpg)

Open **IAM → Users**. The list shows user name, path, groups, access key count, and creation time.

- Click **Create User** and enter a name, optional path (for example `/automation/`), and email.
- Click a user name to open its detail page with tabs for **Overview**, **Access Keys**, and **Permissions** (inline/attached policies).
- Access keys are created and managed on the user detail page; secrets are shown when created.
- Delete a user only when its keys/memberships/policies are no longer needed; deletion cascades IAM sub-resources.

IAM users have their own ARN format, for example `arn:aws:iam::000000000000:user/automation/ci-deploy`.

## 3. IAM groups

![IAM groups](../pics/console/06-iam-groups_en.jpg)

Open **IAM → Groups**. IAM groups are distinguished from legacy StoreFS groups by a non-root path (for example `/teams/`); legacy groups with path `/` are not listed here.

- Click **Create Group**, enter a group name and optional path.
- Click the group name to open details: **Overview**, **Members**, and **Permissions** (inline and attached policies).
- Add users to the group from the Members tab; remove members when access should be revoked.
- Deleting a group removes its memberships and policies after confirmation.

## 4. IAM policies

![IAM policies](../pics/console/06-iam-policies_en.jpg)

Open **IAM → Policies** to browse managed policies. The table shows policy name, ARN, and type (AWS Managed or Customer Managed).

- Use the type filter to switch between All, AWS Managed, and Customer Managed.
- Click a policy name to view its JSON document in a detail dialog.
- AWS managed policies are read-only in the console. Inline policies are managed from the user/group/role details Permissions tab, where you can add, edit, or delete JSON documents.

## 5. IAM roles and trust relationships

![IAM roles](../pics/console/06-iam-roles_en.jpg)

Open **IAM → Roles**. The list shows role name, path, inline policy count, attached policy count, and creation time.

- Click **Create Role** and fill in role name, path, description, **Max Session Duration** (seconds, minimum 900), and a JSON **Trust Policy**.
- Click a role name to open **Role Detail** with tabs **Overview**, **Trust Relationships**, and **Permissions**.

![IAM role detail](../pics/console/06-iam-role-detail_en.jpg)

On **Trust Relationships**, click **Edit Trust Policy** to modify the assume-role trust policy JSON. On **Permissions**, manage inline policies and attached managed policies. Deleting a role is available from the list after confirmation.

A typical trust policy for web identity federation looks like:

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

## 6. OIDC providers

![OIDC providers](../pics/console/06-iam-oidc-providers_en.jpg)

Open **IAM → OIDC Providers** to manage issuer whitelist entries used by `AssumeRoleWithWebIdentity`.

- Click **Create OIDC Provider** and enter the issuer URL (for example `https://token.actions.githubusercontent.com`) and optional client IDs.
- The table shows provider URL and client IDs; delete a provider only if no role references it (the server returns a conflict if a role still uses it).
- StoreFS discovers the issuer JWKS and validates tokens issued by this provider when a role trusts it.

## 7. STS: how it relates to the console

There is **no standalone STS page** in the web console. STS tokens are obtained programmatically through the AWS-compatible API or SDK/CLI, for example:

- `sts:AssumeRole` — assume an IAM role using credentials/trust policy
- `sts:GetSessionToken` — obtain temporary credentials for an authenticated user
- `sts:AssumeRoleWithWebIdentity` — exchange an OIDC ID token for temporary role credentials
- `sts:GetCallerIdentity` — inspect the caller identity

Use this console to configure the supporting IAM objects: roles, trust policies, max session duration, permissions, and OIDC providers. Then configure your AWS SDK/CLI or application with the StoreFS endpoint and call STS.

## 8. Notes

- If the Identity & Access menu is missing, the account lacks `canManageIAM`/IAM admin permission.
- IAM objects are account-scoped; make sure you are signed in with the account that owns the IAM users/roles.
- JSON policies and trust policies must be valid JSON with correct ARN/action/principal fields; the server rejects malformed documents.

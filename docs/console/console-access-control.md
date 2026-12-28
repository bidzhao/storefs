**[查看中文版](console-access-control_cn.md)**

# Users, Groups and Storage Policies

This section covers StoreFS application-level identity and storage policies. For AWS-compatible IAM users, roles, policies, and OIDC providers, see [IAM and STS](console-iam.md).

## 1. Storage policies

![Policy list](../pics/console/05-policy-list_en.jpg)

Open **Policy → Policy List**. The list shows policy name, type, owning group, replica count or EC data/parity shards, and creation time.

Click **Add Policy** to create a policy:

![Create policy](../pics/console/05-policy-create_en.jpg)

| Field | Description |
|---|---|
| Policy Name | Policy name, unique within the group |
| Policy Type | `Replicas` or `Erasure Coding` |
| Group | Global policy or a specific group; only global or group-visible policies can be used by buckets |
| Data Centers | Optional DC allow-list; empty means no DC restriction |
| Replicas | Replica count for `Replicas` policies |
| Data Shards / Parity Shards | EC parameters for `Erasure Coding` policies |

Important rules:

- Policy type, DC list, replica count, and EC shards are **frozen after creation**; editing an existing policy only changes its name (and `super_admin` may reassign its group).
- A group's default policy cannot be moved away from that group.
- A policy still referenced by a bucket cannot be deleted.
- The replica/EC parameters must be compatible with the number of configured nodes in the eligible DC scope.

## 2. Groups

![Group list](../pics/console/05-group-list_en.jpg)

Open **Group → Group List** (`/console/groups`; add/edit requires admin rights).

- Each group has a name and an optional **default storage policy** used when a bucket does not select a policy explicitly.
- **Add Group** creates a group (super_admin).
- **Edit** changes the name/default policy; **Delete** is rejected while any policy still belongs to the group.
- `group_admin` users are bound to a group and manage users/buckets within their group scope.

## 3. Users

![User list](../pics/console/05-user-list_en.jpg)

Open **User → User List** (`/console/users`). The list shows username, email, role, group, bypass flag, creation time, and actions (Edit, Delete, Reset, Access Keys).

![Create user](../pics/console/05-user-create_en.jpg)

Click **Add User** and fill in:

| Field | Description |
|---|---|
| Username | Login name |
| Email | Optional email address; unique when provided |
| Password | Initial password; follow the password policy shown by the form |
| Role | `User`, `Group Admin`, or `Super Admin` (eligible roles depend on the current operator) |
| Group | Required for non-super-admin users |
| Bypass Governance Retention | Optional governance bypass flag |

Creating a user generates an initial AccessKey/SecretKey pair automatically. Use the **Access Keys** action on the user row to inspect it:

![User access keys](../pics/console/05-access-keys_en.jpg)

- The modal shows the AccessKey ID and a masked SecretKey; click the eye icon to view it.
- **Delete** removes the key pair; if no key exists, the modal offers **Create Access Key** to generate a new pair.
- **Reset** lets an administrator set a new password for the user.

> Legacy application users above and IAM users in the IAM section are different identity models. Use the group/user/policy screens for StoreFS application accounts and quotas; use IAM when you need AWS-compatible principals, policies, roles, and STS.

## 4. Permissions and cleanup

- Remove or rotate user AccessKeys when onboarding/offboarding clients.
- Delete buckets or detach references before deleting a policy/group.
- Role visibility in the UI is a hint; every Admin API call is authorized on the server.

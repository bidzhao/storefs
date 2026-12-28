**[查看中文版](console-overview_cn.md)**

# StoreFS Web Admin Console Guide

The StoreFS Web Admin Console is the browser-based management interface for a StoreFS cluster. Use it to manage buckets and objects, users and access policies, nodes and disk balance, background maintenance tasks, system configuration, Catalog/Iceberg data services, and audit logs.

## 1. Access and sign-in

Open `http://<node-address>:<node-port>/console/` in a modern browser. The default node port is `7946` (the same port used by the cluster transport). After you sign in, the console stores the session in the current browser and redirects to **Bucket List** (`/buckets`).

The console session is tied to the browser tab/profile and expires after 30 minutes of inactivity. When the session expires, the next click or API request returns you to the sign-in page.

## 2. Interface layout

![Console overview](../pics/console/01-overview-home_en.jpg)

The console has four main areas:

| Area | Purpose |
|---|---|
| Top navigation | Switch between major modules: Home, System Config, Tasks, Node List, Audit Log, Catalog, Iceberg, Identity & Access, Help Center |
| Left sidebar | Shows the sub-pages of the active module |
| Main content | Lists, forms, detail pages, and dialogs |
| Top-right area | Switch language (English / 中文) and open the user menu (Profile, Change Password, MFA, Logout) |

Some top-menu items depend on cluster configuration and your role:

- **System Config** is visible to `super_admin`.
- **Tasks** is visible to all signed-in users; **Create Task** requires `super_admin`.
- **Node List** is visible to signed-in users; taint, cache clear, node snapshot, and decommission/forget actions have additional permission checks.
- **Audit Log** appears when audit logging to the database is enabled and the user is an admin.
- **Catalog** and **Iceberg** appear after the corresponding feature is enabled in System Config.
- **Identity & Access (IAM)** appears when the account has IAM management permission.

## 3. Roles and permissions

The console is a client of the StoreFS Admin API. Menu visibility is only a convenience; the server always checks permissions again for every request.

| Role | Typical scope |
|---|---|
| `super_admin` | Full cluster management: system configuration, storage policies, users and groups, maintenance task creation, node operations, IAM management, and access to admin-only menus |
| `group_admin` | Manages users and buckets within its group; can create storage policies and buckets according to group authorization |
| `user` | Works with buckets/objects it has permission to access; can manage its own profile, access keys, and personal access tokens |
| IAM administrator | Users with `canManageIAM` (or `super_admin`) can open the IAM section; each `/api/iam/*` request is authorized independently |

If a page is missing from the navigation, check both your role and whether the related feature (Catalog, Iceberg, audit, IAM) is enabled.

## 4. Common interactions

- Use **Refresh** on list pages to reload data after another operator changes the cluster.
- Lists support column sorting, pagination, and filtering where available (for example, bucket list group/user filters and task type/status filters).
- Green/blue/orange/red tags show status: completed/enabled, running/active, warning/needs attention, failed/cancelled.
- Destructive actions (delete, cancel, taint, clear cache) open a confirmation dialog. Read the dialog carefully before confirming.
- Passwords, secret keys, and one-time tokens are concealed by default. Do not paste production secrets into screenshots or chat.

## 5. Documentation map

Read the guide in this order for a complete tour:

1. [Account and login](console-account.md)
2. [Buckets and objects](console-buckets-objects.md)
3. [Bucket settings](console-bucket-settings.md)
4. [Users, groups and storage policies](console-access-control.md)
5. [IAM and STS](console-iam.md)
6. [Nodes and topology](console-nodes-topology.md)
7. [Task center](console-tasks.md)
8. [System configuration](console-system-config.md)
9. [Catalog search and Iceberg](console-catalog-iceberg.md)
10. [Audit logs](console-audit-logs.md)

For API-level details, see `admin-api.md` and `s3.md` in the Help Center.

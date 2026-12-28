**[查看中文版](console-audit-logs_cn.md)**

# Audit Logs

## 1. Visibility and prerequisites

The **Audit Log** top-menu item appears only when the cluster has audit logging enabled **and** a database output is configured (`enabled` + `hasDBOutput`). The menu is available to admin users (`group_admin` and `super_admin`). Audit logs record S3/Admin API requests and administrative operations for troubleshooting and compliance.

## 2. Searching audit logs

![Audit logs list](../pics/console/11-audit-list_en.jpg)

Open **Audit Log** from the top navigation (`/console/audit-logs`). Use the filters:

- **Time Range**: start and end time.
- **User Identity**: filter by user name or `anonymous`.
- **Operation Type**: filter by operation/path keyword.
- **Status Code**: filter by HTTP status code.

Click **Search** to apply the filters; click **Reset** to clear them. The table shows timestamp, user identity, operation type, resource type, request path, status code, duration, and a **Detail** action. Results are paginated at the bottom.

## 3. Viewing audit detail

![Audit log detail](../pics/console/11-audit-log-detail_en.jpg)

Click **Detail** on a row to open the detail dialog. It shows:

- timestamp, user identity, operation type, resource type, status code, duration
- HTTP method and path
- query string (when present)
- source IP and request ID
- bucket name and object key (when applicable)
- error code and action details (when present)

Use the request ID to correlate audit entries with application logs and support investigations.

## 4. Common scenarios

- **Finding who deleted an object**: filter by operation type/path keyword (`object`/`DELETE`), narrow the time range, then inspect bucket/object fields in the detail dialog.
- **Checking failed admin calls**: filter by non-2xx status code to see permission or parameter errors.
- **Investigating task operations**: filter by `/api/tasks` path/operation keywords to see create/cancel/delete requests.
- **Exporting or retention**: audit retention and output configuration are managed by the cluster audit configuration, not by this page.

## 5. Troubleshooting

- **No Audit Log menu**: audit is disabled or has no DB output configured; ask an administrator to check the audit configuration.
- **Empty list**: widen the time range or clear filters. Audit writes may be delayed slightly under load.
- **403 when opening the page**: only admin roles can view audit logs; regular users cannot access this page.
- **Missing query/body details**: sensitive values may be intentionally omitted or truncated by audit sanitization.

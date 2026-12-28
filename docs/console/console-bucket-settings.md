**[查看中文版](console-bucket-settings_cn.md)**

# Bucket Settings

After opening a bucket, switch to the desired tab on the bucket object page (or open the corresponding `/buckets/:id/...` route). Settings are saved separately per tab. Ensure your account has write/manage permission for the bucket; read-only users can view but not save changes.

## 1. Bucket ACL

![Bucket ACL](../pics/console/04-bucket-acl_en.jpg)

The ACL tab shows the grants of the bucket:

- `canonical_user` — a specific StoreFS user (for example the bucket owner)
- `all_users` — anonymous/public users
- `authenticated_users` — any authenticated user

Permissions include `FULL_CONTROL`, `WRITE`, `READ`, `READ_ACP`, and `WRITE_ACP`.

To add a grant:

1. Click **Add Grant**.
2. Choose grantee type and user (when canonical user), then choose permission.
3. Click **Confirm**; repeat for additional grants.
4. Click **Save** to persist the complete grant list.

The owner's `FULL_CONTROL` grant cannot be removed from the table; other grants can be deleted before saving. Public ACL grants make objects easier to expose — review them together with bucket policy and public access settings.

## 2. Bucket Policy

![Bucket Policy](../pics/console/04-bucket-policy_en.jpg)

The Bucket Policy tab edits the bucket policy document as JSON.

- Click **Format** to pretty-print valid JSON.
- Edit the policy directly in the text area.
- Click **Save** / **Create** to validate and save; invalid JSON or invalid policy syntax is rejected.
- When a policy exists, **Clear** removes it after confirmation.

Policies use AWS-style `Version`, `Statement`, `Effect`, `Principal`, `Action`, `Resource`, and optional `Condition` fields. Policy evaluation combines with ACL and IAM permissions, and Public Access Block settings may restrict public-allow statements.

## 3. Lifecycle

![Lifecycle](../pics/console/04-bucket-lifecycle_en.jpg)

The Lifecycle tab lists rules configured for the bucket. Each rule shows rule ID, status, prefix, tag filter, expiration, and noncurrent-version settings.

- Click **Add Rule** to create a rule; fill in basic information, filter (prefix/tags/size if available), expiration, and noncurrent version actions.
- Use the row edit action to modify a rule.
- Use **Delete All** to remove all rules after confirmation.
- Click **Refresh** to reload rules from the server.

Lifecycle expiration runs asynchronously in the cluster lifecycle scanner. Configure the scanner interval in **System Config → Lifecycle** (requires `super_admin`). Object lock/legal hold and versioning affect how expiration and delete markers behave.

## 4. Bucket Logging

![Bucket Logging](../pics/console/04-bucket-logging_en.jpg)

The Bucket Logging tab enables S3 server access logging for this bucket.

1. Select or enter the **target bucket** that stores access log objects. The target bucket must be unencrypted (the server rejects encrypted logging targets) and must be writable by the logging service.
2. Set a target prefix (for example `access-logs/`) and optional log roll settings.
3. Click **Enable** / **Save**.
4. After configuration, the tab switches to a description view with **Edit** and **Clear** actions.

Global logging defaults and target bucket configuration are available under **System Config → Bucket Logging** for `super_admin`. Bucket logging delivery is best-effort and does not block normal S3 requests.

## 5. Notifications

![Bucket Notifications](../pics/console/04-bucket-notification_en.jpg)

The Notifications tab manages webhook notifications for object events.

- Click **Add Notification** to open the dialog.
- Enter the destination **URL**; optionally test it with the **Test** button.
- Set an optional HMAC **Secret**.
- Select one or more events, for example:
  - `s3:ObjectCreated:*`
  - `s3:ObjectCreated:Put`
  - `s3:ObjectCreated:Copy`
  - `s3:ObjectCreated:CompleteMultipartUpload`
  - `s3:ObjectRemoved:*`
  - `s3:ObjectRemoved:Delete`
  - `*`
- Optionally set prefix/suffix filters and payload format (`Native` or `AWS Compat`).
- Enable the switch and click **Save**.

The list shows URL, event tags, format, enabled switch, and edit/delete actions. Toggling the switch updates the notification status; deleting a rule stops future deliveries.

## 6. Permissions and troubleshooting

- **Forbidden / no save**: the account lacks write or ACL management permission on this bucket.
- **Bucket logging rejected**: the target bucket is encrypted or otherwise not eligible for access-log delivery.
- **Policy rejected**: validate JSON quoting and AWS policy fields; check that the resource ARN matches the bucket name.
- **Lifecycle does not delete objects immediately**: lifecycle is periodic; verify rule status/prefix/tags and the scanner configuration.

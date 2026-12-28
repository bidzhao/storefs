**[查看中文版](console-buckets-objects_cn.md)**

# Buckets and Objects

## 1. Bucket list

![Bucket list](../pics/console/03-bucket-list_en.jpg)

Open the bucket list from **Home** or **Bucket → Bucket List** (`/console/buckets`).

- **Group / User filters**: `super_admin` must choose a group first; `group_admin` and `user` see the buckets allowed for their account. Use the user filter to narrow to one owner.
- The table shows bucket name, policy name/type, owner, encryption, versioning, object lock, public access, lifecycle rule count, last update time, and creation time.
- Click a **bucket name** to open its object page.
- **Add Bucket** creates a new bucket (admin users only).
- **Refresh** reloads the list. Column headers support sorting; the pagination bar appears when results exist.

## 2. Create or edit a bucket

![Create bucket](../pics/console/03-bucket-create_en.jpg)

Click **Add Bucket** (`/console/buckets/add`) and fill in the form:

| Field | Description |
|---|---|
| Bucket Name | Globally unique bucket name |
| Policy Name | Storage policy used by the bucket (replicas or erasure) |
| Bucket Owner | Owner user; administrators can assign it to a group member |
| Encryption | SSE-S3, SSE-KMS (requires a KMS key), or None |
| Versioning | Enable object versioning (`Enabled`) or leave unversioned |
| Object Lock | Enable retention/legal hold protection when required |
| Public Access | Whether the bucket is public; keep off unless intended |
| Lock Mode / Retention | Shown when Object Lock is enabled (COMPLIANCE or GOVERNANCE) |

The same page is used for editing an existing bucket (`/buckets/edit/:id`), where the fields available for change depend on bucket state (for example versioning can normally be enabled or suspended, not disabled).

## 3. Bucket object page

![Bucket objects](../pics/console/03-bucket-objects_en.jpg)

Click a bucket name to open its detail page. The top tabs share one bucket context:

- **Object List** — browse objects
- **Bucket ACL**
- **Notifications**
- **Lifecycle**
- **Bucket Logging**
- **Bucket Policy**

The Object List table includes object name, size, checksum, encryption state/mode, write time, status, creation time, and actions. Use **Refresh** to reload and the pagination controls for large buckets. If versioning is enabled, use the **View Delete Markers** switch to show or hide delete markers.

Click **Download** on an object row to download it through the browser; click **Delete** to remove it (subject to object lock/legal hold rules).

Click an object name to open the **Object Information** dialog:

![Object detail](../pics/console/03-object-detail_en.jpg)

The dialog shows bucket/object name, object status, policy type, creation time, object tags, and the **Fragments** table. Expand a fragment row to inspect each part's node name, disk, storage path, size, checksum, creation time, status, and (for erasure coding) shard number.

> The browser upload and delete buttons are shown to non-`super_admin` accounts with bucket write permission. `super_admin` accounts currently do not get the browser upload/delete controls; use the bucket owner or a group admin for UI uploads, or use an S3 client/API.

## 4. Upload a file

![Upload dialog](../pics/console/03-object-upload-dialog_en.jpg)

Click **Upload File** to open the upload dialog:

1. Drag a file into the drop zone or click to select it.
2. Review file information; optionally add up to 10 tags (key/value).
3. Click **Start Upload** and wait for the progress bar to finish.
4. On success the object appears in the object list. For versioned buckets, a new version is created.

Large or programmatic uploads are better handled by the S3 API or SDK. The console uploader is intended for interactive single-file operations.

## 5. Multipart uploads

![Multipart uploads](../pics/console/03-bucket-multipart_en.jpg)

Click **Multipart Upload List** on the object page, or open `/buckets/:id/multipart-uploads`.

The list shows object name, upload ID, initiated time, status, encryption, lock mode, expiration time, and actions. Incomplete multipart uploads consume storage until completed or aborted; use the row actions to complete or abort them. Use **Object List** to return to the bucket objects page.

Click an object name (or **View Parts** in the list) to open the **Multipart Upload Detail** dialog and inspect its **Parts** list:

![Multipart parts list](../pics/console/03-multipart-parts_en.jpg)

The Parts table shows each uploaded part with part number, size, checksum, upload time, status, and a **View Fragments** action to inspect fragment distribution and storage paths. Use the detail dialog to verify parts before completing or aborting the upload.

## 6. Tips

- After changing bucket settings in another tab, refresh the object page to reload nested settings.
- Deleting a non-empty bucket is rejected; delete objects/versions first or use the bucket lifecycle/cleanup procedures.
- Bucket-level access is controlled by ACL, bucket policy, and the caller's IAM/user permissions. See [Bucket settings](console-bucket-settings.md) and [IAM and STS](console-iam.md).

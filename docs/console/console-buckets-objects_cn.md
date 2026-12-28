**[English](console-buckets-objects.md)**

# 桶与对象

## 1. 桶列表

![桶列表](../pics/console/03-bucket-list_cn.jpg)

从顶部 **Home** 或左侧 **Bucket → Bucket List**（`/console/buckets`）进入桶列表。

- **Group / User 筛选**：`super_admin` 必须先选择组；`group_admin` 和 `user` 只能看到当前账号有权限的桶。可以用用户筛选缩小到某个所有者。
- 列表展示桶名、策略名/类型、所有者、加密、版本控制、对象锁、公开访问、生命周期规则数量、最后更新时间和创建时间。
- 点击 **桶名**进入对象页面。
- **Add Bucket** 创建新桶（管理员可用）。
- **Refresh** 刷新数据。列头支持排序；有数据时底部显示分页控件。

## 2. 创建或编辑桶

![创建桶](../pics/console/03-bucket-create_cn.jpg)

点击 **Add Bucket**（`/console/buckets/add`），填写表单：

| 字段 | 说明 |
|---|---|
| Bucket Name | 全局唯一的桶名 |
| Policy Name | 桶使用的存储策略（副本或纠删码） |
| Bucket Owner | 桶所有者；管理员可以指定给组内用户 |
| Encryption | SSE-S3、SSE-KMS（需要 KMS 密钥）或 No |
| Versioning | 是否启用对象版本控制（`Enabled`） |
| Object Lock | 是否启用保留期/法律保留保护 |
| Public Access | 是否公开访问，非必要请保持关闭 |
| Lock Mode / Retention | 开启 Object Lock 后显示（COMPLIANCE 或 GOVERNANCE） |

编辑已有桶使用同一页面（`/buckets/edit/:id`）。可修改字段受桶当前状态限制，例如版本控制通常只能启用或暂停（Suspended），不能从已启用直接退回完全未启用。

## 3. 桶对象页面

![桶对象页面](../pics/console/03-bucket-objects_cn.jpg)

点击桶名进入对象页面。页面顶部的标签页共享同一个桶上下文：

- **Object List**：对象列表
- **Bucket ACL**
- **Notifications**
- **Lifecycle**
- **Bucket Logging**
- **Bucket Policy**

对象列表展示对象名、大小、校验和、加密状态/方式、写入时间、状态、创建时间及操作。点击 **Refresh** 刷新列表；对象较多时使用分页。桶启用版本控制后，可用 **View Delete Markers** 开关控制是否显示删除标记。

点击对象行的 **Download** 通过浏览器下载对象；点击 **Delete** 删除对象（遵守对象锁/法律保留规则）。

点击对象名会打开 **Object Information**（对象信息）弹窗：

![对象详情](../pics/console/03-object-detail_cn.jpg)

弹窗展示桶名/对象名、对象状态、策略类型、创建时间和对象标签，以及 **Fragments** 表格。展开 fragment 行可以查看每个 part 所在节点、磁盘、存储路径、大小、Checksum、创建时间、状态，以及 EC 策略下的 shard 编号。

> 浏览器页面的上传、删除按钮对具备桶写权限的非 `super_admin` 账号显示。`super_admin` 当前不会看到页面上传/删除按钮，可使用桶所有者或组管理员账号操作页面，或通过 S3 客户端/API 上传和删除对象。

## 4. 上传文件

![上传文件弹窗](../pics/console/03-object-upload-dialog_cn.jpg)

点击 **Upload File** 打开上传弹窗：

1. 将文件拖入虚线区域或点击选择文件。
2. 查看文件信息；可选添加最多 10 个标签（Key/Value）。
3. 点击 **Start Upload**，等待进度条完成。
4. 上传成功后对象出现在对象列表中；开启版本控制的桶会生成新版本。

批量或大文件上传建议使用 S3 API 或 SDK；浏览器上传适合交互式单文件操作。

## 5. Multipart 上传

![Multipart 上传列表](../pics/console/03-bucket-multipart_cn.jpg)

在对象页面点击 **Multipart Upload List**，或访问 `/buckets/:id/multipart-uploads`。

列表展示对象名、Upload ID、初始化时间、状态、加密、锁模式、过期时间及操作。未完成的 Multipart 上传会占用存储空间，直到被完成或中止；可以通过行操作完成或中止。点击 **Object List** 返回桶对象页面。

点击对象名（或操作列中的 **View Parts**）打开 **Multipart Upload Detail** 弹窗，可以查看该上传的 **Parts** 列表：

![Multipart Parts 列表](../pics/console/03-multipart-parts_cn.jpg)

Parts 表格展示已上传分块的编号、大小、Checksum、上传时间、状态，以及 **View Fragments** 操作（查看 fragment 分布和存储路径）。完成或中止上传前，可以在详情中核对这些分块信息。

## 6. 注意事项

- 在其他标签页修改桶设置后，刷新对象页面以重新加载对应设置。
- 非空桶不能直接删除，请先删除对象/版本，或通过生命周期与清理任务回收。
- 桶级访问由 ACL、Bucket Policy 和调用者的 IAM/用户权限共同决定，详见[桶设置](console-bucket-settings_cn.md)与 [IAM 与 STS](console-iam_cn.md)。

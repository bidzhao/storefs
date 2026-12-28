**[English](console-catalog-iceberg.md)**

# Catalog 搜索与 Iceberg

## 1. 前置条件

- **Catalog**：在 **System Config → Catalog** 配置 OpenSearch（以及可选的 Embedding），启用功能并确保对象已建立索引。只有功能启用后顶部才会显示 **Catalog** 菜单。
- **Iceberg**：在 **System Config → Iceberg** 启用功能；启用时会确保 warehouse 桶存在。只有启用后顶部才会显示 **Iceberg** 菜单。

## 2. Catalog 搜索

![Catalog 搜索](../pics/console/10-catalog-search_cn.jpg)

从顶部导航进入 **Catalog**（`/console/catalog`）。

1. 在搜索框输入查询词。
2. 点击 **Advanced Filters** 展开高级筛选：
   - Object Type：All / Text / Office / PDF / Binary
   - Tags
   - Prefix
   - Size Min / Size Max
3. 点击 **Search** 查询 Catalog 服务。

OpenSearch 不可达或尚未索引对象时，搜索会返回空结果/错误提示。有结果时，表格展示桶名、对象名、对象类型、大小、Content-Type、写入时间和评分。具备对象操作权限的用户可以通过操作按钮下载、删除或查看 fragment 分布。点击对象可以查看详情元数据和用户元数据。

## 3. Iceberg 概览

![Iceberg 概览](../pics/console/10-iceberg-overview_cn.jpg)

从顶部导航进入 **Iceberg**（`/console/iceberg`）。

- **Catalog 下拉框**：切换当前 Catalog；旁边显示当前 warehouse URI。
- **Create Catalog**：在可写桶/前缀上创建新 Catalog。
- **Delete Catalog**：软删除当前 Catalog；仍有 Namespace/Table 时会被拒绝。
- **Refresh**：重新加载 Catalog 和 Namespace。
- 统计卡片：Namespace 数、Table 数、总字节数、总文件数、删除文件字节/数量。
- **Namespaces** 表列出当前 Catalog 下的 Namespace、Table 数、删除文件字节/数量及 **Tables** 操作。

## 4. 创建 Catalog

![创建 Catalog 弹窗](../pics/console/10-iceberg-create-catalog_cn.jpg)

点击 **Create Catalog**，填写：

- **Catalog Name**：Catalog 标识。
- **Warehouse**：用户可写的 S3 URI（桶/前缀），例如 `s3://lakehouse/demo/`。

点击 **Confirm**。创建成功后可在 Catalog 下拉框中选择。删除前需要先清理其中的 Namespace 和 Table。

## 5. Namespace 与 Table

![Iceberg 表列表](../pics/console/10-iceberg-tables_cn.jpg)

在概览页点击某个 Namespace 行的 **Tables**，进入表列表。列表展示表名、格式版本、next row ID（v3）、大小、状态、Snapshot 数、最后更新时间和 metadata 位置。

- 点击 **Refresh** 重新加载。
- 点击表行或 **Schema** 操作进入表详情。
- 通过面包屑 **Iceberg / Tables** 返回 Catalog 概览。

## 6. 表详情

![Iceberg 表详情](../pics/console/10-iceberg-table-detail_cn.jpg)

表详情页（`/iceberg/namespaces/:ns/tables/:table?catalog=:catalog`）展示：

- **Table Metadata**：格式版本、last sequence number、next row ID、当前 Snapshot、默认 Spec ID、表 UUID、Location 和 Properties。
- **Schema**：字段 ID、名称、类型、Required、initial/write 默认值、Doc；identifier fields；partition specs 和 sort orders；Iceberg 原生加密密钥元数据（只读）。
- **Snapshots**：Snapshot 历史，包含操作、时间、Sequence、Schema、行数和删除统计（v2/v3）。
- **Commit History**：head generation、提交次数、提交状态、Writer 和 Commit ID。
- **Maintenance**：Expire Snapshots、Remove Orphan Files、Compact Metadata；每个操作都支持先 **Dry Run**，确认结果后再 **Execute**，执行破坏性维护前务必查看 Dry Run 结果。
- **Query**（如页面提供）：对表执行简单 SELECT，并应用行级删除。

可通过面包屑或左侧菜单返回概览。Iceberg 外部存储和原生加密元数据与 StoreFS 桶级 SSE 加密相互独立。

**[English](console-system-config.md)**

# 系统配置

**System Config** 仅 `super_admin` 可见。左侧菜单包含集群级服务配置。部分页面依赖外部服务（OpenSearch、Embedding 服务或 KMIP/KMS 服务）；控制台负责保存和展示配置，连接测试/健康状态用于确认外部依赖是否可用。

## 1. 生命周期扫描器配置

![生命周期扫描配置](../pics/console/09-lifecycle-config_cn.jpg)

进入 **System Config → Lifecycle**（`/system-config/lifecycle`），配置后台生命周期扫描器：

- **Enable Scanner**：生命周期总开关。
- **Scan Interval (minutes)**：扫描间隔（分钟）。
- 点击 **Save** 保存。

生命周期规则本身按桶配置（见[桶设置](console-bucket-settings_cn.md)）。这里的配置影响规则何时被执行，不代表保存后立即删除对象。

## 2. 对象自动回收配置

![清理配置](../pics/console/09-cleanup-config_cn.jpg)

进入 **System Config → 对象自动回收配置**（`/system-config/cleanup`），控制自动对象回收及软删桶回收服务：

| 字段 | 说明 |
|---|---|
| 对象自动回收周期 | 自动对象和软删桶回收的扫描周期（例如 `1h`） |
| Grace Period | stale/deleted/failure/interrupted 对象在物理回收前的保留时间（例如 `24h`） |
| Pending Timeout | 超过该时长仍处于 pending 的对象视为被放弃（例如 `48h`） |

点击 **Save** 保存。Pending Timeout 应大于大型慢速上传的耗时。该页面与任务中心的显式 per-node **存储清理任务（Storage Cleanup）** 不同，这里配置的是自动对象回收服务（Object GC）。

## 3. Catalog 配置

![Catalog 配置](../pics/console/09-catalog-config_cn.jpg)

进入 **System Config → Catalog**（`/system-config/catalog`），配置全文/向量搜索服务 Catalog：

- **Catalog Enabled**：开启/关闭 Catalog 功能，同时控制顶部 Catalog 菜单是否显示。
- **OpenSearch**：endpoint（如 `http://127.0.0.1:9200`）、用户名、密码、对象索引名、实体索引名。
- **Embedding (Optional)**：是否启用向量化，以及 API Base URL、API Key、模型、维度。
- **Actions**：**Save**、**Test OpenSearch Connection**，启用 Embedding 后还有 **Test Embedding Connection**。

Catalog 搜索需要可访问的 OpenSearch 服务和索引；只保存配置不会创建索引或回填对象。建议使用测试按钮确认连通性。

## 4. Iceberg 配置

![Iceberg 配置](../pics/console/09-iceberg-config_cn.jpg)

进入 **System Config → Iceberg**（`/system-config/iceberg`），配置 Iceberg 湖仓功能：

| 字段 | 说明 |
|---|---|
| Enabled | 启用 Iceberg；保存为启用时同时确保 warehouse 桶存在（不存在会自动创建） |
| Warehouse Bucket | 默认 warehouse 桶，例如 `lakehouse`；留空回退为 `lakehouse` |
| Default Namespace | 默认命名空间名称 |
| Idempotency Retention Days | 幂等记录保留天数 |
| Orphan Grace Period Hours | 孤儿文件维护保护期（小时） |
| Scan Plan Retention Hours | 临时扫描计划保留时长（小时，0 表示不保留/立即清理） |

点击 **Save**。启用后顶部会出现 **Iceberg** 菜单。Catalog、Namespace 和 Table 的管理见 [Catalog 搜索与 Iceberg](console-catalog-iceberg_cn.md)。

## 5. 桶日志全局配置

![桶日志全局配置](../pics/console/09-bucket-logging-config_cn.jpg)

进入 **System Config → Bucket Logging**（`/system-config/bucket-logging`），配置全局 S3 访问日志默认参数：

- **Enable S3 Access Logging**：总开关。
- **Logging Bucket**：接收访问日志的目标桶（需满足目标桶要求，通常要求未加密）。
- **Target Prefix**：日志桶内的 Key 前缀。
- 点击 **Save** 保存。

单个源桶的日志投递在桶页面的 **Bucket Logging** 标签页配置。日志投递为 best-effort，不会阻塞正常请求。

## 6. KMS 配置

![KMS 配置列表](../pics/console/09-kms-configs_cn.jpg)

进入 **System Config → KMS → KMS Configs**（`/system-config/kms/configs`）。列表展示配置名、描述、Provider、Endpoint、创建时间，以及 **Test Connection**、**Edit**、**Delete** 操作。

点击 **Add Config** 创建 KMS 连接：

- 选择 Provider（例如 KMIP），填写 endpoint（KMIP 为 `host:port`）、用户名/密码、可选的客户端证书/私钥/CA、超时、健康检查间隔和降级读取选项。
- 即使外部 KMS 暂不可达也可以保存配置，使用 **Test Connection** 验证连通性并查看结果弹窗。
- 仍被桶或密钥引用的配置不能随意删除。

SSE-KMS 桶和密钥依赖 KMS。KMS 不可用时，SSE-KMS 请求会明确失败，不会静默降级为明文。

## 7. KMS 密钥

![KMS 密钥列表](../pics/console/09-kms-keys_cn.jpg)

进入 **System Config → KMS → KMS Keys**（`/system-config/kms/keys`）。列表展示 Key ID、别名、所属组、状态、Provider、创建时间和操作。

- **Show Retired / Hide Retired**（super_admin）可显示已退休密钥及退休时间。
- **Create Key** 使用可用的 KMS 配置创建密钥，需要外部 KMS 可达。
- **Rotate** 创建新密钥版本并重新包装桶密钥（并非所有 Provider 都支持）。
- **Delete** 在确认后删除不再需要的密钥。

常见状态包括 enabled、disabled、retired。使用 SSE-KMS 桶时请保证至少有一个健康的 KMS 配置。

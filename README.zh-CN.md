# dbfox

查结构、转 SQL、稳迁移的本地多数据库工作台。

[English](README.md) · [官网](https://richardgvin.github.io/dbfox-site/) · [下载](https://github.com/richardgvin/dbfox/releases) · [安装说明](docs/installation.md)

![dbfox 三栏工作台](https://richardgvin.github.io/dbfox-site/assets/workspace-zh.png)

dbfox 完全运行在你的本机，无需云账号。一次接入 15 种数据库，在同一目录栏中浏览对象、
在 SQL 预览与确认下编辑表结构和数据行、离线转换 SQL 方言并对照列血缘，以及在跨库迁移前
完成只读预检。

## 核心能力

- **15 种数据库**：统一浏览目录，在支持的引擎上执行 SQL，或使用 MongoDB、Redis 与 Elasticsearch
  原生工作台。编辑、迁移及助手访问能力因引擎而异。
- **安全查询与可审阅变更**：单条查询按页流式读取，翻页与导出 CSV 不重复执行 SQL；草稿阶段提供
  离线语法诊断；结构变更、表复制及 `DELETE`、无 `WHERE` 的 `UPDATE` 等高风险写入均先预览 SQL
  并经服务端强制确认。
- **离线 SQL 转换与列血缘**：基于本地 Rust 解析器支持 12 种 SQL 方言互转，并排对比代码差异，
  逐列追踪跨 CTE、子查询、JOIN 与 UNION 的字段血缘。
- **先预检再迁移**：迁移前先执行只读预检，按 L1 无损、L2 有损、L3 不可映射分级呈现类型与约束风险，
  由你明确决策后再执行，完成后逐表校验目标行数。
- **15 个只读 MCP 工具**：AI 助手可复用本机已保存的连接进行只读探索、查询与迁移规划，支持按连接
  控制 AI 访问权限；数据库凭据留在本地，不暴露任何写入或迁移执行接口。

### 0.2.9 工作台

- Windows 无边框集成标题栏与窗口三键；Web 端不显示原生控制。侧栏在对象和已保存查询间切换。
- 表格可选列类型、范围明确的值查看、失败筛选隔离、分组表菜单和基于元数据的 INSERT 模板。
- MongoDB 集合预览组合筛选、原生只读聚合、排序/投影及分页，支持 Collation、Hint、allowDiskUse 和 JSON 阶段编辑，仍拒绝写入与流式阶段。

### 数据库支持范围

工作台、MCP 查询和数据迁移的范围不同。MCP 查询指 `query`、`count_rows` 和
`preview_table` 三个只读工具，不代表所有目录工具。迁移须满足源库与目标库组合要求并通过预检。
57 个 SQL 迁移方向已有历史实库记录，不代表每次发布均重跑 15 种引擎。

| 引擎 | 工作台与使用条件 | MCP 查询 | 数据迁移 |
| --- | --- | --- | --- |
| PostgreSQL、MySQL、MariaDB、SQL Server、DuckDB | 目录与 SQL | 支持 | 实库已测，视组合而定 |
| SQLite | 本地文件的目录与 SQL | 支持 | 实库已测，视组合而定 |
| ClickHouse | 目录与 SQL | 不支持 | 实库已测，视组合而定 |
| Oracle、IBM Db2 | 目录与 SQL；分别需要另装 Oracle Instant Client、64 位 IBM ODBC 驱动 | 不支持 | 仅与 PostgreSQL、MySQL 双向互迁 |
| DuckLake | 目录浏览与查询，仅实测本地目录和文件 | 支持 | 不支持 |
| Amazon Redshift | 仅在本地模拟 PostgreSQL 协议，未验收真实云集群 | 未经云端验证 | 未经云端验证 |
| Snowflake | SQL API 仅使用 fakesnow 模拟，未验收真实云账号 | 不支持 | 不支持 |
| MongoDB、Redis、Elasticsearch | 原生工作台；Elasticsearch 的 SQL 与搜索只读 | 不支持 | 不支持标准 SQL 迁移 |

- 只读 ER 图展示单个 Schema 内已声明的外键，不推断关联、不修改结构。支持 PostgreSQL、MySQL、
  MariaDB、SQL Server、SQLite、DuckDB、Oracle 和 Db2。
- PostgreSQL 和 MySQL 支持单跳 SSH 或有序 ProxyJump 多跳，每一跳可用密码、私钥或 SSH Agent 并校验 SHA-256 主机指纹；SSH 不替代数据库 TLS。
- 自 v0.2.8 起，PostgreSQL、MySQL、SQLite 单表可预检后迁移至 MongoDB 集合，不支持反向或多表迁移，不属于标准 SQL 迁移矩阵。
- 对已保存且获 MCP 授权的 DuckLake 连接，助手可以浏览目录，每次只可执行一条通过校验的只读查询。
  不可执行工作台脚本或写操作；DuckLake 也不能作为迁移源或目标。

独立运行包内含 `dbfox-cli`。`format`、`validate`、`transpile` 和 `analyze` 离线运行，
不执行 SQL；血缘分析仅支持单条 PostgreSQL SELECT。PostgreSQL 的 `export --all --schema <名称>`
只导出当前角色可见的 DDL，不导出数据；上限为 256 个对象、4 MiB 输出。结果按目录顺序排列，不是恢复脚本。

**连接隐私。** 本地连接 API 需要会话令牌。`GET /api/connections` 不返回 `password`、`uri`、原始 TLS 配置或 SSH 隧道详情；
`has_password`、`has_uri`、`has_uri_credentials` 和 `credential_corrupted` 表示凭据保存或读取状态，
不代表登录成功。主机名、用户名和数据库名仍可能敏感，请勿公开登录链接或未经脱敏的诊断信息。

<details>
<summary>更多截图：表 DDL 视图、SQL 差异对比与迁移预检计划</summary>

![对象标签中的表 DDL 视图](https://richardgvin.github.io/dbfox-site/assets/ddl-zh.png)

![SQL 转换并排差异对比](https://richardgvin.github.io/dbfox-site/assets/convert-diff-zh.png)

![带 L1/L2/L3 风险分级的迁移预检计划](https://richardgvin.github.io/dbfox-site/assets/migrate-plan-zh.png)

</details>

## 安装

从 [Releases](https://github.com/richardgvin/dbfox/releases) 或
[官网下载页](https://richardgvin.github.io/dbfox-site/#install) 下载最新版本。

- **Windows x64**：原生桌面 MSI 安装包，或包含服务端、CLI 与网页工作台的独立运行包 ZIP。
- **Docker**：Linux amd64 的 server/web 镜像及固定版本的 Compose ZIP。
- **MCP**：单独下载 Windows x64 包，内含 `dbfox-mcp.exe`。
- 暂不提供 macOS、Linux 桌面版和 ARM64 安装包。

当前 Windows 程序**未签名**，系统可能提示未知发布者或 SmartScreen 警告。请用发行版 Assets
列表中对应文件的摘要核对 SHA-256，并遵守所在组织的安装策略。桌面安装包内置
`dbfox mcp`，默认关闭，不会安装独立 MCP 包或替你配置 AI 客户端。

使用 Docker 时，下载并解压对应版本的 Compose ZIP：

```sh
cp .env.example .env
docker compose pull
docker compose up -d --wait
```

请从 `docker compose logs server` 打开最新登录链接（默认站点
`http://127.0.0.1:8080`），不要分享该链接。发行包已固定镜像版本和摘要。
升级前请完整备份数据目录，并保留原密钥及其访问权限。

## 使用文档

- [Windows 安装与独立运行](docs/installation.md)
- [Docker、存储与外部驱动](docs/docker.md)
- [MCP 配置与权限](docs/mcp.md)
- [备份、升级与恢复](docs/upgrade.md)

## 反馈与更新

安装问题、缺陷及功能请求请提交到 [Issues](https://github.com/richardgvin/dbfox/issues)。
发送日志前，请脱敏连接串、主机名、用户名、密码及业务数据。安全问题请使用
[SECURITY.md](SECURITY.md) 中的私密渠道。

[在 GitHub 上 Star](https://github.com/richardgvin/dbfox)。订阅版本通知，请选择本仓库的
**Watch → Custom → Releases**。下载不要求 Star，也不要求登录 GitHub。

## 许可

dbfox 二进制沿用 [MIT](LICENSE)，允许再分发和修改。本仓库保存使用文档与部署配置，
不包含产品源码或构建历史。各发行版的依赖许可见[第三方声明](THIRD_PARTY_NOTICES.md)。

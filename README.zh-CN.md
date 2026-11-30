# dbfox

查结构、转 SQL、稳迁移的本地多数据库工作台。

[English](README.md) · [官网](https://richardgvin.github.io/dbfox-site/) · [下载](https://github.com/richardgvin/dbfox/releases) · [安装说明](docs/installation.md)

![dbfox 三栏工作台](https://richardgvin.github.io/dbfox-site/assets/workspace-zh.png)

dbfox 完全运行在你的本机，无需云账号。一次接入 15 种数据库，在同一目录栏中浏览对象、
在 SQL 预览与确认下编辑表结构和数据行、离线转换 SQL 方言并对照列血缘，以及在跨库迁移前
完成只读预检。

## 核心能力

- **15 种数据库，边界清晰**：支持 12 种 SQL 数据库（PostgreSQL、MySQL、MariaDB、SQL Server、
  Oracle、Snowflake、Amazon Redshift、ClickHouse、SQLite、DuckDB、DuckLake、Db2）的目录浏览、
  表结构与数据行编辑、已保存查询及分页 SQL 执行；提供 MongoDB、Redis 与 Elasticsearch 原生工作台
  （Elasticsearch 支持只读 SQL、搜索及索引/文档管理）。各引擎支持范围详见官网
  [能力矩阵](https://richardgvin.github.io/dbfox-site/#databases)。
- **安全查询与可审阅变更**：单条查询按页流式读取，翻页与导出 CSV 不重复执行 SQL；草稿阶段提供
  离线语法诊断；结构变更、表复制及 `DELETE`、无 `WHERE` 的 `UPDATE` 等高风险写入均先预览 SQL
  并经服务端强制确认。
- **离线 SQL 转换与列血缘**：基于本地 Rust 解析器支持 10 种主流 SQL 方言互转，并排对比代码差异，
  逐列追踪跨 CTE、子查询、JOIN 与 UNION 的字段血缘。
- **先预检再迁移**：迁移前先执行只读预检，按 L1 无损、L2 有损、L3 不可映射分级呈现类型与约束风险，
  由你明确决策后再执行，完成后逐表校验目标行数。
- **15 个只读 MCP 工具**：AI 助手可复用本机已保存的连接进行只读探索、查询与迁移规划，支持按连接
  控制 AI 访问权限；数据库凭据留在本地，不暴露任何写入或迁移执行接口。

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
列表中对应文件的摘要核对 SHA-256，并遵守所在组织的安装策略。安装 MSI 不会安装或配置独立 MCP 包。

使用 Docker 时，下载并解压对应版本的 Compose ZIP：

```sh
cp .env.example .env
docker compose pull
docker compose up -d --wait
```

访问 `http://127.0.0.1:8080`。仓库中的模板需要填写发行版的版本和 digest，下载包已自动填入。
升级前必须备份数据目录及 `secret.key`。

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

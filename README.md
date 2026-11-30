# dbfox

A local-first database workspace for schemas, SQL conversion and reviewed migrations.

[中文](README.zh-CN.md) · [Website](https://richardgvin.github.io/dbfox-site/en/) · [Downloads](https://github.com/richardgvin/dbfox/releases) · [Installation](docs/installation.md)

![dbfox three-column workspace](https://richardgvin.github.io/dbfox-site/assets/workspace-en.png)

dbfox runs locally on your machine with no cloud account required. Connect to 15
databases in one catalog sidebar to browse schemas, edit tables and rows with
SQL preview and confirmation, translate SQL dialects offline with diffs and
column lineage, and review read-only migration preflights before writing data.

## Highlights

- **15 databases, clear capability boundaries**: Catalog browsing, reviewed
  schema and row editing, saved queries, and paged SQL execution across 12 SQL
  engines (PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, Snowflake, Amazon
  Redshift, ClickHouse, SQLite, DuckDB, DuckLake, and Db2), plus native
  workbenches for MongoDB, Redis, and Elasticsearch (read-only SQL, searches,
  and index/document management). See the
  [capability matrix](https://richardgvin.github.io/dbfox-site/en/#databases) on
  the website for per-engine coverage.
- **Safer queries and schema edits**: Stream single queries page by page without
  re-running SQL, catch draft syntax issues inline, and review generated SQL
  with server-enforced confirmation before schema changes, table copies, or
  destructive statements.
- **Offline SQL conversion & lineage**: Translate SQL across 10 dialects using a
  local Rust parser with side-by-side diffs and column-level lineage through
  CTEs, subqueries, JOINs, and UNIONs.
- **Reviewed migrations**: Run a read-only preflight that grades every column
  mapping as L1 lossless, L2 lossy, or L3 unmappable, then verify target row
  counts after execution.
- **15 read-only MCP tools**: Connect AI assistants to saved local connections
  with per-connection agent access controls; credentials stay local and no write
  or migration-execution tools are exposed.

<details>
<summary>More screenshots: Table DDL, SQL conversion diff, and migration preflight</summary>

![Table DDL in object tab](https://richardgvin.github.io/dbfox-site/assets/ddl-en.png)

![SQL conversion side-by-side diff](https://richardgvin.github.io/dbfox-site/assets/convert-diff-en.png)

![Migration preflight plan with L1/L2/L3 risk levels](https://richardgvin.github.io/dbfox-site/assets/migrate-plan-en.png)

</details>

## Installation

Download the latest version from
[Releases](https://github.com/richardgvin/dbfox/releases) or the
[download page](https://richardgvin.github.io/dbfox-site/en/#install).

- **Windows x64**: Native desktop MSI installer, or a standalone ZIP with the
  server, CLI and web UI.
- **Docker**: Linux amd64 server and web images, with a versioned Compose ZIP.
- **MCP**: A separate Windows x64 ZIP containing `dbfox-mcp.exe`.
- macOS, Linux desktop and ARM64 packages are not yet available.

Windows packages are currently **unsigned**. Windows may show an
unknown-publisher or SmartScreen warning. Verify the file's SHA-256 against the
digest in the release's Assets list and follow your organization's installation
policy. Installing the MSI does not install or configure the separate MCP
package.

For Docker, download and extract the release's Compose ZIP:

```sh
cp .env.example .env
docker compose pull
docker compose up -d --wait
```

Open `http://127.0.0.1:8080`. The template in this repository requires the
version and digests from a release; the downloadable ZIP supplies them. Back up
your data directory and `secret.key` before upgrading.

## User documentation

- [Windows installation and standalone use](docs/installation.md)
- [Docker, storage and external drivers](docs/docker.md)
- [MCP setup and permissions](docs/mcp.md)
- [Backup, upgrade and recovery](docs/upgrade.md)

## Feedback and updates

Use [Issues](https://github.com/richardgvin/dbfox/issues) for installation
questions, bugs and feature requests. Remove connection strings, hostnames,
usernames, passwords and private data before sharing diagnostics. Report
vulnerabilities privately using [SECURITY.md](SECURITY.md).

[Star dbfox on GitHub](https://github.com/richardgvin/dbfox). To receive release
notifications, use **Watch → Custom → Releases** on this repository. Downloads
do not require a Star or a GitHub account.

## License

dbfox binaries are distributed under [MIT](LICENSE). This repository contains
user documentation and deployment configuration, not the product's source code
or build history. [Third-party notices](THIRD_PARTY_NOTICES.md) describe where
to find each release's dependency licenses.

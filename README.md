# dbfox

A local-first database workspace for schemas, SQL conversion and reviewed migrations.

[中文](README.zh-CN.md) · [Website](https://richardgvin.github.io/dbfox-site/en/) · [Downloads](https://github.com/richardgvin/dbfox/releases) · [Installation](docs/installation.md)

![dbfox three-column workspace](https://richardgvin.github.io/dbfox-site/assets/workspace-en.png)

dbfox runs locally on your machine with no cloud account required. Connect to 15
databases in one catalog sidebar to browse schemas, edit tables and rows with
SQL preview and confirmation, translate SQL dialects offline with diffs and
column lineage, and review read-only migration preflights before writing data.

## Highlights

- **15 database engines**: Browse a shared catalog, run SQL where supported
  and use dedicated workbenches for MongoDB, Redis and Elasticsearch.
  Editing, migration and assistant access vary by engine.
- **Safer queries and schema edits**: Stream single queries page by page without
  re-running SQL, catch draft syntax issues inline, and review generated SQL
  with server-enforced confirmation before schema changes, table copies, or
  destructive statements.
- **Offline SQL conversion & lineage**: Translate SQL across 12 dialects using a
  local Rust parser with side-by-side diffs and column-level lineage through
  CTEs, subqueries, JOINs, and UNIONs.
- **Reviewed migrations**: Run a read-only preflight that grades every column
  mapping as L1 lossless, L2 lossy, or L3 unmappable, then verify target row
  counts after execution.
- **15 read-only MCP tools**: Connect AI assistants to saved local connections
  with per-connection agent access controls; credentials stay local and no write
  or migration-execution tools are exposed.

### 0.2.9 workbench

- Windows desktop integrates the title bar and native window controls, while the
  Web interface remains free of native buttons. Switch the sidebar between
  objects and saved queries.
- Table grids provide optional column types, scoped value inspection, safer
  filters, grouped table actions and metadata-aware INSERT templates.
- MongoDB collection previews compose filters, native read-only aggregation,
  sort/projection and pagination. Collation, Hint, allowDiskUse and JSON stage
  editing are supported; write and streaming stages remain blocked.

### Database support

The table separates workbench access from MCP queries and data migration.
“Query” covers the read-only MCP tools `query`, `count_rows` and `preview_table`,
not every catalog tool. Migration requires a supported source/target pair and a
successful preflight. The 57 live-tested directed SQL pairs are historical
evidence, not a full rerun of all 15 engines for every release.

| Engine | Workbench and requirements | MCP query | Migration |
| --- | --- | --- | --- |
| PostgreSQL, MySQL, MariaDB, SQL Server, DuckDB | Catalog and SQL | Yes | Live-tested by pair |
| SQLite | Catalog and SQL on a local file | Yes | Live-tested by pair |
| ClickHouse | Catalog and SQL | No | Live-tested by pair |
| Oracle, IBM Db2 | Catalog and SQL. Install Oracle Instant Client or the 64-bit IBM ODBC driver separately. | No | Both directions with PostgreSQL and MySQL only |
| DuckLake | Browse and query a catalog. Only local catalog and file tests. | Yes | No |
| Amazon Redshift | SQL via a local PostgreSQL protocol test harness, not a live cloud cluster | Not cloud-verified | Not cloud-verified |
| Snowflake | SQL API tested with fakesnow only, not a live account | No | No |
| MongoDB, Redis, Elasticsearch | Native workbenches. Elasticsearch SQL and search are read-only. | No | No standard SQL migration |

- The read-only ER diagram shows declared foreign keys, not inferred joins, in
  one schema on PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, DuckDB, Oracle
  and Db2. It does not edit the schema.
- PostgreSQL and MySQL support single-hop SSH or ordered ProxyJump chains with
  password, private key, or SSH agent authentication per hop. Verify each
  SHA-256 host fingerprint. SSH does not replace database TLS.
- Since v0.2.8, PostgreSQL, MySQL and SQLite single tables can migrate to one
  MongoDB collection after preflight. No reverse or multi-table migration.
- For a saved DuckLake connection allowed by MCP policy, the assistant can
  browse the catalog and submit one validated read-only query at a time. It
  cannot run workbench scripts, write data or migrate to or from DuckLake.

The standalone ZIP includes `dbfox-cli`. Its `format`, `validate`, `transpile`
and `analyze` commands run offline without executing SQL. Analysis covers a
single PostgreSQL SELECT. PostgreSQL `export --all --schema <name>` reads DDL
visible to the current role, not data. The limit is 256 objects or 4 MiB of
output. Catalog order is not a restore plan.

**Connection privacy.** The local API requires a session token for connection
requests. `GET /api/connections` omits `password`, `uri`, raw TLS configuration and SSH tunnel details; `has_password`,
`has_uri`, `has_uri_credentials` and `credential_corrupted` report stored state,
not successful authentication. Hosts, usernames and database names can still
be sensitive. Keep login links and diagnostics private.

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
policy. The desktop MSI bundles `dbfox mcp`, off by default.
It does not install the standalone MCP ZIP or configure an AI client.

For Docker, download and extract the release's Compose ZIP:

```sh
cp .env.example .env
docker compose pull
docker compose up -d --wait
```

Open the latest login link from `docker compose logs server`
(default site: `http://127.0.0.1:8080`). Do not share that link. The release
ZIP supplies the image versions and digests. Before upgrading, back up the
entire data directory and preserve access to the matching key.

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

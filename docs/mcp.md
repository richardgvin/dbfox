# MCP setup

## Desktop or standalone

In the 0.2.3 desktop candidate, open **Tools → Connect an AI assistant (MCP)**
or search for MCP with **Ctrl+K**. Desktop MCP starts off. Enable it, grant
read access to individual saved connections and copy the configuration for
your host. The host starts the bundled `dbfox mcp` command over stdio. You
do not need the standalone ZIP for this path. Enabling MCP does not configure
the host or confirm it has connected.

Disabling agent access for a saved connection revokes its desktop grant.
Changing it back to read-only does not restore that grant. The standalone
`dbfox-mcp` and `dbfox-cli mcp` commands follow the saved connection's
access policy independently of the desktop switch.

## Standalone ZIP

Download the Windows x64 MCP ZIP from the same
[release](https://github.com/richardgvin/dbfox/releases) as your application.
Compare its SHA-256 with the digest in the release's Assets list, extract
the archive, and locate `dbfox-mcp.exe`. You do not need
Rust or `cargo build`. The MSI and standalone web server do not configure an
AI client's MCP connection automatically.

Configure a client that supports stdio MCP servers. Replace the paths below
with absolute paths on your computer:

```json
{
  "mcpServers": {
    "dbfox": {
      "command": "C:\\Tools\\dbfox-mcp\\dbfox-mcp.exe",
      "args": [],
      "env": {
        "DBFOX_DATA_DIR": "C:\\Users\\YOUR_USER\\AppData\\Local\\dbfox"
      }
    }
  }
}
```

If the desktop app uses the default data directory under the same Windows
account, `env` can be omitted. If it uses `DBFOX_DATA_DIR`, the MCP process
must use that same directory. Do not put keys, passwords
or database URLs in client configuration or command-line arguments.

Save a database connection in dbfox and review its agent-access setting.
Connections hidden from agents are not listed. Read-only connections expose
metadata and permitted read queries; tools can generate SQL or migration
proposals but do not execute writes. Database grants remain an independent
boundary: use a least-privilege database account.

## Read-only boundaries

The 0.2.3 candidate's `query`, `preview_table` and `count_rows` tools reject
Snowflake, ClickHouse, Oracle, Db2, MongoDB, Redis and Elasticsearch.
Catalog access does not imply SQL query access. For authorized, saved
DuckLake connections, MCP supports catalog browsing and one validated
read-only query at a time. No workbench scripts, writes or migrations to or
from DuckLake are available through MCP. Use a least-privilege account;
data and metadata returned to an assistant are visible to its host.

## Verify the connection

Restart or reconnect the client's MCP server, confirm that `list_connections`
shows the expected connection, and run a harmless metadata/read operation
against a synthetic or otherwise appropriate database. An empty connection
list can mean a different data directory or disabled agent access.

The process uses standard input/output for the protocol and standard error
for diagnostics. Do not wrap it in a script that prints banners to stdout.
Do not publish data-directory contents or unredacted query results when
reporting problems.

# Windows installation

Get the Windows x64 MSI, standalone ZIP or MCP ZIP from
[Releases](https://github.com/richardgvin/dbfox/releases). Windows packages are
currently unsigned. Windows may show an unknown-publisher or SmartScreen
warning; do not disable system protections to make an unverified file run.

Compare the full SHA-256 digest shown next to the file in the release's
Assets list with the digest calculated locally:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\downloaded-file.msi
```

The filename, version and full checksum must match. GitHub's automatic source
ZIP/tar.gz contains this documentation repository, not the application.

## MSI

Run the MSI, select the installation directory and complete the installation.
It installs for all users and requires administrator permission. Launch dbfox
from its shortcut. The Windows WebView2 runtime is required; the installer
includes its bootstrapper, which can require internet access.

For the 0.2.3 candidate the MSI upgrade baseline is 0.2.2. Use the existing
installation directory and [back up the entire data directory and key](https://github.com/richardgvin/dbfox/blob/main/docs/upgrade.md)
before upgrading. Close every application sharing those files. Uninstalling
the app is not a backup. Do not point older software at migrated data.

## Standalone ZIP

Extract the entire archive to a writable directory, keeping `web/` next to
`dbfox-server.exe`. In PowerShell, from the extracted directory:

```powershell
.\dbfox-server.exe
```

For the 0.2.3 candidate, open the login link printed by the server (default
address `http://127.0.0.1:7788`). Do not share that link or token. Keep the
server running while using the web UI. Run `.\dbfox-cli.exe --help` for the
included CLI. Neither program requires the desktop application.

The default data directory is `%LOCALAPPDATA%\dbfox`. `DBFOX_DATA_DIR`
overrides it for the server, desktop and MCP process. Preserve the directory
and access to the original user's key. A separate backup of `dbfox.db` alone
cannot recover credentials.

For Oracle or Db2, install the vendor's compatible client/ODBC driver
separately. See [driver requirements](https://github.com/richardgvin/dbfox/blob/main/docs/docker.md#external-drivers).

## MCP

The 0.2.3 desktop candidate includes an optional `dbfox mcp` command. The
standalone MCP server is a separate download. Neither configures an AI client. Follow the [MCP instructions](https://github.com/richardgvin/dbfox/blob/main/docs/mcp.md).

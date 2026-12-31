# Backup, upgrade and recovery

Stop all processes sharing the data directory. Back it up in full, including
`dbfox.db`, its SQLite sidecars, key files (including any `secret.key`) and
provider metadata. Back up external SQLite/DuckDB files separately. Keep
backups outside the directory or volume being upgraded. If you supplied
`DBFOX_MASTER_KEY`, preserve that exact value separately and securely.
The database alone is not enough to recover saved credentials.

## v0.2.8 to v0.2.9

Close every DBFox process sharing the directory, save a complete copy of the
data and matching key, and upgrade the desktop, server, CLI and MCP together.
Use the v0.2.8 installer and pre-upgrade backup if rollback is necessary.
Never run an older schema-v4 client against a migrated schema-v5 directory.

## Earlier protected-key migration (v0.2.2 to v0.2.3)

Upgrade the desktop, server, CLI and MCP programs sharing a directory together.
When no explicit master key is configured, the new version can migrate a
legacy `secret.key` to protected storage without changing the credential
ciphertext. Windows uses the current user's DPAPI and `secret.key.dpapi`.
A directory copy alone does not transfer access to another Windows user.
A headless container without Secret Service can retain a local `secret.key`.

If migration is interrupted, preserve both the original backup and the
interrupted directory. Retry the new version under the same user with the
same key and directory so it can finish cleanup. If it reports conflicting
keys or a locked provider, restore access to the original key. Do not
delete `key-provider.json` or generate a replacement key. To roll back to
0.2.2, use the old software with a separate copy of the pre-upgrade backup
and its original key, not the migrated directory.

If a profile reports `credential_corrupted`, check for a changed
`DBFOX_MASTER_KEY` first. Restore the original key and restart before
overwriting credentials. A blank password edit preserves the saved value.
If a credential still cannot be read, re-enter it. For a MongoDB URI or
remote DuckLake catalog, replace the entire URI or catalog string; a password
alone cannot repair it. Test with a permitted read before resuming work.

## Windows

Close dbfox and stop standalone/MCP processes using the same directory.
Copy `%LOCALAPPDATA%\dbfox` (or the directory set by `DBFOX_DATA_DIR`) to a
dated backup location. Then run the new MSI or extract a new standalone/MCP
ZIP in a separate program directory. Start the new version and check saved
connections. The installation directory is not the data directory.

## Docker

First record the existing project and volume names, image digests and
configuration. In its Compose directory, stop the server and web services
before copying the application data:

```sh
docker compose stop web server
backup_dir="$PWD/dbfox-backup-$(date +%Y%m%d-%H%M%S)"
mkdir "$backup_dir"
docker compose cp server:/data/. "$backup_dir/"
test -s "$backup_dir/dbfox.db"
# For the default file-backed container only:
test -s "$backup_dir/secret.key"
```

If you supplied an external master key, verify its separate backup instead of
the final file check. Keep this backup and the old Compose files together. Secure them as database
credentials. Download the new release's Compose ZIP, preserve the original
project/volume and port settings, then run:

```sh
docker compose pull
docker compose up -d --wait
docker compose ps
```

Confirm the existing connection list and one permitted database operation.
Recreating containers must keep the same volume and key. Do not use
`docker compose down --volumes` as part of upgrading.

## Recovery

If startup or data compatibility fails, stop the new server and preserve its
data for diagnosis. Restore a *copy* of the pre-upgrade data and matching key
to a dedicated recovery directory or volume, then run the old pinned images
against that copy. Verify the connection list and credential decryption
before redirecting the original deployment. Do not overwrite the only copy
of either the backup or the upgraded data.

Changing an image tag back does not undo database migrations. Image rollback
and data recovery are separate operations. If the website's recommendation
is withdrawn, choose the documented replacement release; never replace
files inside an immutable published release.

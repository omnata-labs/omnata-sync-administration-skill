# SFTP

| | |
|---|---|
| Plugin FQN | `OMNATA__SFTP` |
| Page | `sftp.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: `SFTP Private Key only` (secret field `ftp_private_key`) and `SFTP Password only` (secret field `ftp_password`). Both take `sftp_hostname`, `sftp_port`, `ftp_username` and optional `file_location`.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `sync_mode` (required): `multi_file` or `multi_file_consolidated`.
- `parent_folder_path` (required): folder to read.
- `filename_pattern` (optional): regex on file names.
- `primary_key_columns` (optional, `multi_file` only).
- `header_row` (optional, default `1`).

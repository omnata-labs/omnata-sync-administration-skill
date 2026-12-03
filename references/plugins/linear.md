# Linear

| | |
|---|---|
| Plugin FQN | `OMNATA__LINEAR` |
| Page | `linear.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `OAuth` (recommended, authorization code, scopes `read` and `write`; records are written as the authorizing user) and `OAuth Client Credentials` (field `client_id`, secret field `client_secret`; records are written as the application).
- **Before you start**: create a Linear OAuth application under Settings > API > OAuth applications. Client Credentials needs the client credentials grant enabled on it.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: discovered from the Linear API schema. Archived records are included. The `files` stream stores the content of uploaded files in the stream's stage, named by record id.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `linear_object` (required): `issues` or `comments`.
- `default_team` (optional): the team ID used when creating issues that have no mapped Team ID.

**Field mappings**: `field_mapping_selector`. Update needs the Linear `id` mapped. Creating an issue fails without a Team ID mapping or `default_team`.

**Before running**: outbound syncs create and change issues and comments in Linear. On Update, a NULL value clears that field in Linear. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- `default_team` comes from a dynamic dropdown. Copy it from a sync created in the UI.

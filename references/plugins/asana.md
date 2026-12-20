# Asana

| | |
|---|---|
| Plugin FQN | `OMNATA__ASANA` |
| Page | `asana.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: `OAuth` and `Personal Access Token` (secret field `pat`). Both take an optional `workspace` (name or gid), needed only when the user can access more than one workspace.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `asana_object` (required): `tasks` or `comments`.
- `default_project` (optional): project gid for new tasks with no mapped project.

**Field mappings**: `field_mapping_selector`.

**Before running**: outbound syncs create and change tasks and comments in Asana. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

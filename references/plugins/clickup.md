# ClickUp

| | |
|---|---|
| Plugin FQN | `OMNATA__CLICKUP` |
| Page | `clickup.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: `OAuth` and `Personal API Token` (secret field `api_token`). Both take an optional `workspace` (name or ID), needed only when the user can access more than one workspace.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `time_entry_history_days` (optional): how many days back the `time_entries` stream reads on a full refresh.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `clickup_object` (required): `tasks` or `comments`.
- `default_list` (optional): list ID for new tasks with no mapped list.

**Field mappings**: `field_mapping_selector`.

**Before running**: outbound syncs create and change tasks and comments in ClickUp. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

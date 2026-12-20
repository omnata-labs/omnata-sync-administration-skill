# Basecamp

| | |
|---|---|
| Plugin FQN | `OMNATA__BASECAMP` |
| Page | `basecamp.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: `OAuth` and `Personal Access Token` (secret field `pat`). Both take an optional `account` (name or the numeric ID in the Basecamp URL), needed only when the user can access more than one account.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `basecamp_object` (required): `todos`, `messages` or `comments`.
- `default_parent` (optional): to-do list or message board ID for new records with no mapped parent.

**Field mappings**: `field_mapping_selector`. Updates and deletes need the Basecamp `id` mapped.

**Before running**: outbound syncs create and change to-dos, messages and comments in Basecamp. Mirror also deletes records (moves them to the Basecamp trash). Show the user which strategy the sync uses and confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

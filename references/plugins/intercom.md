# Intercom

| | |
|---|---|
| Plugin FQN | `OMNATA__INTERCOM` |
| Page | `intercom.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `Access Token`, with field `region` (`us`, `eu` or `au`) and secret field `access_token`.
- **Before you start**: the token comes from the Intercom Developer Hub, under the app's Authentication page.
- **Quirks**: `region` is the workspace's hosting region. Network access is to that region's API host only.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: static. `conversation_parts` is read while syncing `conversations`, so a sync that includes `conversation_parts` must also include `conversations`, or the run fails.

## Notes

- Inbound only.

# Klaviyo

| | |
|---|---|
| Plugin FQN | `OMNATA__KLAVIYO` |
| Page | `klaviyo.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: API Key, with the secret field `api_key`.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`): Send needs `metric_name` (the event type). Upsert has none.

**Field mappings**: `field_mapping_selector`.

**Before running**: outbound syncs send personal data to Klaviyo, and Send events can trigger Klaviyo flows that message people. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

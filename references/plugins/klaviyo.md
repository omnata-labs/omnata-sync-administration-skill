# Klaviyo

| | |
|---|---|
| Plugin FQN | `OMNATA__KLAVIYO` |
| Page | `klaviyo.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: API Key, with the secret field `api_key` (a Klaviyo private API key).
- **Before you start**: the key needs read access to accounts and to each object being synced in. Outbound also needs `profiles:write` and `events:write`.
- **Quirks**: private keys start with `pk_`, which helps redact output.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: discovered from the account at configuration time. A stream that the key can't read fails stream listing with an HTTP error, so check the key's read scopes first.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- Upsert (profiles): none.
- Send (events): `metric_name` (required), the event type recorded against each profile, for example `Placed Order`. Klaviyo creates the metric on first use.

**Field mappings**: `field_mapping_selector`. Profiles need one of `email`, `phone_number` (E.164) or `external_id`. Events identify the profile the same way and accept `properties`, `time`, `value` and `unique_id`.

**Before running**: outbound syncs send personal data (profiles) to Klaviyo. Send events can trigger Klaviyo flows that use the metric, which may message those people. Show the user the metric name and record count. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- Klaviyo accepts events asynchronously, so a successful Send result means the event was accepted, not that it was processed.

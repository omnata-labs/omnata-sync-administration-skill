# Twilio

| | |
|---|---|
| Plugin FQN | `OMNATA__TWILIO` |
| Page | `twilio.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `API Key` (fields `account_sid`, `api_key_sid`, secret field `api_key_secret`) and `Auth Token` (field `account_sid`, secret field `auth_token`). API Key is recommended.
- **Before you start**: create a Standard API key in the Twilio Console under Account > API keys & tokens. See the docs.
- **Quirks**: Account SIDs start with `AC`, API Key SIDs with `SK`.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`), all optional:
- `backfill_days`: how many days back the first sync and every full refresh of messages, calls, recordings, conferences and usage goes. Default 365. Whole number, not negative.
- `lookback_days`: how many days before the last completed day each incremental sync re-reads, to pick up status and price changes. Default 3. Whole number, not negative.
- `include_subaccounts`: `true` also syncs every non-closed subaccount owned by the connected account. Default `false`.

**Streams**: static. Twilio has no last-updated filter, so Incremental re-reads from `lookback_days` before the last completed day (by send, start or creation day in UTC) rather than fetching only changed records. Status or price changes older than the lookback window are missed until a full refresh.

## Notes

- `backfill_days` also caps how far back incremental runs go, so lowering it later drops older days from re-reads.

# Meta Marketing

| | |
|---|---|
| Plugin FQN | `OMNATA__META_MARKETING` |
| Page | `meta_marketing.md` |

Look up directions, outbound strategies and stream strategies from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). Point the user to the plugin's `DOCS_URL` for explanations and setup.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `ad_accounts` (required): the Meta ad accounts to sync.
- `reporting_mode` (required, default `standard`): `standard` uses a fixed report catalog; `custom` builds one user-defined report.
- `backfill_days` (optional): the initial backfill window in days.
- Custom mode only: `custom_level` (required, default `ad`), `custom_breakdowns` (required, a breakdown combo), `custom_metrics` (required, comma-separated fields), `custom_attribution_windows` (optional).

**Streams**: depend on `reporting_mode`. Standard mode has a fixed list of metric and entity streams, such as `campaign_performance` and `campaigns`. Custom mode gives exactly one stream, named from the level and breakdowns. Nothing is listed until `custom_metrics` is set. Primary keys and cursors are source-defined.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `ad_account` (required): the ad account that owns the audience.
- `audience` (required): a customer list (CUSTOM) audience. A new one can be created from the Omnata UI; it's created on the first run and found by name after that.
- `values_prehashed` (default false): set true only if mapped values are already SHA-256 hashed. Otherwise values are normalised and hashed before leaving Snowflake.

**Field mappings**: `field_mapping_selector`. At least one identifier (`EMAIL`, `PHONE`, `MADID` or `EXTERN_ID`) must be mapped or the sync fails. `MADID` and `EXTERN_ID` are sent unhashed.

**Before running**: outbound syncs send people's personal data (hashed) to Meta, and Mirror removes audience members whose rows leave the source. Show the user the mapped columns and the audience. Confirm with the user before using it.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- One sync holds one custom report. Several custom reports need several syncs.
- Changing `custom_level` or `custom_breakdowns` changes the stream name and grain, which creates a new destination table.
- Inbound needs the ads_read scope. Outbound also needs ads_management, which is checked when the sync is configured or run, not when the connection is created.

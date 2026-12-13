# Linear

| | |
|---|---|
| Plugin FQN | `OMNATA__LINEAR` |
| Page | `linear.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: `OAuth` and `OAuth Client Credentials` (field `client_id`, secret field `client_secret`).

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `linear_object` (required): `issues` or `comments`.
- `default_team` (optional): team ID for new issues with no mapped team.

**Field mappings**: `field_mapping_selector`.

**Before running**: outbound syncs create and change issues and comments in Linear. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- Consumer UDF `RATE_LIMIT_STATE(CONNECTION_PARAMETERS)` returns the current Linear request and complexity limits (limit, remaining, reset) as an object keyed by header name. Each call uses one request.

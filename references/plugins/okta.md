# Okta

| | |
|---|---|
| Plugin FQN | `OMNATA__OKTA` |
| Page | `okta.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `API Token`, with field `okta_domain` and secret field `api_token`.
- **Before you start**: a read-only administrator creates the token in Okta under Security > API > Tokens.
- **Quirks**: `okta_domain` is the org domain, e.g. `acme.okta.com`.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: static. Incremental users include all statuses, including deprovisioned users.

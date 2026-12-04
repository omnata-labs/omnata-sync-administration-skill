# QuickBooks Online

| | |
|---|---|
| Plugin FQN | `OMNATA__QUICKBOOKS` |
| Page | `quickbooks.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`.
- **Methods**: OAuth, with `environment` (`production` or `sandbox`) and `realm_id` (the Company ID). The user completes OAuth in the Omnata UI.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

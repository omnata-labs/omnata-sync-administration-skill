# Square

| | |
|---|---|
| Plugin FQN | `OMNATA__SQUARE` |
| Page | `square.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `Access Token` (field `environment`, `production` or `sandbox`; secret field `access_token`).
- **Before you start**: use a personal access token from the Square Developer Dashboard for the same environment as `environment`. The token needs `MERCHANT_PROFILE_READ` or the connection test fails. See the docs.
- **Quirks**: sandbox tokens fail against production and vice versa.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: static. Incremental on `payments` and `refunds` only picks up newly created records, so later status changes are missed. Use Full Refresh where those changes matter.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`): None.

**Field mappings**: `field_mapping_selector`. Each record needs at least one of `given_name`, `family_name`, `company_name`, `email_address` or `phone_number`, or Square rejects it. Address can't be mapped.

**Before running**: outbound syncs create customer records holding personal data in Square. Confirm with the user before using it.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- Inactive locations are included, so historic orders and invoices still sync.

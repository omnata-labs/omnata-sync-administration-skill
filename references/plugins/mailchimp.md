# Mailchimp

| | |
|---|---|
| Plugin FQN | `OMNATA__MAILCHIMP` |
| Page | `mailchimp.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `API Key`, with field `datacenter` and secret field `api_key`.
- **Before you start**: create an API key in Mailchimp under Profile > Extras > API keys. Any Mailchimp plan works, including Free.
- **Quirks**: `datacenter` is the part of the key after the final dash, e.g. `us21`. The connection test fails if it doesn't match the key's data center.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`): None, pass `OBJECT_CONSTRUCT()`.

**Streams**: static. Audience-level streams are read for every audience in the account and carry a `list_id` column. Incremental members keep a cursor per audience and re-read a short overlap each run, so expect some records to be re-fetched.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `list_id` (required): the ID of the Mailchimp audience to write members to. A new audience can be chosen in the Omnata UI instead; it is created by the first sync run, and an existing audience with the exact same name is used instead of a duplicate.
- `status_if_new` (required, default `subscribed`): status given to people not already in the audience: `subscribed`, `pending`, `transactional` or `unsubscribed`. Existing members keep their status.

**Field mappings**: `field_mapping_selector`. `email_address` is required and is the identifier. Merge fields are named `merge_fields.<TAG>`. Mapping `status` overrides the subscription status of existing members.

**Before running**: outbound syncs add and update people's personal data in a Mailchimp audience, can subscribe them to email, and the Delete strategy archives members. Confirm with the user before using it.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- Mailchimp's Free plan allows one audience, so creating a new audience fails on Free accounts that already have one.

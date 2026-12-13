# GitLab

| | |
|---|---|
| Plugin FQN | `OMNATA__GITLAB` |
| Page | `gitlab.md` |

Look up directions, outbound strategies, target types, stream strategies and the docs link from the installed apps first ("Plugin capabilities come from the installed apps" in `configure-syncs.md`). This page holds only what the apps don't expose. Point the user to the plugin's `DOCS_URL` for explanations and vendor-side setup.

## Connection

Follow `configure-connections.md`. Record only:
- **Methods**: `Gitlab App` (OAuth, gitlab.com only) and `Personal Access Token` (field `gitlab_url`, secret field `personal_access_token`).
- **Before you start**: OAuth needs a GitLab OAuth application with the `api`, `read_user` and `read_repository` scopes. A token needs `read_api` for inbound, or `api` for outbound.
- **Quirks**: use `Personal Access Token` for self-managed instances, with `gitlab_url` set to the instance URL. Personal, group and project tokens all work.

## Inbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `group` (required): full path of the top-level group or subgroup to sync, from a dynamic list.
- `include_subgroups` (optional, default true): also sync the group's subgroups.
- `project_pattern` (optional): regex matched against each project's full path, for example `^my-group/backend/`.

**Streams**: static. `merge_request_notes` and `merge_request_commits` depend on `merge_requests`.

## Outbound

**Sync parameters** (`SYNC_PARAMETERS`):
- `gitlab_object` (required): `projects`, `commits`, `merge_requests`, `merge_request_notes` or `issues`.

**Field mappings**: `field_mapping_selector`. Fields depend on `gitlab_object`. Commits can only be created, not updated.

**Before running**: outbound syncs create and change projects, commits, merge requests, comments and issues in GitLab. A commit with `file_action` set to `delete` deletes the file from the branch, and a mapped `labels` value replaces the existing labels. Show the user the target object and mapped fields. Confirm with the user before running.

Outbound syncs are created by copying an existing sync to this plugin (Outbound Step 1 in `configure-syncs.md`). If none exists, the user creates one in the Omnata UI first.

## Notes

- Each outbound record is a separate request, and a failure affects only that record.

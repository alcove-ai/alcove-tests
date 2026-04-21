# alcove-tests

Test fixtures for Alcove functional tests. Used by `scripts/test-*.sh` in the [Alcove](https://github.com/bmbouter/alcove) project.

## Fixture Counts

After syncing this repo, expect:
- 8 agent definitions (7 valid + 1 with sync_error for unknown profile)
- 2 security profiles (testing-readonly, testing-writer)
- 2 workflows (simple, bridge-steps)

## Usage

Tests configure this repo via `PUT /api/v1/user/settings/agent-repos` and trigger sync via `POST /api/v1/agent-definitions/sync`.

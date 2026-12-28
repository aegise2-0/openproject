# Plugin management

This fork stores third-party plugin source snapshots alongside OpenProject. This directory does not install, load, configure, or enable a plugin.

## OpenProject Slack

- Path: [openproject-slack](openproject-slack/)
- Upstream: https://github.com/opf/openproject-slack
- Snapshot: tag v18.0.3, commit b47caf0ebda81da7cf93f2a7b07ba989e42d76db
- License: MIT; see [LICENSE](openproject-slack/LICENSE).
- This is a plain source snapshot, not a Git submodule or subtree. Upstream updates are not automatic.
- This community plugin is outside official OpenProject support. Its upstream README describes notifications for work package and wiki updates.
- Storage only: the plugin was not installed in the inspected environment on 2026-12-28. Compatibility and Slack notification delivery remain unverified.

## Updating and deploying

Review upstream releases, changes and license before updating. Replace the snapshot on a branch, preserve its license, record the new tag and commit here, and review the diff.
Verify compatibility and notifications in an isolated test environment before any deployment. Follow the upstream README and the target environment's deployment process separately.
Do not commit Slack webhook URLs, tokens, credentials, or other secrets to this repository.

# Shared GitHub Actions workflows

## [Sync upstream](.github/workflows/sync-upstream.yml)

Merges a fork's parent default branch into the fork's default branch.
If the merge conflicts, it opens a pull request from `sync/upstream-main`.

- Requires **Allow GitHub Actions to create and approve pull requests** permission for PRs.
- If a conflict PR opens, resolve it and use a merge commit (not squash or rebase) so future runs recognize the upstream commits as merged.
  Delete `sync/upstream-main` after merging or closing the PR.
- The fork's rules must permit the bot to push to the default branch for automatic merges.
  If GitHub rejects a push that updates workflow files, sync those changes manually.

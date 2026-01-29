# Action Repo

This repository is used to trigger GitHub Actions and Webhooks.

## Purpose
It serves as the source for:
- **Push Events**: Pushing commits to this repo.
- **Pull Requests**: Opening/Closing PRs.
- **Merge Events**: Merging PRs.

These events are sent to the `webhook-repo` via GitHub Webhooks.

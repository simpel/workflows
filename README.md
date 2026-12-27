# workflows

Reusable GitHub Actions workflows shared by simpel's app repos. They hold no secrets:
each caller supplies its own (repo secrets, or its `production` environment).

| Workflow | What it does |
|---|---|
| `release-please.yml` | Opens or updates the release PR (version + changelog from Conventional Commits) with a GitHub App token. Outputs `releases_created` and `tag_name`. |
| `coolify-deploy.yml` | Rolls an image SHA out to a Coolify Docker Compose resource: sets `IMAGE_TAG`, deploys, waits, then health-checks. |
| `pr-title.yml` | Fails unless the PR title is a Conventional Commit. |

Each file's header shows how to call it. Callers pin `@main`.

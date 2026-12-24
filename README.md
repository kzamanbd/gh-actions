# GitHub Actions

Shared CI workflows for my projects.

| Workflow       | Project  |
| -------------- | -------- |
| `composly.yml` | Composly |
| `storekit.yml` | StoreKit |

Each project starts its workflow on a push or pull request and gets the result back as commit statuses.

## Run by hand

```bash
gh workflow run composly.yml -f target=develop
```

`target` is a branch name or a commit.

## Secrets

| Secret                | Where             | Access                                                                              |
| --------------------- | ----------------- | ----------------------------------------------------------------------------------- |
| `PRIVATE_REPOS_TOKEN` | This repository   | The projects: contents and pull requests (read), commit statuses (write)            |
| `CI_DISPATCH_TOKEN`   | Each project      | This repository: actions (write)                                                    |

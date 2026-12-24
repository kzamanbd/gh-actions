# GitHub Actions

Runs the test suites of two private repositories.

| Workflow       | Tests               | Statuses it reports                                       |
| -------------- | ------------------- | --------------------------------------------------------- |
| `composly.yml` | `kzamanbd/composly` | Lint, build & tests · End-to-end tests                    |
| `storekit.yml` | `kzamanbd/storekit` | Lint + Format · Unit + Feature · Browser (Playwright)     |

## How it works

1. A push or pull request in the private repository starts its small `ci.yml`, which starts the workflow here with a **target**: the branch name (a commit works too).
2. The workflow finds the commit, marks its statuses as pending, checks the code out and runs the full suite. A branch with an open pull request is tested merged with its base branch.
3. Each job sets its status on the commit, so the result shows on the pull request.

To run one by hand: **Actions → Composly or StoreKit → Run workflow**, or

```bash
gh workflow run composly.yml -R kzamanbd/gh-actions -f target=develop
```

## Everything here is public

Logs, caches and artifacts of this repository can be seen by anyone, and the code it tests is private. So:

- Steps write their output to a file, not to the log. When a job fails, the end of that file is posted as a comment on the commit in the private repository.
- Only downloaded public packages are cached. Never cache a build.
- Never upload an artifact.
- Never add a `pull_request` or `pull_request_target` trigger: only people with write access may start these workflows.
- Releases and Docker images stay in the private repositories, with their secrets.

## Secrets

Two fine-grained personal access tokens (**Settings → Developer settings → Fine-grained tokens**):

| Secret                | Set in                 | Repository access    | Permissions                                                             |
| --------------------- | ---------------------- | -------------------- | ----------------------------------------------------------------------- |
| `PRIVATE_REPOS_TOKEN` | this repository        | composly, storekit   | Contents: read · Pull requests: read · Commit statuses: read and write  |
| `CI_DISPATCH_TOKEN`   | composly and storekit  | gh-actions           | Actions: read and write                                                 |

When a token expires, the runs fail at "Resolve target" or at "Dispatch to gh-actions".

## Other files

`github-action.py`, `notification.py` and `bitbucket-pipelines.yml` are older, separate scripts.

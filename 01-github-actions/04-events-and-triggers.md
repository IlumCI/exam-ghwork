# Events and triggers (`on:`)

The `on:` key decides **when** a workflow runs.

## Single event

```yaml
on: push
```

## Several events (the exam's TODO)

```yaml
on: [push, pull_request]
```

or, equivalent and more readable:

```yaml
on:
  push:
  pull_request:
```

**Why `pull_request` matters in the exam:** with only `push`, checks run when you
push a branch, but the Pull Request page shows the checks tied to the PR. Adding
`pull_request` makes the same checks run for the PR event too. That is also why
task 5 says each check is shown **twice**: once for the `push` event of the branch,
once for the `pull_request` event.

## Filtering by branch or path

```yaml
on:
  push:
    branches: [main]
    paths: ['failai/**', '.github/workflows/oras.yml']
  pull_request:
    branches: [main]
```

- `branches` – only these branches.
- `paths` – only when matching files changed.
- `branches-ignore`, `paths-ignore` – the opposite.
- `types: [opened, synchronize, reopened]` – which PR activity triggers
  (`synchronize` = new commits pushed to the PR).

## Manual trigger

```yaml
on:
  workflow_dispatch:      # adds a "Run workflow" button
    inputs:
      temperature:
        description: Degrees
        default: '15'
```

Then `gh workflow run oras.yml` or the Actions tab button.

## Scheduled trigger

```yaml
on:
  schedule:
    - cron: '0 6 * * *'    # every day at 06:00 UTC
```

## Other useful events

| Event | Fires on |
|---|---|
| `push` | commits pushed to a branch/tag |
| `pull_request` | PR opened / updated / reopened (activity on the PR) |
| `workflow_dispatch` | manual run |
| `schedule` | cron |
| `release` | release published |
| `issues` | issue activity |
| `workflow_run` | another workflow finished |

## One workflow per event match

If 3 workflows have `on: push`, all 3 run on a push. If one workflow has
`on: [push, pull_request]` and you push to a branch that has a PR open, it runs
**twice** (once per event) – expected behaviour, not a bug.

## Checking what triggered a run

```bash
gh run list                    # columns include the workflow and event
gh run view <run-id>           # shows "event: push" etc.
```

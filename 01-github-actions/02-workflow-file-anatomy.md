# Workflow file anatomy (every key the exam uses)

Top level keys:

```yaml
name: Oro testai          # workflow name shown in the Actions tab
on:                       # triggers (see 04-events-and-triggers.md)
  push:
  pull_request:
jobs:                     # map of job_id -> job definition
  testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai
```

## Top level

| Key | Purpose |
|---|---|
| `name` | Display name. Optional; defaults to the file path. |
| `on` | Event(s) that trigger the workflow. Required. |
| `jobs` | Job definitions. Required. At least one job. |
| `env` | Variables available to all jobs (optional). |
| `permissions` | What the auto-generated `GITHUB_TOKEN` may do (optional). |

## Inside a job

| Key | Purpose |
|---|---|
| `runs-on` | Runner label, e.g. `ubuntu-latest`, `windows-latest`, `macos-latest`. |
| `steps` | Ordered list of steps. |
| `needs` | Other job ids this job waits for (see `07-needs-and-job-dependencies.md`). |
| `if` | Condition to run the job at all. |
| `env` | Variables for all steps of this job. |
| `strategy` | Matrix builds (see `10-matrix-artifacts-cache.md`). |
| `timeout-minutes` | Kill the job after N minutes. |

## Inside a step

| Key | Purpose |
|---|---|
| `uses` | Use an action, e.g. `actions/checkout@v6`. Version is mandatory by good practice. |
| `run` | Execute a shell command / script. |
| `name` | Label shown in logs. |
| `working-directory` | Folder in which `run` executes. **The exam uses this to run scripts from `failai/`.** |
| `env` | Variables for this step. |
| `if` | Condition for this step. |
| `with` | Inputs of the action used by `uses` (e.g. `node-version: 20`). |
| `shell` | Which shell to use for `run` (default on Linux: `bash -e {0}`). |

## The exam's starting file (from the template repo)

```yaml
name: Oro testai
on: push

jobs:
  testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai
```

Task 4 asks you to:

1. Add the `pull_request` event next to `push`.
2. Create a second job `ribu-testai` that checks out the repo and runs
   `./ribu-testas.sh` from `failai`.
3. Add a third job `diegimas` that waits for both test jobs: `needs: [testai, ribu-testai]`.

The full solution is in `04-exam-walkthrough/04-task-4-finish-the-workflow.md`.

## Ordering rules

- `jobs:` values are a **map** (job ids), `steps:` values are a **list** (`-`).
- YAML keys at the same nesting level must be aligned; indentation is 2 spaces by
  convention. Tabs are illegal (see `03-yaml-syntax.md`).
- Steps execute top to bottom; the job stops at the first failing step unless
  `if: always()` / `continue-on-error: true` are used.

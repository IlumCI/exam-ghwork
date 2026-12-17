# gh run commands (watching CI)

`gh run` inspects workflow runs of the current repo.

```bash
gh run list                      # recent runs: status, workflow, branch, event
gh run list --limit 20
gh run list --workflow oras.yml
```

Example output:

```
STATUS  TITLE         WORKFLOW     BRANCH          EVENT  ID          ELAPSED
✓       Fix boundary  Oro testai   main            push   1234567890  45s
X       Break it      Oro testai   my-branch       push   1234567891  38s
```

Statuses: `queued`, `in_progress`, `✓` success, `X` failure, `-` skipped/cancelled.

## Inspect one run

```bash
gh run view <run-id>              # jobs and their status
gh run view <run-id> --log       # full log
gh run view <run-id> --log-failed # ONLY the failed steps' logs  ← exam hint
gh run view --web               # open in browser
```

`--log-failed` is the fastest way to find the red line:

```bash
gh run view --log-failed
# ❌ 15: laukta Vėsu, gauta Šilta
```

## Watch live

```bash
gh run watch                    # follow the latest run until it finishes
gh run watch <run-id>
```

## Re-run / cancel

```bash
gh run rerun <run-id>            # re-run everything
gh run rerun <run-id> --failed  # only the failed jobs
gh run cancel <run-id>
```

## Workflows (not runs)

```bash
gh workflow list
gh workflow run oras.yml        # needs workflow_dispatch
```

## In the exam

- Task 2: after pushing, `gh run list` top entry must be a **successful** run.
- Task 5: `gh run view --log-failed` to find the failing boundary check; the
  red job is `ribu-testai` while `testai` is green and `diegimas` is skipped.

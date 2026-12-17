# Jobs, steps and runners

## Jobs

A workflow is a set of **jobs**. Each job:

- runs on its **own fresh runner** (virtual machine),
- runs **in parallel** with other jobs by default,
- has its own filesystem – files created by job A are NOT visible in job B,
- succeeds only if all its steps succeed.

Because of the fresh filesystem, **every job must check out the repo itself**
(`actions/checkout`) before it can run a script from the repo.

In the exam's workflow there are three jobs:

```yaml
jobs:
  testai:        # runs oras-testas.sh
  ribu-testai:   # runs ribu-testas.sh
  diegimas:      # waits for both, then echoes
```

`testai` and `ribu-testai` run at the same time on two different machines.
`diegimas` waits because of `needs: [testai, ribu-testai]`.

## Steps

Steps are the tasks inside one job. They run **sequentially** on the same runner.

A step is one of:

- `uses:` – run an action (a packaged program), e.g. `actions/checkout@v6`
- `run:` – run a shell command

```yaml
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai
```

`working-directory: failai` = the `run:` command executes as if you did `cd failai`
first. Without it, `./oras-testas.sh` fails with *No such file or directory*, because
the script is inside `failai/`.

## Runners

`runs-on: ubuntu-latest` selects a GitHub-hosted Ubuntu VM:

| Label | OS |
|---|---|
| `ubuntu-latest` | Linux (used in the exam) |
| `windows-latest` | Windows |
| `macos-latest` | macOS |

The runner comes with many preinstalled tools (git, python, node, ...), a Bash
shell, and network access. Everything the job does is discarded when it finishes.

Self-hosted runners (`runs-on: [self-hosted]`) are your own machines – not needed
here.

## Job lifecycle seen in the UI

For each job: queued → in progress → success / failure / skipped / cancelled.

- `skipped` – the job's `if:` or its `needs` prevented it from running (in task 5,
  `diegimas` is **skipped** while a needed test is red).
- `failure` – at least one step exited non-zero.

## Key takeaways for the exam

1. Each job needs its own checkout step.
2. `runs-on` is per job, not per workflow.
3. Job ids (`testai`, `ribu-testai`, `diegimas`) are the names referenced by `needs`.
4. Job ids must be aligned at the same indentation level in YAML.

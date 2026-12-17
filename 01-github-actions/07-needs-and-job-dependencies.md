# `needs`: job dependencies

By default all jobs run **in parallel**. `needs` makes a job wait for other jobs.

## One dependency

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]
  deploy:
    needs: build          # deploy starts only after build succeeds
    runs-on: ubuntu-latest
    steps: [...]
```

## Several dependencies (the exam's `diegimas`)

```yaml
  diegimas:
    runs-on: ubuntu-latest
    needs: [testai, ribu-testai]
    steps:
      - run: echo "Diegimas atliktas"
```

The brackets create a list: `diegimas` starts only when **both** `testai` and
`ribu-testai` succeeded.

## Rules

1. A needed job that **fails** → the dependent job is **skipped** (not failed).
   In task 5, while `ribu-testai` is red, `diegimas` shows as *skipped*.
2. A needed job that is **skipped** → the dependent job is skipped too.
3. `needs` only orders jobs inside the same workflow.
4. Job ids referenced in `needs` must exist and be spelled exactly.
5. Without `needs`, jobs run in parallel – put deployment-type jobs behind `needs`
   so they don't deploy broken code.

## Using the result of a needed job

```yaml
  deploy:
    needs: build
    if: needs.build.result == 'success'
    runs-on: ubuntu-latest
    steps:
      - run: echo "build was green"
```

`needs.<job>.result` is `success`, `failure`, `cancelled` or `skipped`.
`needs.<job>.outputs.<name>` accesses outputs a job declared.

## Reading the dependency graph

The Actions UI shows each job as a box; arrows indicate `needs`.
`gh run view <id>` also prints jobs in order with their status.

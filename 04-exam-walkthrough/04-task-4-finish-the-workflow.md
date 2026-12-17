# Task 4 – Finish the workflow

From the PDF: replace `.github/workflows/oras.yml` with a completed version of
the given skeleton:

- fill the `TODO`s,
- add the `pull_request` event,
- add a third job `diegimas` that waits for `testai` and `ribu-testai`, then
  prints `Diegimas atliktas`.

## The finished file

```yaml
name: Oro testai

on:
  push:
  pull_request:

jobs:
  testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai

  ribu-testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti ribų testą
        run: ./ribu-testas.sh
        working-directory: failai

  diegimas:
    runs-on: ubuntu-latest
    needs: [testai, ribu-testai]
    steps:
      - name: Diegimas
        run: echo "Diegimas atliktas"
```

## Line-by-line

| Part | Explanation |
|---|---|
| `on: push:` + `pull_request:` | Two events. Both run on every branch push and every PR update. |
| `testai:` job | Already mostly given. Needs `actions/checkout@v6` so `failai/` exists on the runner. |
| `working-directory: failai` | Runs the script from inside `failai/`, where `oras.sh` lives. |
| `ribu-testai:` job | Same shape: checkout, then `run: ./ribu-testas.sh`, also `working-directory: failai`. |
| `diegimas:` job | `needs: [testai, ribu-testai]` – waits for both. Its step prints the message. |
| `runs-on` per job | Every job has its own runner. |

## Why each job needs its own checkout

Jobs run on separate machines. `testai`'s checkout does not exist for
`ribu-testai`. That is the "TODO: parsisiųsk repozitorijos failus" line.

## Why `needs`

Without it, `diegimas` would run in parallel with the tests and could "deploy"
broken code. With it:

- both tests pass → `diegimas` runs,
- one test fails → `diegimas` is **skipped**.

## Common mistakes

1. **Tabs in YAML** – "YAML įtraukoms naudok tarpus" (use spaces).
2. `ribu-testai` nested under `testai` (wrong indentation) – then it is not a job.
3. Forgetting `working-directory` → *No such file or directory*.
4. Forgetting `actions/checkout` → same error.
5. Writing `needs: testai, ribu-testai` without brackets → YAML error
   (the value would parse wrong). Use `needs: [testai, ribu-testai]` or:

   ```yaml
   needs:
     - testai
     - ribu-testai
   ```

## Check before pushing

- no `TODO` left,
- both events present,
- `testai:`, `ribu-testai:` and `diegimas:` start in the same column (inside `jobs:`).

```bash
grep -n TODO .github/workflows/oras.yml     # should print nothing
python3 -c 'import yaml; yaml.safe_load(open(".github/workflows/oras.yml"))'   # valid YAML
```

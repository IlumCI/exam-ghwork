# Task 5 – Red and green in the same PR

From the PDF: the full PR cycle in your own repo.

## Steps

### 1. Commit the broken state

You already have (from task 3):

- `failai/oras.sh` with the bug (`-lt 15`),
- `failai/ribu-testas.sh` (new),
- `.github/workflows/oras.yml` (updated).

```bash
git add .
git commit -m "Add boundary test, workflow, break boundary"
git push -u origin YOURNAME-kartojimas
```

### 2. Open the PR into your main

```bash
gh pr create --fill
# or on github.com: Compare & pull request
```

### 3. Watch the checks

```bash
gh pr checks --watch
```

Expected first round:

| Check | Result | Why |
|---|---|---|
| `testai` | ✅ green | `oras-testas.sh` doesn't test 15 |
| `ribu-testai` | ❌ red | catches `❌ 15: laukta Vėsu, gauta Šilta` |
| `diegimas` | ⏭ skipped | `needs` failed |

Each appears **twice** – once for the `push` event, once for `pull_request`.

### 4. Read the failing log FIRST, fix nothing yet

```bash
gh run view --log-failed
```

Find the error line: `❌ 15: laukta Vėsu, gauta Šilta`. The PDF insists you look at
the log before touching anything.

### 5. Fix in the same branch

```bash
# failai/oras.sh: -lt 15 → -le 15
cd failai
./oras-testas.sh; echo $?      # 3/3, 0
./ribu-testas.sh; echo $?      # all ✅, 0
cd ..

git add failai/oras.sh
git commit -m "Restore -le 15"
git push
```

The PR updates automatically; checks re-run.

### 6. Merge when all green

```bash
gh pr checks --watch          # all ✅ (or mostly)
gh pr merge --merge
```

### 7. Update local main

```bash
git switch main
git pull
```

## Final state per the PDF

First time: `testai` green, `ribu-testai` red, `diegimas` skipped.
After the fix: all three green – each shown twice.

## Why "skipped" and not "failed"

`diegimas` has `needs: [testai, ribu-testai]`; a failed needed job makes the
dependent job *skip*, not fail. That's normal GitHub Actions semantics.

## If you used a different branch name

`git push -u origin ŠAKA` is the general form: use `-u` for the first push of any
new branch.

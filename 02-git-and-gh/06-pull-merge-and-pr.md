# pull, merge and the Pull Request flow

## Local merge mechanics

```bash
git switch main
git pull                 # = git fetch + git merge origin/main
git merge my-branch      # bring my-branch into main
```

- **fast-forward** – main had no new commits, pointer just moves.
- **merge commit** – both sides changed; git creates a commit joining them.
- **conflict** – both changed the same lines; edit files, `git add`, `git commit`.

```bash
git fetch origin         # download only
git pull --rebase        # replay your commits on top of the fetched ones
```

## Pull Request (PR)

A PR is a GitHub feature: "please merge branch A into branch B", with discussion,
review, and CI checks attached.

Typical cycle (the exam's task 5):

```bash
git switch -c my-branch          # 1. work on a branch
# edit files...
git add .
git commit -m "Change"
git push -u origin my-branch     # 2. publish branch
gh pr create --fill             # 3. open PR (into main)
gh pr checks --watch            # 4. wait for CI
# fix if red, commit, push again (PR updates automatically)
gh pr merge --merge             # 5. merge when green
git switch main && git pull     # 6. update local main
```

## Merge variants on GitHub

| Flag | Result |
|---|---|
| `gh pr merge --merge` | merge commit (exam uses this) |
| `gh pr merge --squash` | all PR commits combined into one |
| `gh pr merge --rebase` | commits replayed on main, no merge commit |

`--delete-branch` also deletes the branch after merging.

## Why PR instead of pushing to main?

- CI runs on the PR before code lands.
- Review + discussion happen in one place.
- Branch protection can forbid direct pushes to `main`.

## The exam's red → green in one PR

1. Broken `oras.sh` + new tests + workflow pushed to the branch.
2. PR opened → checks: `testai` green, `ribu-testai` red, `diegimas` skipped.
3. Fix pushed to the SAME branch → PR updates → everything green.
4. Merge.

Each check appears twice because both `push` and `pull_request` events ran.

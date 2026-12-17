# gh pr commands (Pull Request cycle)

`gh pr` manages Pull Requests of the current repo.

```bash
gh pr create --fill             # create PR from current branch; --fill takes title/body from commits
gh pr create --title "Fix" --body "Details"
gh pr list
gh pr view                     # current branch's PR: title, body, checks
gh pr view <number> --web
gh pr diff
```

## Checks – the key command for task 5

```bash
gh pr checks            # one-shot status of all checks
gh pr checks --watch    # keep watching until they finish (exam hint)
```

Output looks like:

```
oras.yml/testai        pass    12s    https://...
oras.yml/ribu-testai   fail    10s    https://...
oras.yml/diegimas      skipping
```

Each check can appear twice (push event + pull_request event).

## Merge

```bash
gh pr merge --merge            # merge commit (exam uses this)
gh pr merge --squash
gh pr merge --rebase
gh pr merge --merge --delete-branch
```

Only possible when checks pass and no review blocks it.

## Other useful ones

```bash
gh pr close <number>
gh pr reopen <number>
gh pr checkout <number>      # locally check out a PR branch
gh pr review --approve
gh pr ready                  # mark draft PR ready
```

## Full exam cycle (task 5) with commands

```bash
git switch -c YOURNAME-kartojimas
# ... edits: broken oras.sh, ribu-testas.sh, oras.yml ...
git add .
git commit -m "Add boundary test and workflow"
git push -u origin YOURNAME-kartojimas

gh pr create --fill
gh pr checks --watch              # red: ribu-testai
gh run view --log-failed          # find "❌ 15: laukta Vėsu, gauta Šilta"

# fix oras.sh: -lt 15 → -le 15, run both tests locally first
./oras-testas.sh && ./ribu-testas.sh

git add failai/oras.sh
git commit -m "Restore -le 15"
git push                         # PR updates automatically
gh pr checks --watch             # all green now

gh pr merge --merge
git switch main
git pull
```

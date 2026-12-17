# Branches, switching and the upstream error

A branch is a movable pointer to a commit. Work on a branch keeps `main` clean.

```bash
git branch                 # list local branches
git switch main            # go to main
git switch -c my-branch    # create AND switch (old style: git checkout -b)
git branch -d my-branch    # delete after merge
```

## First push of a new branch: `-u`

```bash
git push -u origin my-branch
```

- `origin` – remote name.
- `my-branch` – branch name on the server (created if missing).
- `-u` / `--set-upstream` – links local `my-branch` to `origin/my-branch`, so next
  time plain `git push` / `git pull` know where to go.

## The error `fatal: The current branch X has no upstream branch`

```
fatal: The current branch my-branch has no upstream branch.
To push the current branch and set the remote as upstream, use
    git push --set-upstream origin my-branch
```

Cause: you created the branch locally and never pushed it, so nothing on the
server corresponds to it. Fix exactly as the message says:

```bash
git push -u origin my-branch
git push -u origin HEAD        # shortcut: current branch under its own name
```

The exam's troubleshooting table lists this error too – same fix.

## Tracking status

```bash
git branch -vv     # shows each branch and its upstream, e.g. [origin/main]
```

## Rebasing a branch on main (optional)

```bash
git switch my-branch
git fetch origin
git rebase origin/main
```

Rewrites your commits on top of latest main. Use merge instead if the branch is
shared.

## In the exam

- Task 3: `git switch -c YOURNAME-kartojimas`
- Task 5: commit, `git push -u origin YOURNAME-kartojimas`, then the PR.

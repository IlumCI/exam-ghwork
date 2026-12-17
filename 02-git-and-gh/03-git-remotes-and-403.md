# Remotes and the `403` push error

A **remote** is a named URL of a repo copy on a server.

```bash
git remote -v
# origin  https://github.com/yourname/oras-kartojimas.git (fetch)
# origin  https://github.com/yourname/oras-kartojimas.git (push)
```

- `origin` – conventional name for *your* repo copy.
- `upstream` – conventional name for the original repo when you forked.
- `-v` – verbose: show URLs.

## Adding / changing remotes

```bash
git remote add origin https://github.com/you/repo.git
git remote set-url origin git@github.com:you/repo.git
git remote remove origin
```

## `git push` → `403` / `Permission denied`

The exam's troubleshooting row: **git push – 403 → check `git remote -v`: is origin YOUR repository?**

Causes and fixes:

| Cause | Fix |
|---|---|
| `origin` points to someone else's repo (e.g. the template `dkoncius/oras-sablonas`) | `git remote set-url origin https://github.com/YOU/your-repo.git` |
| You cloned a fork-less copy but want to push | create your own repo (or template copy) and set `origin` to it |
| Not logged in / wrong account | `gh auth login`, or check stored credentials |
| Using HTTPS with an expired token | re-auth (`gh auth setup-git` helps) |

Rule: you can only push to a repo where you have write access. A template repo by
someone else is not yours – that's exactly why "Use this template" makes a **new**
repo under your account instead of a fork.

## Fetch / pull / push overview

```bash
git fetch origin     # download new commits, don't touch working files
git pull             # fetch + merge into current branch
git push             # upload current branch commits
git push -u origin BRANCH   # first push of a new branch, sets upstream
```

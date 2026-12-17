# git vs GitHub vs gh

Three names that sound alike but are different things:

| | What it is | Examples |
|---|---|---|
| **git** | The version-control program installed on your computer. Works offline. | `git add`, `git commit`, `git push` |
| **GitHub** | A website/service that hosts git repositories online (also GitLab, Bitbucket do this). | github.com, pull requests, Actions |
| **gh** | GitHub's official command-line tool; talks to the GitHub website/API. | `gh repo clone`, `gh pr create`, `gh run list` |

Memory aid:

- **git** manages *commits*.
- **GitHub** stores *repos* and runs *workflows*.
- **gh** asks *GitHub* to do things from the terminal.

## They are often used together

```bash
gh repo clone dkoncius/oras-sablonas      # gh: get the repo from GitHub
cd oras-sablonas
git switch -c fix-boundary               # git: new branch
git add failai/oras.sh
git commit -m "Fix boundary"             # git: commit
git push -u origin fix-boundary          # git: send to GitHub
gh pr create --fill                     # gh: open the PR
gh pr checks --watch                    # gh: watch CI
gh pr merge --merge                     # gh: merge it
git switch main && git pull              # git: update local main
```

## Installing / checking

```bash
git --version
gh --version
gh auth status        # are you logged in?
```

In the exam only some commands are shown; both tools are assumed to work.

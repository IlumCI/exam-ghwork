# git basics: add, commit, status, log

## The three places a change lives

```
working directory  →  staging area  →  repository (commits)
   (files)             (git add)          (git commit)
```

## Everyday commands

```bash
git status                 # what changed, what is staged
git diff                   # unstaged changes
git diff --staged          # staged changes
git add failai/oras.sh     # stage one file
git add .                  # stage everything in this folder
git commit -m "Fix -le 15 boundary in oras.sh"
git log --oneline          # history
```

## First-time setup (once per machine)

```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
```

## Undo basics

```bash
git restore failai/oras.sh          # throw away unstaged changes
git restore --staged file.sh        # unstage (keep changes)
git revert <commit>                # new commit that undoes an old one
```

## `.gitignore`

Lines listing files git should ignore:

```
*.log
node_modules/
.env
```

## Commit hygiene

- One logical change per commit ("Fix boundary", not "stuff").
- A message in the imperative: "Add ribu-testas.sh", "Fix -le 15".
- Commit the **executable bit** with the file (see `../03-bash/06-permissions-chmod.md`).

## In the exam (task 2)

After fixing `oras.sh`:

```bash
git add failai/oras.sh
git commit -m "Fix cold boundary"
git push                    # main has an upstream already after clone
```

Then `gh run list` shows a new run for your push.

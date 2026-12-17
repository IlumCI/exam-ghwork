# Cloning (git clone, gh repo clone)

Cloning = making a local copy of a remote repository, with its history.

```bash
git clone https://github.com/YOU/oras-kartojimas.git
cd oras-kartojimas
```

or with the GitHub CLI:

```bash
gh repo clone YOU/oras-kartojimas      # exam hint uses exactly this
```

Options:

```bash
git clone URL my-folder     # clone into a folder with a chosen name
git clone --depth 1 URL     # shallow: latest commit only (faster)
```

## What a clone gives you

- all commits of the default branch,
- a remote named `origin` pointing at the URL you cloned,
- an upstream tracking branch (`main` ↔ `origin/main`), so plain `git pull` /
  `git push` work on `main`.

Verify:

```bash
git remote -v     # origin must be YOUR repo
git status
```

## Clone vs template vs fork – in one line each

- **clone** – copy a repo to your computer (any repo you can read).
- **template** – create a new repo on GitHub from another repo's files.
- **fork** – create a linked copy of someone's repo under your account.

See `07-fork-template-clone.md`.

## Exam (task 2)

The workflow is: create your repo from the template on GitHub, then:

```bash
cd DevOps
gh repo clone YOURNAME/oras-kartojimas
cd oras-kartojimas
git remote -v            # only origin, pointing to you
```

Cloning with `gh` asks for authentication if needed; `git clone` uses the
credential helper you already configured.

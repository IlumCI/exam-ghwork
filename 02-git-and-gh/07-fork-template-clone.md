# Fork vs template vs clone

Task 1 of the exam asks you to decide, per situation, which one you need. This is
the full decision table.

## Definitions

| Concept | What it creates | Where | Link to original |
|---|---|---|---|
| **Fork** | a copy of someone's repo under *your* account | on GitHub | stays linked (can open PRs back to the original) |
| **Template** ("Use this template") | a brand-new repo with the template's files, fresh history | on GitHub | none |
| **Clone** | a copy of a repo on your computer | local disk | remote `origin` points to where you cloned from |

## The exam's three situations (task 1, point 5)

> 1. nori pasiūlyti pataisymą svetimam projektui – *you want to suggest a fix to someone else's project*
> 2. nori pradėti savo projektą pagal paruoštą pavyzdį – *you want to start your own project from a ready-made example*
> 3. nori savo GitHub repozitoriją turėti kompiuteryje – *you want your GitHub repository on your computer*

Answers:

1. **Fork** – you need your own writable copy of someone else's repo, and you push a PR back to the original.
2. **Use this template** – new independent repo, your history, no link back.
3. **Clone** – the repo already exists on GitHub (yours); bring it down.

## Trickier cases

| Situation | Answer | Why |
|---|---|---|
| Contribute a fix to a repo you cannot write to | fork | you need your own copy to push a branch |
| Make your own app from a starter project | template | independent project, no relation |
| Download code to run it locally | clone | local copy |
| Keep your version of a project but see upstream updates | fork | fork keeps the link, you can add `upstream` remote |
| Same project, but you want no connection to the author | template (or clone + new remote) | – |

## After forking

```bash
git clone https://github.com/YOU/repo.git
cd repo
git remote add upstream https://github.com/ORIGINAL/repo.git
git remote -v     # origin = yours, upstream = original
git fetch upstream
git switch -c fix
# edit, commit
git push -u origin fix
gh pr create --repo ORIGINAL/repo   # PR back to the original
```

## After "Use this template" (the exam's task 2)

```bash
gh repo clone YOURNAME/oras-kartojimas
git remote -v      # ONLY origin → yours (no upstream – the exam checks this)
```

That single `origin` is the expected result: "git remote -v rodo tik origin su tavo vardu".

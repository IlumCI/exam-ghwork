# GitHub Actions, Git & Test-Script Database

A complete English reference for everything in the practice test
**"5.1 GitHub Actions: kartojimas"** (`5.1 Github actions kartojimas.pdf`), plus the
basics around it.

## Start here

| File | What it is |
|---|---|
| **[CHEATSHEET.md](CHEATSHEET.md)** | The giant practical cheat sheet: every bash / gh / git command, every workflow key, test-script patterns, one-liners and speed tips. |
| **[THEORY.md](THEORY.md)** | The theory cheat sheet: how to read scripts, workflows, logs and error messages; what each thing will do; the full problem catalog; numbers to memorize. |

## How to use it

- **Night before the exam:** read `THEORY.md`, then skim `CHEATSHEET.md` §0, §5, §6.
- **While practising:** open the folder that matches the topic (`01` → `04`).
- **Full course:** read the folders in order.
- Every file is standalone: open the one matching the topic you are stuck on.

## Structure

```
github-actions-db/
├── CHEATSHEET.md            Giant practical cheat sheet (commands, workflow keys, tests, speed tips)
├── THEORY.md                Theory cheat sheet (how to read things + every problem you can hit)
├── 01-github-actions/       GitHub Actions concepts: workflows, jobs, YAML, triggers
├── 02-git-and-gh/           git + GitHub CLI commands (clone, branch, PR, runs)
├── 03-bash/                 Bash and test scripts: arguments, exit codes, permissions
└── 04-exam-walkthrough/     The PDF solved task by task, plus troubleshooting & one-page cheatsheet
```

## The exam, task by task

| PDF task | What it asks | Where it is explained |
|---|---|---|
| 1. Predict the script output | Run `bilietas.sh` mentally for `6`, `7`, `18`, `19`, no argument; note exit codes; fork vs template vs clone | `04-exam-walkthrough/01-task-1-predict-the-script.md` |
| 2. Your own repo from a template | "Use this template", clone, run `./oras-testas.sh`, fix `oras.sh`, commit, push to `main` | `04-exam-walkthrough/02-task-2-template-repo.md` |
| 3. Fix the test | Write `ribu-testas.sh` so a failing test exits `1`; add a no-argument check | `04-exam-walkthrough/03-task-3-fix-the-test.md` |
| 4. Finish the workflow | Complete `.github/workflows/oras.yml` TODOs; add `diegimas` job with `needs` | `04-exam-walkthrough/04-task-4-finish-the-workflow.md` |
| 5. Red and green in one PR | Commit broken code + workflow, open PR, watch checks, fix, merge, update main | `04-exam-walkthrough/05-task-5-red-green-pr.md` |
| Troubleshooting table | Permission denied, No such file, no upstream, 403, ... | `04-exam-walkthrough/06-troubleshooting.md` |

## Lithuanian → English glossary

The exam is in Lithuanian; these are the words you will meet in code, output and prompts:

| Lithuanian | English | Where it appears |
|---|---|---|
| failai | files | the `failai/` folder in the repo |
| oras | weather | `oras.sh`, `oras-testas.sh` |
| šablonas | template | `oras-sablonas`, "Use this template" |
| šaka | branch | `git switch -c` |
| klaida | error / bug | `KLAIDA=0` counter |
| pavyko | succeeded | `PAVYKO=0`, "Ribų patikros pavyko" |
| laukta / gauta | expected / got | `❌ 15: laukta Vėsu, gauta Šilta` |
| baigimo kodas | exit code | `echo $?` |
| įtrauka | indentation | YAML indentation |
| vykdymo teisės | execute permissions | `chmod +x` |
| raudonas / žalias | red / green | failing / passing check |
| sujungti (PR) | merge (PR) | `gh pr merge --merge` |
| diegimas | deployment | the `diegimas` job |
| išsiųsti | push | `git push` |
| Naudojimas | Usage | `oras.sh` / `bilietas.sh` error message |
| Šalta / Vėsu / Šilta | Cold / Cool / Warm | `oras.sh` output |
| Nemokamai / Su nuolaida / Pilna kaina | Free / Discounted / Full price | `bilietas.sh` output |
| žemiau / daugiau nei / nuo ... iki ... imtinai | below / more than / from ... to ... inclusive | `README.md` temperature rules |

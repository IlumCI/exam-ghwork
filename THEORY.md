# THEORY CHEAT SHEET — how to read everything, and what can go wrong

Companion to [CHEATSHEET.md](CHEATSHEET.md) (the command reference).
This file is the *know-how* from the practice test **5.1 GitHub Actions: kartojimas**:
what each piece means, how to read it, what it will do, and every problem you can hit.

---

## 1. The exam in one picture

```
template repo  →  your repo  →  local clone  →  test script  →  workflow  →  PR (red)
oras-sablonas     oras-kartojimas   gh repo clone   ribu-testas.sh   oras.yml      ↓
                                                                              fix + push
                                                                                  ↓
                                                                             PR (green) → merge → pull main
```

| Task | What it really tests |
|---|---|
| 1. Predict the script | read `bilietas.sh` mentally: `[[ ]]`, `-lt`/`-le`, exit codes, fork/template/clone |
| 2. Repo from template | "Use this template", `gh repo clone`, find the bug in `oras.sh`, commit, push to `main` |
| 3. Fix the test | a test that reports an error must **exit 1**; add an exit-code check |
| 4. Finish the workflow | `on: push + pull_request`, second job with checkout, third job with `needs` |
| 5. Red → green PR | branch → push → PR → read the failed log → fix → push → merge → `git pull` |

**Expected end state** (the PDF's own "Pasitikrink"):

- `oras.sh`: `-lt 0` → Šalta, `-le 15` → Vėsu, else Šilta; no argument → usage to stderr, `exit 2`.
- `oras-testas.sh`: `Pavyko: 3 iš 3`, exit 0.
- `ribu-testas.sh`: all ✅ and exit 0 when correct; ❌ + exit 1 when the boundary is broken; **no** success message on failure.
- `.github/workflows/oras.yml`: both events; jobs `testai`, `ribu-testai`, `diegimas` (needs both); no `TODO` left.
- The PR: first red on `ribu-testai` (others green/skipped), then all green, merged.

---

## 2. Twelve facts that explain everything

1. A **workflow** is a YAML file in `.github/workflows/`; it runs on a **runner** when an **event** matches `on:`.
2. A workflow has **jobs**; jobs run **in parallel by default**, each on its **own fresh machine**.
3. A job has **steps**; steps run **in order** on the same machine.
4. A step is either `uses:` (an action) or `run:` (a shell command).
5. A fresh machine has **no repo files** → every job needs `actions/checkout`.
6. `working-directory: failai` = "run this command as if I did `cd failai` first".
7. `needs: [a, b]` = wait for both; if a needed job fails, the dependent job is **skipped**.
8. A step is **green only if its command exits 0**; non-zero → step red → job red.
9. A script's exit code = `exit N`, or the code of its **last command**.
10. `$( )` captures **stdout only**; stderr needs `2>&1` or `2>/dev/null`.
11. `$(( ))` **computes a number**; `$( )` **runs a command**.
12. `push` and `pull_request` are two different events → the same checks can appear **twice**.

---

## 3. How to read things

### 3.1 How to read a workflow file

Read top to bottom and ask four questions:

1. **What is it called?** `name:`
2. **When does it run?** `on:` — `push`, `pull_request`, `workflow_dispatch`, `schedule`…
3. **What work exists?** `jobs:` — each key is a job id; `runs-on:` says which machine.
4. **How does each job do it?** `steps:` — `uses:` = action, `run:` = shell command;
   `working-directory:` = folder; `needs:` = what it waits for.

```yaml
jobs:
  ribu-testai:                 # ← job id (what needs: refers to)
    runs-on: ubuntu-latest     # ← fresh Linux machine
    steps:                     # ← ordered list
      - uses: actions/checkout@v6      # 1. fetch repo files
      - name: Paleisti ribų testą     # 2. label
        run: ./ribu-testas.sh         #    the command
        working-directory: failai     #    run it inside failai/
```

Indentation tells you the level: same column = same level. A job id that starts one
column deeper is **not a job** — it became a child of the job above.

### 3.2 How to read a bash script

Scan for these five things, in this order:

1. **Shebang** `#!/usr/bin/env bash` — how it is launched.
2. **Argument guard** `if [[ $# -ne 1 ]]; then … exit 2; fi` — what happens with no argument.
3. **The decision chain** `if / elif / else` — which branch each input takes; note `-lt` vs `-le`.
4. **Counters** `KLAIDA=$((KLAIDA + 1))` — how failures are tracked.
5. **The last line** — this is the script's exit code unless an `exit N` ran earlier.

If the last line is an `echo`, the script **always exits 0** — that is the bug you fix
in task 3.

### 3.3 How to read `oras.sh` (the program under test)

```bash
if [[ $# -ne 1 ]]; then echo "Naudojimas: $0 TEMPERATURA" >&2; exit 2; fi
if   [[ $1 -le 0  ]]; then echo "Šalta"      # template bug: should be -lt 0
elif [[ $1 -le 15 ]]; then echo "Vėsu"
else                     echo "Šilta"; fi
```

Requirements (README): below 0 → Šalta; 0…15 inclusive → Vėsu; above 15 → Šilta.

| Input | Template (buggy `-le 0`) | Correct (`-lt 0`) |
|---|---|---|
| `-5` | Šalta | Šalta |
| `0` | **Šalta ✗** | Vėsu |
| `15` | Vėsu | Vėsu |
| `16` | Šilta | Šilta |
| none | usage → stderr, exit 2 | same |

With the task-3 bug (`-lt 15`): `15` → **Šilta ✗** (should be Vėsu), `16` → Šilta ✓.

### 3.4 How to read `bilietas.sh` (task 1)

```bash
if [[ $# -ne 1 ]]; then echo "Naudojimas: $0 AMZIUS" >&2; exit 2; fi
if   [[ $1 -lt 7  ]]; then echo "Nemokamai"
elif [[ $1 -le 18 ]]; then echo "Su nuolaida"
else                      echo "Pilna kaina"; fi
```

| Run | `$#` | Branch taken | Output | Exit code |
|---|---|---|---|---|
| `6` | 1 | `6 -lt 7` true | `Nemokamai` | 0 |
| `7` | 1 | `-lt 7` false, `7 -le 18` true | `Su nuolaida` | 0 |
| `18` | 1 | `18 -le 18` true | `Su nuolaida` | 0 |
| `19` | 1 | both false | `Pilna kaina` | 0 |
| none | 0 | guard hits | `Naudojimas: ./bilietas.sh AMZIUS` (stderr) | **2** |

### 3.5 How to read a CI log

Read from the **bottom up**:

1. Last lines: `##[error]Process completed with exit code 1.` → the step failed.
2. Above it: the failing step's output — your `❌ 15: laukta Vėsu, gauta Šilta`.
3. Above that: `##[group]Run ./ribu-testas.sh` → which step and which command.
4. The job name in the left column: `ribu-testai` → which job.
5. `gh run view --log-failed` shows only (1)–(3).

What each status means: **success** (all steps 0), **failure** (a step non-zero),
**skipped** (its `if` was false or a `needs` job failed), **cancelled** (someone stopped it),
**queued/in progress** (waiting/running).

### 3.6 How to read the PR checks box

```
Oro testai / testai (push)                 ✓  12s
Oro testai / ribu-testai (push)            ✗  10s
Oro testai / diegimas (push)               ⏭  skipped
Oro testai / testai (pull_request)         ✓  11s
Oro testai / ribu-testai (pull_request)    ✗  9s
Oro testai / diegimas (pull_request)       ⏭  skipped
```

Format: `workflow / job (event)`. Two groups = two events. `diegimas` skipped =
`needs` failed. After the fix, every line is ✓.

### 3.7 How to read command output

**`git remote -v`**

```
origin  https://github.com/YOU/oras-kartojimas.git (fetch)
origin  https://github.com/YOU/oras-kartojimas.git (push)
```
`origin` must be **your** repo; `upstream` would be the original after a fork. Only
`origin` = you used the template correctly.

**`git status`**

```
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```
Line 1 = current branch; line 2 = relation to upstream (ahead/behind/diverged);
below = staged / unstaged / untracked files.

**`git branch -vv`**

```
* main   1a2b3c4 [origin/main] Fix boundary
  fix    9f8e7d6 [origin/fix: ahead 2] WIP
```
`[origin/main]` = upstream exists; `ahead 2` = 2 commits not pushed.

**`ls -l`**

```
-rwxr-xr-x  1 user group  312 Dec 17 10:00 ribu-testas.sh
```
`-` file / `d` dir / `l` link; then owner `rwx`, group `r-x`, others `r-x`. Missing `x`
= `Permission denied` when you run `./file`.

**`gh run list`**

```
STATUS  TITLE         WORKFLOW     BRANCH          EVENT  ID          ELAPSED
✓       Fix boundary  Oro testai   main            push   1234567890  45s
X       Break it      Oro testai   my-branch       push   1234567891  38s
```
`✓` success, `X` failure, `-` skipped/cancelled; newest at the top; `EVENT` tells you
which trigger produced it.

### 3.8 How to read an error message

Read the **last line first**, then work backwards:

1. What command failed? (usually quoted at the start)
2. What file/folder does it name?
3. What code/number is mentioned? (`exit code 1`, `403`, `126`, `127`)
4. Which of the classic causes fits? (permission, path, argument count, syntax)

Examples decoded:

| Message | Meaning |
|---|---|
| `bash: ./x.sh: Permission denied` | no execute bit (code 126) |
| `bash: ./x.sh: No such file or directory` | wrong folder or wrong name |
| `bash: x: command not found` | typo, or missing `./` (code 127) |
| `integer expression expected` | `-lt`/`-le` got an empty or non-numeric value |
| `unary operator expected` | `[ $x … ]` with empty `x` — quote it |
| `syntax error near unexpected token 'fi'` | missing `then`, or unbalanced `if` |
| `unexpected EOF while looking for matching '"'` | unclosed quote |
| `bad interpreter: No such file or directory` | CRLF endings / wrong shebang |
| `fatal: not a git repository` | you are outside the repo folder |
| `fatal: The current branch X has no upstream branch` | first push needs `-u` |
| `Updates were rejected because the remote contains work…` | remote is ahead → `git pull` (or `--rebase`) first |
| `CONFLICT (content): Merge conflict in …` | both sides changed the same lines |
| `remote: Permission denied … 403` | wrong account, or `origin` is not yours |
| `could not read Username` / `Authentication failed` | not logged in → `gh auth login` |
| `yaml: mapping values are not allowed in this context` | tabs or `: ` in an unquoted value |
| `Anchors are not currently supported` | anchors on an old runner/GHES |

---

## 4. What each thing will do (predict the effect)

| You do this | What happens |
|---|---|
| `on: push` only | runs on every branch push; checks are **not** attached to PRs |
| add `pull_request` | the same checks also run for PR activity → each check shows twice |
| `on: pull_request: branches: [main]` | only PRs targeting `main` |
| `needs: [testai, ribu-testai]` | `diegimas` starts only after both succeed; skipped if one fails |
| `working-directory: failai` | the `run:` command executes inside `failai/` |
| `uses: actions/checkout@v6` | the repo files appear on the runner |
| omit `checkout` | scripts are missing → `No such file or directory` |
| `run: ./ribu-testas.sh` and the script exits 1 | step fails, job red, dependent jobs skipped |
| `run:` script exits 0 despite ❌ | step green — CI lies |
| `if: failure()` | the step runs only when something before it failed |
| `continue-on-error: true` | a failure here does not fail the job |
| `git push -u origin BR` | creates the remote branch and links it; later `git push` is enough |
| `git push` on a branch without upstream | error `has no upstream branch` |
| `gh pr create --fill` | opens a PR from the current branch into the base branch |
| `gh pr merge --merge` | merges with a merge commit (if checks pass and no protection blocks) |
| `gh run rerun --failed` | re-runs only the failed jobs of that run |
| `chmod +x` without commit | works locally, **not** in CI |
| `sed -i 's/-le 15/-lt 15/'` | 15 now falls through to `Šilta` → boundary test fails |
| `git switch main && git pull` | local main gets the merged commits |
| `git clone` someone's repo | you can read it; you **cannot** push to it (403) |
| "Use this template" | new independent repo, fresh history, only `origin` → you |
| fork | linked copy; `origin` → you, `upstream` → original; you can PR back |
| `2>/dev/null` | stderr disappears (e.g. the usage text) |
| `cmd \|\| KODAS=$?` | if `cmd` fails, `KODAS` gets its exit code; the line itself succeeds |
| `[[ $KLAIDA -eq 0 ]]` as last line | script exits 0 when no errors, 1 otherwise |
| `KLAIDA=$((KLAIDA + 1))` | numeric increment |
| `GAUTA=$(./oras.sh 15)` | `GAUTA` = the word printed on **stdout** |

---

## 5. Problem catalog

### 5.1 Script / bash

| Symptom | Cause | Fix |
|---|---|---|
| `Permission denied` | no `+x` | `chmod +x failai/ribu-testas.sh` → commit → push |
| `No such file or directory` | wrong folder / name | `cd failai`; in workflow add `working-directory` + `checkout` |
| `command not found` | typo or missing `./` | `./oras.sh`, not `oras.sh` |
| `integer expression expected` | `-lt` with empty value | guard `$#`, or default `${1:-0}` |
| `unary operator expected` | unquoted var in `[ ]` | use `[[ ]]` or quote |
| `syntax error … 'fi'` | missing `then`/`fi` | fix the structure |
| `unbound variable` | `set -u` + missing arg | check `$#` first |
| `bad interpreter` | CRLF or wrong shebang | `sed -i 's/\r$//'`; keep `#!/usr/bin/env bash` |
| `Šilta` compared unequal to `Šilta` | different encoding / invisible char | keep UTF-8; `cat -A file` to inspect |
| test prints ❌ but exits 0 | `echo` is the last command | end with `[[ $KLAIDA -eq 0 ]]` |
| success message after a failure | message not conditional | wrap in `if [[ $KLAIDA -eq 0 ]]` |
| only the first failure shown | `set -e` | remove it in tests |
| `$#` check does the wrong thing | it counts **your** script's args | capture the code with `\|\| KODAS=$?` |
| `GAUTA` empty when no argument | usage went to stderr | `2>/dev/null`, or `2>&1` if you want it |
| counter never changes | `KLAIDA=0` inside the loop | initialise once, outside |
| `((N++))` kills the script | returns 1 when `N` was 0 under `set -e` | `N=$((N+1))` |

### 5.2 Workflow / YAML

| Symptom | Cause | Fix |
|---|---|---|
| workflow never runs | wrong folder or `on:` mismatch | `.github/workflows/*.yml`; add the event |
| job missing in the PR | file not pushed, or job mis-indented | push `oras.yml`; align job ids under `jobs:` |
| `No such file or directory` in CI | no checkout, or no `working-directory` | add both |
| `Permission denied` in CI | `+x` not committed | `chmod +x`, commit, push |
| `yaml: mapping values are not allowed` | tab, or `: ` in unquoted string | spaces; quote the string |
| `Unexpected value 'x'` | unknown key at that level | check the key name/indent |
| job shows **skipped** | a `needs` job failed, or `if` false | expected; fix the needed job |
| job red instantly, no steps | YAML error | `actionlint`, or run the YAML through a parser |
| checks appear twice | two events (`push` + `pull_request`) | normal |
| `needs` typo (`needs: testai, ribu-testai`) | list syntax | `needs: [testai, ribu-testai]` |
| workflow runs on every push to every branch | no filters | add `branches:` / `paths:` |
| old runs pile up | no concurrency | `concurrency` + `cancel-in-progress: true` |
| secrets empty in a fork PR | forks get no secrets | expected; use `pull_request_target` only with care |

### 5.3 git / GitHub

| Symptom | Cause | Fix |
|---|---|---|
| `has no upstream branch` | new branch never pushed | `git push -u origin BRANCH` |
| `403` / `Permission denied` on push | `origin` is not your repo, or wrong account | `git remote -v`; `git remote set-url origin …`; `gh auth status` |
| `Updates were rejected` | remote has commits you don't | `git pull` (or `git pull --rebase`) then push |
| `CONFLICT … Merge conflict` | both sides edited the same lines | edit, `git add`, `git commit`; or `git merge --abort` |
| `fatal: not a git repository` | wrong folder | `cd` into the repo |
| wrong branch | forgot to switch | `git switch -c …` / `git switch main` |
| PR has no checks | workflow not on the branch, or no matching event | push the workflow file; add `pull_request` |
| can't merge PR | checks red, or branch protection | make it green; `gh pr merge --merge` |
| merge button missing | no write access, or checks still running | wait / ask the owner |
| `gh: command not found` | not installed | install GitHub CLI |
| `gh` says not logged in | no auth | `gh auth login` |
| local `main` behind after merge | didn't pull | `git switch main && git pull` |

---

## 6. Fork vs template vs clone

| Situation | Use | What you get |
|---|---|---|
| Suggest a fix to someone else's project | **fork** | your own copy, linked to the original; `origin` = you, `upstream` = original; open a PR back |
| Start your own project from a ready example | **Use this template** | brand-new independent repo, fresh history, only `origin` = you |
| Have your GitHub repo on your computer | **clone** | local copy with history; `origin` = where you cloned from; you can push only if you have write access |

Task 1's three answers: **fork**, **template**, **clone**.

---

## 7. The red → green PR cycle, step by step

| Step | Command | What happens |
|---|---|---|
| 1 | `git switch -c NAME-kartojimas` | new local branch |
| 2 | commit broken `oras.sh` + new test + workflow | local commits |
| 3 | `git push -u origin NAME-kartojimas` | branch appears on GitHub; **push** event runs the checks |
| 4 | `gh pr create --fill` | PR opened; **pull_request** event runs the checks again |
| 5 | `gh pr checks --watch` | `testai` ✓, `ribu-testai` ✗, `diegimas` skipped (twice each) |
| 6 | `gh run view --log-failed` | you see `❌ 15: laukta Vėsu, gauta Šilta` |
| 7 | fix `-lt 15` → `-le 15`, run both tests locally | local green |
| 8 | commit + `git push` | PR updates automatically; checks re-run |
| 9 | `gh pr checks --watch` | all three ✓ |
| 10 | `gh pr merge --merge` | PR merged into `main` |
| 11 | `git switch main && git pull` | local main now has everything |

Why `diegimas` is *skipped* and not *failed*: a `needs` dependency failed, so GitHub
does not start it. Why two entries per job: two events (`push`, `pull_request`).

---

## 8. Numbers, names and strings to memorize

| Thing | Value |
|---|---|
| Template repo | `dkoncius/oras-sablonas` |
| Your repo | `oras-kartojimas` (Public) |
| Branch | `YOURNAME-kartojimas` |
| Folder with scripts | `failai/` |
| Program | `failai/oras.sh` |
| Existing test | `failai/oras-testas.sh` |
| New test | `failai/ribu-testas.sh` |
| Workflow | `.github/workflows/oras.yml` |
| Jobs | `testai`, `ribu-testai`, `diegimas` |
| Action | `actions/checkout@v6` |
| Runner | `ubuntu-latest` |
| Events | `push`, `pull_request` |
| Usage error code | `2` |
| Test failure code | `1` |
| Success code | `0` |
| Boundaries | `< 0` Šalta · `0…15` Vėsu · `> 15` Šilta |
| Ticket boundaries | `< 7` free · `7…18` discounted · `> 18` full price |
| Test arguments | `-5`, `0`, `20` (oras-testas) · `15`, `16`, no-arg (ribu-testas) |
| Broken variants | `-le 0` → `-lt 0` (task 2) · `-le 15` → `-lt 15` (task 3) |

---

## 9. Lithuanian → English (words you will see)

| Lithuanian | English |
|---|---|
| failai | files (folder) |
| oras | weather |
| šablonas | template |
| šaka | branch |
| klaida | error |
| pavyko | succeeded |
| laukta / gauta | expected / got |
| baigimo kodas | exit code |
| įtrauka | indentation |
| vykdymo teisės | execute permissions |
| raudonas / žalias | red / green |
| sujungti | merge |
| diegimas | deployment |
| išsiųsti | push |
| Naudojimas | Usage |
| Šalta / Vėsu / Šilta | Cold / Cool / Warm |
| Nemokamai / Su nuolaida / Pilna kaina | Free / Discounted / Full price |
| be argumento | without an argument |
| riba / ribų patikra | boundary / boundary check |

---

## 10. Last-minute checklist

Before the exam, make sure you can answer these without looking:

- [ ] What makes a CI step red? → non-zero exit code.
- [ ] Where does a script's exit code come from? → `exit N` or the last command.
- [ ] Why must a test's success message be conditional? → otherwise `echo` exits 0 and CI is green.
- [ ] Why `KODAS=0; ./oras.sh 2>/dev/null \|\| KODAS=$?`? → capture the code without aborting; hide stderr.
- [ ] Why not `$#` for the no-argument check? → it counts the *test's* arguments.
- [ ] Why does every job need `actions/checkout`? → each job is a fresh machine.
- [ ] What does `working-directory: failai` do? → runs the command inside `failai/`.
- [ ] What does `needs: [a, b]` do? → waits for both; skipped if one fails.
- [ ] Why do checks appear twice? → `push` + `pull_request`.
- [ ] First push of a new branch? → `git push -u origin BRANCH`.
- [ ] Push gives 403? → `git remote -v`; `origin` must be your repo.
- [ ] `Permission denied` in CI? → `chmod +x`, commit and push the mode bit.
- [ ] Fork / template / clone for: contribute, start from example, work locally? → fork / template / clone.
- [ ] After merging the PR? → `git switch main && git pull`.

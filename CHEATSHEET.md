# GIANT CHEAT SHEET — bash · gh · git · workflows · tests

Everything from the practice test **5.1 GitHub Actions: kartojimas** (and the
`oras-sablonas` template it uses), compressed into quick tips.

Companion file: **[THEORY.md](THEORY.md)** — how to *read* scripts, workflows, logs
and error messages, plus every problem you can hit and what it will do.

> **The one rule everything hangs on:** a command that exits `0` = success = green.
> Anything non-zero = failure = red. A step is green only if its command exited `0`.

---

## 0. The 60-second emergency table

| Symptom | Fix |
|---|---|
| `bash: ./x.sh: Permission denied` | `chmod +x x.sh` → `git add x.sh` → commit → push (the bit must be *in the repo*) |
| `bash: ./x.sh: No such file or directory` | wrong folder: `cd failai`. In a workflow: `working-directory: failai` **and** `actions/checkout` |
| `fatal: The current branch X has no upstream branch` | `git push -u origin X` |
| `remote: Permission denied` / `403` on push | `git remote -v` → `origin` must be **your** repo |
| Test prints ❌ but the check is green | the test's **last command** must be the verdict: `[[ $KLAIDA -eq 0 ]]` |
| New job doesn't appear in the PR | `.github/workflows/oras.yml` not pushed, or job id mis-indented |
| `diegimas` shows **skipped** | a `needs` job failed — expected, not a bug |
| Every check appears **twice** | `on:` has both `push` and `pull_request` — expected |
| `yaml: mapping values are not allowed in this context` | tab used, or `: ` inside an unquoted string |
| `integer expression expected` | comparing an empty/non-numeric value with `-lt` |
| `unbound variable` | `set -u` active and `$1` used with no argument |
| `bad interpreter: No such file or directory` | CRLF line endings or wrong shebang → `sed -i 's/\r$//' x.sh` |
| `command not found` | typo, or you forgot `./` before a local script |
| Workflow doesn't run at all | file not in `.github/workflows/`, or `on:` doesn't match the event |

---

## 1. Bash — the language of the test scripts

### 1.1 Run / check / debug

```bash
./script.sh          # needs shebang + execute bit (+x)
bash script.sh       # interpreter given explicitly → no +x needed
bash -x script.sh    # trace: print every command as it runs (best debugger)
bash -n script.sh    # syntax check only, runs nothing
bash -e script.sh    # abort at first failing command (careful in tests!)
bash -c 'echo hi'    # one-liner
sh script.sh         # POSIX sh (dash on Debian/Ubuntu) – fewer features
source script.sh     # run in the CURRENT shell (also: . script.sh)
shellcheck script.sh # linter: quoting, [ ] misuse, unreachable code…
```

`set` options you will meet:

```bash
set -e            # exit on first error (errexit)
set -u            # error on unset variable (nounset)
set -o pipefail   # a pipeline fails if ANY part fails
set -x            # trace
set -euo pipefail # the usual "strict mode" combo
set +x            # turn an option off
```

### 1.2 Variables, quoting, expansion

```bash
VAR=value                 # NO spaces around =
VAR="$1"                  # always quote
echo "$VAR"               # safe with spaces/newlines
echo $VAR                 # word-splitting + globbing risk
echo '$VAR'               # single quotes: literal text, no expansion
echo "${VAR}s"            # braces when letters follow the name
VAR2=$VAR                 # copy
export VAR=value          # visible to child processes
VAR=value ./script.sh     # only for that one command
readonly VAR=1            # cannot be changed afterwards
unset VAR                 # remove
declare -i N=0            # integer variable
echo "${#VAR}"            # length
echo "${VAR:0:3}"         # substring (first 3 chars)
echo "${VAR/old/new}"     # replace first match
echo "${VAR//old/new}"    # replace all
echo "${VAR%.sh}"         # strip suffix   (file.sh → file)
echo "${VAR#path/}"       # strip prefix
echo "${1:-0}"            # default if unset OR empty  ← handy for args
echo "${1-0}"             # default only if unset
echo "${VAR:?trūksta}"    # abort with message if unset/empty
```

### 1.3 Special variables

| Var | Meaning | With `./bilietas.sh 6` |
|---|---|---|
| `$0` | script name as invoked | `./bilietas.sh` |
| `$1`, `$2`, … `${10}` | arguments (braces from 10) | `6` |
| `$#` | **number** of arguments | `1` |
| `$@` | all arguments, separate words | `6` |
| `$*` | all arguments as one word | `6` |
| `$?` | exit code of the previous command | – |
| `$$` | PID of this shell | – |
| `$!` | PID of last background job | – |
| `$-` | active shell options | – |
| `$PWD`, `$HOME`, `$USER`, `$PATH` | environment | – |

### 1.4 Substitution & arithmetic

```bash
OUT=$(command)             # capture STDOUT only
OUT=$(command 2>&1)        # capture stdout + stderr
OUT=`command`              # old backtick form (avoid)

N=$((N + 1))               # arithmetic expansion → number
N=$((N+1))                 # spaces optional
N=$((N * 2 + 1))
((N++))                    # arithmetic command (exit status = 1 if result is 0!)
((N += 1))
let "N = N + 1"
echo $((PAVYKO + KLAIDA))  # compute inside a string
```

| `$( )` | `$(( ))` |
|---|---|
| runs a **command**, gives its output | evaluates **math**, gives a number |
| `GAUTA=$(./oras.sh 15)` | `KLAIDA=$((KLAIDA + 1))` |

> Exam trap: `PAVYKO=2; PAVYKO=$((PAVYKO + 1))` → `PAVYKO` is **3**, not the text `PAVYKO+1`.

### 1.5 Tests (`[[ ]]`)

```bash
if [[ condition ]]; then ...; elif [[ ... ]]; then ...; else ...; fi
```

| Numeric | Meaning | | String | Meaning |
|---|---|---|---|---|
| `-eq` | equal | | `==` / `=` | equal |
| `-ne` | not equal | | `!=` | not equal |
| `-lt` | less than | | `-z` | empty string |
| `-le` | ≤ | | `-n` | non-empty |
| `-gt` | greater than | | `=~` | regex match |
| `-ge` | ≥ | | `<` `>` | lexicographic |

| File test | True when |
|---|---|
| `-e path` | exists |
| `-f file` | exists and is a regular file |
| `-d dir` | is a directory |
| `-r` / `-w` / `-x` | readable / writable / executable |
| `-s file` | exists and is not empty |

```bash
[[ $# -ne 1 ]]              # arg count is not 1
[[ $1 -lt 7 ]]              # number < 7
[[ $1 -le 18 ]]             # number ≤ 18
[[ "$GAUTA" == "Vėsu" ]]    # string equality (quote both sides)
[[ -z "$GAUTA" ]]           # empty
[[ -x ./oras.sh ]]          # executable?
[[ $1 =~ ^-?[0-9]+$ ]]      # regex: integer
[[ $a -lt 7 && $b -gt 3 ]]  # && || ! and parentheses work inside [[ ]]
if (( N > 5 )); then ...    # arithmetic condition
```

`[[ ]]` (bash) vs `[ ]` (POSIX): prefer `[[ ]]` — no word splitting, `&&`/`||` built in, no escaping of `<`/`>`. With `[ ]` you **must** quote variables: `[ "$x" -lt 7 ]`.

### 1.6 Exit codes

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | general failure (test found errors) |
| `2` | wrong usage / misuse (the exam's "no argument" code) |
| `126` | found but not executable (Permission denied) |
| `127` | command not found |
| `128+n` | killed by signal n (`130` = Ctrl-C, `137` = SIGKILL/OOM) |

```bash
exit 2                # end the script with code 2 right now
echo $?               # code of the previous command
cmd || echo "failed"  # run right side only if cmd FAILED
cmd && echo "ok"      # run right side only if cmd SUCCEEDED
KODAS=0
./oras.sh 2>/dev/null || KODAS=$?   # capture a failure code safely
echo "${PIPESTATUS[@]}"             # codes of every stage in a pipeline
```

**Where a script's code comes from:** `exit N` if it runs, otherwise the exit code of
the **last command**. So a script ending in `echo "…pavyko"` always exits `0` — the
exact bug you fix in task 3.

### 1.7 Redirection & pipes

```bash
cmd > file          # stdout → file (overwrite)
cmd >> file         # stdout → file (append)
cmd < file          # stdin from file
cmd 2> file         # stderr → file
cmd 2>> file        # stderr → file (append)
cmd &> file         # both → file (bash)
cmd > file 2>&1     # both → file (portable; order matters!)
cmd 2>/dev/null     # throw stderr away
cmd > /dev/null 2>&1  # throw everything away
echo "klaida" >&2   # print to stderr  ← the usage message in oras.sh
cmd1 | cmd2         # pipe stdout → stdin
cmd1 |& cmd2        # pipe stdout AND stderr (bash)
cmd | tee log.txt   # show and save
cmd | tee -a log.txt
cmd <<< "text"      # here-string: "text" as stdin
cat <<'EOF'         # here-doc (quoted = no expansion)
line 1
EOF
cat <<EOF           # here-doc with $VAR expansion
hello $USER
EOF
```

### 1.8 Control flow

```bash
if [[ ... ]]; then ...; fi
for n in 1 2 3; do echo "$n"; done
for n in $(seq -5 20); do ...; done       # -5 … 20
for n in {1..10}; do ...; done            # brace expansion
for n in {0..20..5}; do ...; done         # step 5
for f in failai/*.sh; do echo "$f"; done
for f in "$@"; do echo "$f"; done         # all arguments
while read -r line; do echo "$line"; done < file.txt
while IFS= read -r line; do ...; done < file      # keep leading spaces
until [[ -f done.txt ]]; do sleep 1; done
case "$1" in
  6|7)  echo "mažas" ;;
  *)    echo "kitas" ;;
esac
break; continue
```

### 1.9 Functions & arrays

```bash
tikrinti() {            # function definition
  local apr="$1"        # local variable
  echo "$apr"
}
tikrinti "15"           # call

arr=(a b c)             # array
echo "${arr[0]}"        # first element
echo "${arr[@]}"        # all elements
echo "${#arr[@]}"       # count
arr+=("d")              # append
for x in "${arr[@]}"; do echo "$x"; done
```

### 1.10 Text & file tools worth knowing

| Command | Use |
|---|---|
| `echo "x"` / `printf '%s\n' "x"` | print (`printf` is safer: no `-n`/backslash surprises) |
| `cat file` | show file |
| `head -n 5 file` / `tail -n 5 file` / `tail -f log` | first/last lines, follow |
| `wc -l file` | count lines (`-w` words, `-c` bytes) |
| `grep -n "TODO" file` | search with line numbers (`-i` ignore case, `-v` invert, `-r` recursive, `-E` regex, `-q` quiet, `-c` count, `-w` whole word) |
| `sed -n '5p' file` | print line 5 |
| `sed 's/sena/nauja/g' file` | replace (print), `sed -i 's/…/…/g' file` edits in place |
| `sed -i 's/\r$//' file` | strip Windows line endings |
| `awk '{print $1}' file` | first column; `awk -F: '{print $2}'`; `awk 'NR==3'` |
| `sort` / `sort -n` / `sort -u` | sort (numeric / unique) |
| `sort \| uniq -c` | count duplicates |
| `cut -d: -f2` | column 2 split on `:` |
| `tr a-z A-Z` / `tr -d '\r'` | translate / delete chars |
| `diff a b` / `diff -u a b` | compare files |
| `find . -name '*.sh'` | find files (`-type f`, `-type d`, `-exec … {} \;`) |
| `find . -name '*.sh' -print0 \| xargs -0 chmod +x` | safe bulk action |
| `ls -l` / `ls -la` | list with permissions |
| `stat file` / `file file` | metadata / file type (shows CRLF, UTF-8) |
| `pwd` / `basename $0` / `dirname $0` | where am I, name parts |
| `du -sh dir` / `df -h` | sizes |
| `date` / `date +%F` | time |
| `sleep 2` / `timeout 10 cmd` | wait / kill after N seconds |
| `watch -n 2 'gh run list'` | repeat a command |
| `command -v gh` / `which gh` / `type gh` | is it installed? |
| `env` / `printenv` / `export` | environment |
| `xargs` | build command lines from stdin |
| `md5sum file` / `sha256sum file` | checksums |
| `man cmd` / `cmd --help` / `tldr cmd` | help |

### 1.11 Permissions

```bash
chmod +x failai/ribu-testas.sh     # add execute (the fix for Permission denied)
chmod u+x file                     # only for owner
chmod 755 file                     # rwxr-xr-x
chmod 644 file                     # rw-r--r--
chmod -x file                      # remove execute
ls -l file                         # -rwxr-xr-x  owner group size date name
ls -ld dir                         # the directory itself
umask                              # default mask for new files
```

Git stores the bit — check and fix:

```bash
git ls-files -s failai/ribu-testas.sh     # 100755 = executable, 100644 = not
git update-index --chmod=+x failai/ribu-testas.sh   # set it without touching the file
```

> CI checks out a **fresh** copy: if `+x` was never committed, the workflow fails with
> `Permission denied` even though it works on your machine.

### 1.12 Encoding & line endings

```bash
file failai/oras.sh                 # "UTF-8 Unicode text" / "with CRLF line terminators"
sed -i 's/\r$//' failai/oras.sh     # CRLF → LF
dos2unix failai/oras.sh             # same thing, if installed
iconv -f ISO-8859-13 -t UTF-8 in > out   # convert encoding
locale                              # current locale (UTF-8 needed for Š/Ž/Ė)
```

The test compares Lithuanian words (`Šalta`, `Vėsu`, `Šilta`) — keep files **UTF-8**
and **LF** endings, and copy the words exactly (they are byte-compared).

### 1.13 One-liners that save time

```bash
# run the program over a range and see the boundary
for n in $(seq -5 20); do printf '%s -> ' "$n"; ./oras.sh "$n"; done

# run a script for many arguments and show exit codes
for n in 6 7 18 19; do bash bilietas.sh "$n"; echo "  kodas: $?"; done

# run both tests, stop on first failure
./oras-testas.sh && ./ribu-testas.sh

# make executable only if it isn't
[[ -x ribu-testas.sh ]] || chmod +x ribu-testas.sh

# create a file in one shot (no editor)
cat > failai/ribu-testas.sh <<'EOF'
#!/usr/bin/env bash
echo "hello"
EOF

# quick in-place edit
sed -i 's/-le 15/-lt 15/' failai/oras.sh

# does the workflow still contain TODOs?
grep -n 'TODO' .github/workflows/oras.yml

# stage, commit, push in one line
git add -A && git commit -m "Fix boundary" && git push

# is the YAML valid?
ruby -ryaml -e 'YAML.load_file(".github/workflows/oras.yml")'
python3 -c 'import yaml,sys; yaml.safe_load(open(".github/workflows/oras.yml"))'
actionlint                                   # the proper linter, if installed

# find every shell script and syntax-check it
for f in failai/*.sh; do bash -n "$f" && echo "ok $f"; done
```

### 1.14 Interactive shortcuts

| Key / expansion | Effect |
|---|---|
| `!!` | repeat the last command |
| `!$` | last argument of the previous command |
| `!git` | last command starting with `git` |
| `Ctrl+R` | search history |
| `Ctrl+A` / `Ctrl+E` | start / end of line |
| `Ctrl+U` / `Ctrl+K` / `Ctrl+W` | clear to start / end / previous word |
| `Alt+.` | insert last argument |
| `Tab` | complete file/command names |
| `cd -` | previous directory |
| `history` | list history |

Handy aliases for the exam (put them in `~/.bashrc`):

```bash
alias gs='git status'
alias gl='git log --oneline --graph --decorate -10'
alias ga='git add -A'
alias gp='git push'
alias rl='gh run list --limit 5'
alias rc='gh pr checks --watch'
pushall() { git add -A && git commit -m "$1" && git push; }   # pushall "message"
```

### 1.15 Bash pitfalls (the ones that bite in this exam)

| Pitfall | What happens | Right way |
|---|---|---|
| `VAR = value` | `VAR: command not found` | `VAR=value` |
| `[[$a -eq 1]]` | syntax error | `[[ $a -eq 1 ]]` (spaces) |
| `[ $x -lt 7 ]` with empty `x` | `unary operator expected` | `[ "$x" -lt 7 ]` or use `[[ ]]` |
| comparing numbers with `==` | works by luck, breaks on `08` etc. | `-eq` |
| `echo` as the last line of a test | always exit 0 → CI green | `[[ $KLAIDA -eq 0 ]]` |
| `set -e` in a test script | stops at the first failed check | don't; count errors instead |
| `GAUTA=$(./oras.sh)` no arg | `GAUTA` is **empty** (usage went to stderr) | `2>/dev/null` when you only want the code |
| `$#` inside the test | counts the **test's** arguments | capture `./oras.sh`'s code with `\|\| KODAS=$?` |
| `for f in $(ls)` | breaks on spaces/newlines | `for f in failai/*.sh` |
| `read` without `-r` | backslashes eaten | `read -r` |
| `((N++))` when `N=0` | returns exit status **1** → aborts under `set -e` | `N=$((N+1))` |
| `cmd1 && cmd2 \|\| cmd3` | `cmd3` also runs when `cmd2` fails | use `if` |
| CRLF file | `bad interpreter` | `sed -i 's/\r$//'` |

---

## 2. gh — GitHub CLI

`gh` talks to github.com from the terminal. `git` = commits, `GitHub` = the site,
`gh` = the bridge.

### 2.1 Auth

```bash
gh auth login              # interactive (browser or token)
gh auth status             # who am I, which scopes
gh auth token              # print the token (careful!)
gh auth setup-git          # let git use gh's credentials
gh auth refresh -s workflow
gh auth switch             # change account
gh auth logout
```

### 2.2 `gh repo`

```bash
gh repo view OWNER/NAME                       # human summary
gh repo view dkoncius/oras-sablonas --json isTemplate,visibility
# → {"isTemplate":true,"visibility":"PUBLIC"}     ← the teacher's check
gh repo view --web                            # open in browser

gh repo clone YOURNAME/oras-kartojimas        # clone (exam hint)
gh repo clone OWNER/NAME my-folder

gh repo create NAME --public --clone          # new empty repo + clone
gh repo create NAME --private
gh repo create NAME --source . --push         # from the current folder
gh repo create NAME --template OWNER/TEMPLATE --public --clone   # from a template

gh repo fork OWNER/NAME --clone               # fork + clone your fork
gh repo list                                 # your repos
gh repo rename NEW-NAME
gh repo delete OWNER/NAME
gh repo set-default OWNER/NAME                # which repo "gh pr" etc. mean here
gh repo sync                                  # update a fork from upstream
gh browse                                     # open repo in browser
```

Useful `--json` fields: `name`, `owner`, `description`, `isFork`, `isTemplate`,
`visibility`, `defaultBranchRef`, `url`, `isPrivate`.

### 2.3 `gh run` (CI runs)

```bash
gh run list                         # recent runs: status, workflow, branch, event, id
gh run list --limit 20
gh run list --workflow oras.yml
gh run list --branch main
gh run list --status failure
gh run list --json databaseId,status,conclusion,event,headBranch

gh run view                         # latest run: jobs + statuses
gh run view 1234567890
gh run view --log                   # full log
gh run view --log-failed            # ONLY the failed steps   ← exam hint
gh run view --job 987654321         # one job
gh run view --web

gh run watch                        # follow until it finishes
gh run watch --exit-status          # exit non-zero if the run failed
gh run rerun 1234567890             # rerun everything
gh run rerun 1234567890 --failed    # only failed jobs
gh run cancel 1234567890
gh run download 1234567890          # download artifacts
```

Status column: `queued`, `in_progress`, `✓` success, `X` failure, `-` skipped/cancelled.

### 2.4 `gh pr` (Pull Requests)

```bash
gh pr create --fill                 # title/body from the commits  ← exam
gh pr create --title "Fix" --body "…"
gh pr create --base main --head my-branch --draft
gh pr list
gh pr view                          # current branch's PR
gh pr view 12 --web
gh pr status

gh pr checks                        # one-shot check status
gh pr checks --watch                # keep watching until done  ← exam hint
gh pr checks --watch --fail-fast    # stop at the first failure
gh pr checks --required

gh pr diff
gh pr checkout 12                   # check out the PR branch locally
gh pr merge --merge                 # merge commit                ← exam
gh pr merge --squash                # squash all commits into one
gh pr merge --rebase
gh pr merge --merge --delete-branch
gh pr merge --auto                  # merge when checks pass

gh pr close 12 / gh pr reopen 12
gh pr ready                         # draft → ready for review
gh pr review --approve
gh pr comment --body "…"
gh pr edit --title "…" --add-label bug
```

### 2.5 `gh workflow`

```bash
gh workflow list
gh workflow view oras.yml
gh workflow view oras.yml --yaml     # print the file as GitHub sees it
gh workflow run oras.yml             # needs `on: workflow_dispatch`
gh workflow run oras.yml -f temperature=15 --ref my-branch
gh workflow enable oras.yml / gh workflow disable oras.yml
```

### 2.6 Secrets & variables

```bash
gh secret list
gh secret set DEPLOY_TOKEN           # prompts for the value
echo "$TOKEN" | gh secret set DEPLOY_TOKEN --body -
gh secret delete DEPLOY_TOKEN
gh variable list
gh variable set NAME --body value
```

### 2.7 API + output control

```bash
gh api repos/OWNER/REPO/actions/runs --jq '.workflow_runs[0].conclusion'
gh api repos/{owner}/{repo} --jq '.default_branch'
gh api -X POST repos/OWNER/REPO/issues -f title="…" -f body="…"
gh api --paginate …

NO_COLOR=1 gh run list               # plain text
GH_PAGER=cat gh run view             # don't open a pager
gh alias set rl 'run list --limit 5' # your own shortcuts
gh config set git_protocol https
```

### 2.8 The exam's gh one-liners

```bash
gh repo clone YOURNAME/oras-kartojimas     # task 2
gh run list                                # task 2: top run must be ✓
gh pr create --fill                        # task 5
gh pr checks --watch                       # task 5: watch red → green
gh run view --log-failed                   # task 5: find the ❌ line
gh pr merge --merge                        # task 5: merge
```

---

## 3. git — the commands the exam touches

```bash
# --- inspect ---
git status              # what changed / what's staged / branch + upstream
git status -sb          # short version
git diff                # unstaged changes
git diff --staged       # staged changes
git log --oneline       # history
git log --oneline --graph --decorate --all
git show <sha>          # one commit
git branch              # local branches
git branch -vv          # + upstream info
git branch -a           # + remote branches
git remote -v           # fetch/push URLs  ← the 403 check

# --- change ---
git add file            # stage one file
git add .               # stage this folder
git add -A              # stage everything
git add -p              # stage interactively
git commit -m "msg"     # commit
git commit -am "msg"    # stage tracked changes + commit
git commit --amend      # fix the last commit
git restore file        # discard unstaged changes
git restore --staged f  # unstage
git reset --soft HEAD~1 # undo last commit, keep changes staged
git reset --hard HEAD~1 # undo last commit AND changes (dangerous)
git revert <sha>        # new commit that undoes an old one
git stash / git stash pop

# --- branches ---
git switch main         # go to main
git switch -c BRANCH    # create + switch
git switch -            # previous branch
git branch -d BRANCH    # delete (merged)
git branch -D BRANCH    # delete (unmerged, forced)
git branch -m NEW       # rename

# --- remote ---
git clone URL [dir]
git fetch origin        # download, don't touch files
git pull                # fetch + merge
git pull --rebase
git push                # upload (needs upstream)
git push -u origin BRANCH        # first push of a new branch ← exam
git push --force-with-lease     # safe force
git push origin --delete BRANCH
git remote add origin URL
git remote set-url origin URL    # fix a wrong remote ← 403 fix
git remote rename a b / git remote remove name

# --- merge ---
git merge BRANCH
git merge --abort
git rebase origin/main

# --- special ---
git ls-files -s                  # mode bits (100755 = executable)
git update-index --chmod=+x FILE # store the execute bit
git config --global user.name  "…"
git config --global user.email "…"
git config --list
git clean -n / git clean -fd     # remove untracked files
```

**Which command for which situation**

| I want to… | Command |
|---|---|
| bring my GitHub repo to my computer | `gh repo clone OWNER/NAME` / `git clone URL` |
| start a branch for the task | `git switch -c NAME-kartojimas` |
| save work | `git add -A && git commit -m "…"` |
| publish a new branch | `git push -u origin NAME-kartojimas` |
| publish later changes on it | `git push` |
| see where push/pull go | `git remote -v` |
| fix "no upstream branch" | `git push -u origin BRANCH` |
| fix push 403 | `git remote set-url origin https://github.com/YOU/REPO.git` |
| open a PR | `gh pr create --fill` |
| watch CI | `gh pr checks --watch` |
| read the failure | `gh run view --log-failed` |
| merge | `gh pr merge --merge` |
| update local main | `git switch main && git pull` |

---

## 4. Workflows — what every part does

### 4.1 Location, skeleton

Workflow files live in **`.github/workflows/*.yml`** (or `.yaml`). Nothing else counts.

```yaml
name: Oro testai
on:
  push:
  pull_request:

jobs:
  testai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai
```

Reading order: **name → on (when) → jobs (what) → steps (how)**.

### 4.2 Top-level keys (only these are allowed)

| Key | Purpose |
|---|---|
| `name` | display name in the Actions tab |
| `run-name` | display name of each *run* (can use `${{ github.actor }}` etc.) |
| `on` | triggers — required |
| `permissions` | what `GITHUB_TOKEN` may do |
| `env` | variables for all jobs/steps |
| `defaults` | default `run` settings (`shell`, `working-directory`) |
| `concurrency` | limit/cancel parallel runs |
| `jobs` | the jobs — required |

> Anything else at the top level (e.g. a holder key like `x-defaults:`) is rejected.

### 4.3 `on:` — triggers

```yaml
on: push                          # single
on: [push, pull_request]          # inline list (1 line, fastest to write)
on:
  push:                           # empty = every branch, every path
  pull_request:
  workflow_dispatch:              # manual "Run workflow" button
    inputs:
      temperatura:
        description: "Laipsniai"
        default: '15'
  schedule:
    - cron: '0 6 * * *'           # daily 06:00 UTC
  release:
    types: [published]
```

Filters:

```yaml
on:
  push:
    branches: [main]              # only these
    branches-ignore: [draft]
    paths: ['failai/**', '.github/workflows/oras.yml']
    paths-ignore: ['**.md']
    tags: ['v*']
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, closed]
```

| Event | Fires when |
|---|---|
| `push` | commits land on a branch/tag |
| `pull_request` | PR opened / new commits pushed / reopened (activity on the PR) |
| `pull_request_target` | same, but runs on the **base** branch with secrets (dangerous with untrusted code) |
| `workflow_dispatch` | you click Run / `gh workflow run` |
| `schedule` | cron |
| `release`, `issues`, `workflow_run`, `repository_dispatch`, … | other activity |

**Why the exam needs both `push` and `pull_request`:** with only `push`, the checks run
but aren't attached to the PR; adding `pull_request` makes them PR checks. Result: each
check is shown **twice** (once per event) — that is expected.

### 4.4 Job keys

| Key | Purpose |
|---|---|
| `runs-on` | runner label — **required** (e.g. `ubuntu-latest`) |
| `steps` | ordered list of steps — required (unless the job calls a reusable workflow) |
| `needs` | job ids to wait for: `needs: build` or `needs: [a, b]` |
| `if` | run this job only if true |
| `name` | display name (defaults to the job id) |
| `env` | variables for this job's steps |
| `strategy` | matrix + `fail-fast` + `max-parallel` |
| `timeout-minutes` | kill after N minutes (default 360) |
| `continue-on-error` | don't fail the workflow if this job fails |
| `outputs` | values other jobs can read via `needs.<job>.outputs.<name>` |
| `permissions` | token scope for this job |
| `environment` | GitHub environment (secrets, protection rules) |
| `concurrency` | per-job concurrency group |
| `defaults` | default `run` settings for this job |
| `container` | run the job inside a container image |
| `services` | side containers (DB, Redis…) |
| `uses` + `with` + `secrets` | call a **reusable workflow** |

### 4.5 Step keys

| Key | Purpose |
|---|---|
| `uses` | run an action: `uses: actions/checkout@v6` |
| `run` | run a shell command / script |
| `name` | label in the log |
| `with` | inputs of the action |
| `env` | variables for this step |
| `if` | run this step only if true |
| `working-directory` | folder the `run` command executes in (`cd` first) |
| `shell` | `bash`, `sh`, `pwsh`, `python`, `cmd`, `powershell`, or a custom `cmd {0}` |
| `id` | name for referencing outputs: `steps.<id>.outputs.<x>` |
| `continue-on-error` | failure here won't fail the job |
| `timeout-minutes` | step timeout |

**`uses` vs `run`**

| | `uses:` | `run:` |
|---|---|---|
| runs | an action (packaged code) | your shell command |
| example | `actions/checkout@v6` | `./oras-testas.sh` |
| extras | `with:` | `env:`, `working-directory:`, `shell:` |

### 4.6 Runners & default shell

| Label | OS |
|---|---|
| `ubuntu-latest` (currently 24.04) | Linux — the exam uses this |
| `ubuntu-24.04`, `ubuntu-22.04` | pinned Linux |
| `windows-latest`, `macos-latest` | Windows / macOS |
| `self-hosted` (+ labels) | your own machine |

Every job gets a **fresh VM**: nothing from another job exists there. Git, bash,
python, node, docker and more are preinstalled.

Default shell for `run:` when `shell:` is omitted: **`bash -e {0}`** on Linux/macOS,
`pwsh` on Windows. `-e` = stop at the first failing command. With an explicit
`shell: bash` you get `bash --noprofile --norc -eo pipefail {0}` (pipefail included).

### 4.7 Actions (`uses:`)

```yaml
- uses: actions/checkout@v6
- uses: actions/setup-node@v7
  with:
    node-version: 22
- uses: actions/setup-python@v5
  with:
    python-version: '3.12'
- uses: actions/upload-artifact@v7
  with:
    name: logs
    path: failai/*.log
- uses: actions/download-artifact@v8
  with:
    name: logs
```

Version forms: `@v6` (major tag, moves), `@v6.1.0` (exact tag), `@main` (branch),
`@<40-char-sha>` (most secure; add `# v6.1.0` as a comment).

`actions/checkout` inputs: `ref`, `path`, `fetch-depth` (`0` = full history),
`repository`, `token`, `submodules`, `persist-credentials`, `clean`.
It also leaves credentials in git config, so `git push` inside a step works.

> The exam pins `@v6` (still supported; the newest major is v7). Keep `@v6` — it is
> what the teacher expects. For other actions, use the major shown in their README.

### 4.8 Contexts & expressions

`${{ … }}` is evaluated by GitHub **before** the shell runs.

| Context | Examples |
|---|---|
| `github` | `github.event_name`, `github.ref`, `github.ref_name`, `github.sha`, `github.actor`, `github.repository`, `github.workspace`, `github.run_id`, `github.job`, `github.head_ref`, `github.base_ref`, `github.token`, `github.event.*` |
| `env` | `env.MODE` |
| `vars` | `vars.DEPLOY_URL` (repository variables) |
| `secrets` | `secrets.GITHUB_TOKEN`, `secrets.MY_SECRET` |
| `inputs` | `inputs.temperatura` (workflow_dispatch / workflow_call) |
| `steps` | `steps.<id>.outputs.<name>`, `steps.<id>.outcome` |
| `needs` | `needs.<job>.result`, `needs.<job>.outputs.<name>` |
| `job` | `job.status`, `job.container.id` |
| `runner` | `runner.os`, `runner.arch`, `runner.temp`, `runner.name` |
| `matrix` | `matrix.os`, `matrix.node` |
| `strategy` | `strategy.job-index` |

| Function | Example |
|---|---|
| `contains(s, sub)` | `contains(github.ref, 'main')` |
| `startsWith` / `endsWith` | `startsWith(github.ref, 'refs/tags/')` |
| `format` | `format('Hello {0}', github.actor)` |
| `join` | `join(github.event.pull_request.labels.*.name, ', ')` |
| `toJSON` / `fromJSON` | `fromJSON(needs.build.outputs.matrix)` |
| `hashFiles` | `hashFiles('package-lock.json')` |
| `success()` / `failure()` / `always()` / `cancelled()` | status checks |

Operators: `==` `!=` `<` `<=` `>` `>=` `&&` `||` `!` `()`; property `.`; index `[ ]`.

```yaml
if: github.event_name == 'pull_request'
if: failure()                       # only when something failed
if: always()                        # even when failed/cancelled
if: startsWith(github.ref, 'refs/tags/')
run: echo "${{ github.actor }} pushed ${{ github.ref_name }}"
```

`${{ }}` vs `$VAR`: in `run:` scripts `$VAR` is expanded by **bash**; `${{ }}` is
expanded by **GitHub** first. `if:` is always an expression (the `${{ }}` is optional).

### 4.9 env, secrets, vars, token, permissions

```yaml
env:
  TZ: Europe/Vilnius          # workflow level

jobs:
  testai:
    env:
      MODE: strict            # job level
    steps:
      - run: ./oras-testas.sh
        env:
          MODE: debug         # step level (wins)
```

```yaml
- run: ./deploy.sh
  env:
    TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

```yaml
permissions:
  contents: read          # least privilege
  pull-requests: write
  id-token: write
```

`GITHUB_TOKEN` = automatic per-run token (`${{ secrets.GITHUB_TOKEN }}` /
`${{ github.token }}`). Secrets are masked in logs and are **not** available to
workflows triggered from forks.

### 4.10 `needs` and job outputs

```yaml
jobs:
  testai:
    runs-on: ubuntu-latest
    steps: [...]
  ribu-testai:
    runs-on: ubuntu-latest
    steps: [...]
  diegimas:
    runs-on: ubuntu-latest
    needs: [testai, ribu-testai]     # waits for BOTH
    steps:
      - run: echo "Diegimas atliktas"
```

| Needed job | Dependent job |
|---|---|
| success | runs |
| failure | **skipped** (not failed) |
| skipped | skipped |
| cancelled | skipped |

Outputs:

```yaml
  build:
    outputs:
      versija: ${{ steps.v.outputs.ver }}
    steps:
      - id: v
        run: echo "ver=1.2.3" >> "$GITHUB_OUTPUT"
  deploy:
    needs: build
    steps:
      - run: echo "${{ needs.build.outputs.versija }}"
```

### 4.11 Matrix

```yaml
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      max-parallel: 2
      matrix:
        os: [ubuntu-latest, macos-latest]
        python: ['3.10', '3.12']
        include:
          - os: ubuntu-latest
            python: '3.12'
            coverage: true
        exclude:
          - os: macos-latest
            python: '3.10'
    steps:
      - uses: actions/checkout@v6
      - run: ./oras-testas.sh
        working-directory: failai
```

`fail-fast: false` keeps the other combinations running after one fails.

### 4.12 Artifacts & cache

```yaml
- uses: actions/upload-artifact@v7        # name must be unique per run (v4+)
  with:
    name: test-logs
    path: |
      failai/*.log
      !failai/skip.log
    if-no-files-found: error
    retention-days: 7

- uses: actions/download-artifact@v8
  with:
    name: test-logs
    path: logs/

- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
    restore-keys: ${{ runner.os }}-npm-
```

`gh run download <id>` downloads artifacts from the terminal.

### 4.13 concurrency, defaults, timeout

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true        # newer pushes cancel older runs

defaults:
  run:
    shell: bash
    working-directory: failai     # every run: step starts in failai

jobs:
  testai:
    timeout-minutes: 10
```

### 4.14 Reuse — three tools

**YAML anchors/aliases** (supported on GitHub.com since Sept 2025) — same file only,
whole-value reuse; **merge key `<<:` is NOT supported**:

```yaml
jobs:
  testai:
    runs-on: ubuntu-latest
    env: &bendra
      TZ: Europe/Vilnius
    steps:
      - uses: actions/checkout@v6
  ribu-testai:
    runs-on: ubuntu-latest
    env: *bendra        # exact copy of the map above
    steps:
      - uses: actions/checkout@v6
```

**Reusable workflow** (`.github/workflows/testai.yml`):

```yaml
on:
  workflow_call:
    inputs:
      aplinka:
        type: string
        default: test
```

Caller:

```yaml
jobs:
  testai:
    uses: ./.github/workflows/testai.yml
    with:
      aplanka: failai
    secrets: inherit
```

**Composite action** (`.github/actions/testai/action.yml`) — a bundle of steps you
call with `uses: ./.github/actions/testai`; each `run:` step needs `shell:`.

### 4.15 Debugging workflows

```bash
gh run list                       # did it run?
gh run view                       # which job?
gh run view --log-failed          # which line?
gh run watch --exit-status
actionlint                        # lint locally before pushing
```

Inside a step:

```bash
echo "::group::Debug"                 # collapsible log group
env | sort
echo "::endgroup::"
echo "::error file=oras.sh,line=9::Riba neteisinga"   # annotation on the PR
echo "::warning::…"
echo "::notice::…"
echo "::add-mask::$TOKEN"             # hide a value
echo "ver=1.2.3" >> "$GITHUB_OUTPUT"  # step output (set-output is dead)
echo "MODE=debug" >> "$GITHUB_ENV"    # env for later steps
echo "/opt/tools" >> "$GITHUB_PATH"   # extend PATH
echo "### Santrauka" >> "$GITHUB_STEP_SUMMARY"
```

Turn on debug logs with the `ACTIONS_STEP_DEBUG` / `ACTIONS_RUNNER_DEBUG` secrets
set to `true` (repo Settings → Secrets and variables → Actions).

### 4.16 YAML rules & typical errors

| Rule | Detail |
|---|---|
| Spaces only | a tab = `found character '\t' that cannot start any token` |
| Indentation = nesting | siblings must start in the same column |
| `key: value` | mapping |
| `- item` | list entry (`steps:` is a list) |
| Quote when needed | `: `, `#`, leading `{ [ * & ! | > % @`, or number-like/boolean-like values |
| `#` | comment to end of line |
| `\|` / `>` | multi-line block (keep newlines / fold) |
| `on` | GitHub's parser treats it as the trigger key (YAML 1.1 would call it `true`) |

| Error message | Cause |
|---|---|
| `mapping values are not allowed in this context` | `: ` in an unquoted string, or wrong indent |
| `could not find expected ':'` | missing colon / bad indent |
| `did not find expected '-' indicator` | misaligned list item |
| `Unexpected value 'x'` | unknown key at that level |
| workflow runs, job missing | job id nested under another job by mistake |
| `Anchors are not currently supported` | old runner/GHES; on GitHub.com anchors work |

### 4.17 The exam's finished workflow (annotated)

```yaml
name: Oro testai            # workflow name

on:                         # two events → checks appear twice per PR
  push:
  pull_request:

jobs:
  testai:                   # job 1 (already in the template)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6          # fresh machine → must fetch the repo
      - name: Paleisti testą
        run: ./oras-testas.sh
        working-directory: failai          # script lives in failai/

  ribu-testai:              # job 2 — same shape, different script
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Paleisti ribų testą
        run: ./ribu-testas.sh
        working-directory: failai

  diegimas:                 # job 3 — waits for both tests
    runs-on: ubuntu-latest
    needs: [testai, ribu-testai]
    steps:
      - name: Diegimas
        run: echo "Diegimas atliktas"
```

### 4.18 Write workflows faster

| Tip | Why |
|---|---|
| Start from the 12-line skeleton above and copy the job block | jobs are near-identical |
| `on: [push, pull_request]` | one line instead of three |
| `needs: [a, b]` inline | one line |
| `defaults.run.working-directory: failai` | don't repeat `working-directory` on every step |
| YAML anchors for repeated `env:` / step blocks | less copy-paste (same file only) |
| Reusable workflow / composite action | reuse across files and repos |
| `strategy.matrix` | many combinations without copy-pasting jobs |
| `workflow_dispatch` | trigger a run without pushing |
| `concurrency` + `cancel-in-progress: true` | stop wasting runs on rapid pushes |
| `paths:` filters | skip runs for irrelevant changes |
| `actionlint` before pushing | catches indentation, `needs` typos, bad expressions |
| `gh workflow view oras.yml --yaml` | see what GitHub actually parses |

---

## 5. Tests — bash test scripts

### 5.1 The pattern (learn this once)

1. counters `PAVYKO=0`, `KLAIDA=0`
2. per check: run → capture → compare → print ✅/❌ → count
3. summary only if clean
4. **last line = verdict** (`[[ $KLAIDA -eq 0 ]]`)

### 5.2 The template's test (`oras-testas.sh`)

```bash
#!/usr/bin/env bash

PAVYKO=0
KLAIDA=0

# -5 °C – below zero
GAUTA=$(./oras.sh -5)
if [[ "$GAUTA" == "Šalta" ]]; then
  echo "✅ -5: $GAUTA"
  PAVYKO=$((PAVYKO + 1))
else
  echo "❌ -5: laukta Šalta, gauta $GAUTA"
  KLAIDA=$((KLAIDA + 1))
fi

# … same block for 0 °C (Vėsu) and 20 °C (Šilta) …

echo "Pavyko: $PAVYKO iš $((PAVYKO + KLAIDA))"
[[ $KLAIDA -eq 0 ]]        # ← verdict = exit code
```

### 5.3 The corrected boundary test (`ribu-testas.sh`)

```bash
#!/usr/bin/env bash

KLAIDA=0

# 15 °C – last cool degree
GAUTA=$(./oras.sh 15)
if [[ "$GAUTA" == "Vėsu" ]]; then
  echo "✅ 15: $GAUTA"
else
  echo "❌ 15: laukta Vėsu, gauta $GAUTA"
  KLAIDA=$((KLAIDA + 1))
fi

# 16 °C – first warm degree
GAUTA=$(./oras.sh 16)
if [[ "$GAUTA" == "Šilta" ]]; then
  echo "✅ 16: $GAUTA"
else
  echo "❌ 16: laukta Šilta, gauta $GAUTA"
  KLAIDA=$((KLAIDA + 1))
fi

# no argument → must exit with code 2
KODAS=0
./oras.sh 2>/dev/null || KODAS=$?
if [[ $KODAS -eq 2 ]]; then
  echo "✅ be argumento: kodas 2"
else
  echo "❌ be argumento: laukta 2, gauta $KODAS"
  KLAIDA=$((KLAIDA + 1))
fi

# success message ONLY when everything passed
if [[ $KLAIDA -eq 0 ]]; then
  echo "Ribų patikros pavyko"
fi

# verdict → exit code 0 or 1
[[ $KLAIDA -eq 0 ]]
```

### 5.4 Faster: helper function

```bash
#!/usr/bin/env bash
KLAIDA=0

tikrinti() {                     # tikrinti ARG LAUKIAMA
  local arg="$1" lauk="$2" gauta
  gauta=$(./oras.sh "$arg" 2>/dev/null)
  if [[ "$gauta" == "$lauk" ]]; then
    echo "✅ $arg: $gauta"
  else
    echo "❌ $arg: laukta $lauk, gauta $gauta"
    KLAIDA=$((KLAIDA + 1))
  fi
}

tikrinti_koda() {                # tikrinti_koda LAUKIAMA_KODAS args…
  local lauk="$1" kod=0; shift
  "$@" >/dev/null 2>&1 || kod=$?
  if [[ $kod -eq $lauk ]]; then
    echo "✅ kodas $kod: $*"
  else
    echo "❌ laukta kodas $lauk, gauta $kod: $*"
    KLAIDA=$((KLAIDA + 1))
  fi
}

tikrinti 15 "Vėsu"
tikrinti 16 "Šilta"
tikrinti_koda 2 ./oras.sh

[[ $KLAIDA -eq 0 ]]
```

### 5.5 Faster: table-driven (data in a here-doc)

```bash
#!/usr/bin/env bash
KLAIDA=0

while read -r ARG LAUK; do
  GAUTA=$(./oras.sh "$ARG" 2>/dev/null)
  if [[ "$GAUTA" == "$LAUK" ]]; then
    echo "✅ $ARG: $GAUTA"
  else
    echo "❌ $ARG: laukta $LAUK, gauta $GAUTA"
    KLAIDA=$((KLAIDA + 1))
  fi
done <<'LENTELĖ'
-5 Šalta
0 Vėsu
15 Vėsu
16 Šilta
20 Šilta
LENTELĖ

[[ $KLAIDA -eq 0 ]]
```

### 5.6 Boundary cases — why 15 and 16

`oras.sh` (correct version):

```bash
if [[ $1 -lt 0 ]];  then echo "Šalta"
elif [[ $1 -le 15 ]]; then echo "Vėsu"
else echo "Šilta"; fi
```

| Input | Expected | Why it is a boundary |
|---|---|---|
| `-5` | `Šalta` | clearly below zero |
| `-1` | `Šalta` | last cold degree |
| `0` | `Vėsu` | first cool degree (the template's `-le 0` bug breaks this) |
| `15` | `Vėsu` | last cool degree (task 3's `-lt 15` bug breaks this) |
| `16` | `Šilta` | first warm degree |
| `20` | `Šilta` | clearly warm |
| no argument | usage on stderr, exit `2` | argument check |

Rule of thumb: test **below**, **at**, and **above** each boundary — the last value of
one branch and the first of the next.

### 5.7 Golden rules for test scripts

1. **The last command decides the exit code.** End with `[[ $KLAIDA -eq 0 ]]` (or `exit`).
2. **No success message when something failed** — put it inside `if [[ $KLAIDA -eq 0 ]]`.
3. **Count errors, don't abort** — no `set -e`; every check should run.
4. **Capture exit codes safely** — `KODAS=0; ./oras.sh 2>/dev/null || KODAS=$?`.
5. **Don't use `$#`** to learn about the *program's* arguments — `$#` is your own script's.
6. **Quote everything** — `"$GAUTA"`, `"$arg"`.
7. **Compare strings with `==`, numbers with `-eq`**.
8. **Make it executable and commit the bit** — `chmod +x`, `git add`, commit, push.
9. **Print what you expected and what you got** — `❌ 15: laukta Vėsu, gauta Šilta`.
10. **Use stderr for diagnostics**, stdout for results (so `$( )` captures clean output).

### 5.8 Run tests locally and in CI

```bash
# locally
cd failai
chmod +x ribu-testas.sh
./oras-testas.sh; echo $?
./ribu-testas.sh; echo $?

# one command for both, stop on failure
./oras-testas.sh && ./ribu-testas.sh && echo "viskas gerai"

# in CI (step)
- uses: actions/checkout@v6
- name: Paleisti ribų testą
  run: ./ribu-testas.sh
  working-directory: failai
```

### 5.9 Common test bugs

| Bug | Symptom | Fix |
|---|---|---|
| `echo "…pavyko"` as last line | ❌ printed but CI green | verdict line at the end |
| success message outside `if` | message even after ❌ | wrap in `if [[ $KLAIDA -eq 0 ]]` |
| `set -e` | only the first failure is shown | remove it |
| `$#` used for the program | wrong check | `\|\| KODAS=$?` |
| `GAUTA=$(./oras.sh)` no arg | empty, not the usage text | remember stderr ≠ stdout |
| missing `2>/dev/null` | usage text pollutes output | add it |
| no `chmod +x` / not committed | `Permission denied` locally or in CI | `chmod +x` + commit |
| `[[ $GAUTA == Vėsu ]]` unquoted | breaks with spaces/empty | quote |
| CRLF / wrong encoding | `bad interpreter`, `Š` ≠ `Š` | `sed -i 's/\r$//'`, keep UTF-8 |
| counter reset inside the loop | verdict always 0 | set `KLAIDA=0` once, outside |

---

## 6. The whole exam as one-liners

```bash
# --- Task 1: predict, then verify -----------------------------------------
bash bilietas.sh 6;  echo $?      # Nemokamai     0
bash bilietas.sh 7;  echo $?      # Su nuolaida   0
bash bilietas.sh 18; echo $?      # Su nuolaida   0
bash bilietas.sh 19; echo $?      # Pilna kaina   0
bash bilietas.sh;    echo $?      # usage (stderr) 2

# --- Task 2: own repo from the template -----------------------------------
# github.com/dkoncius/oras-sablonas → Use this template → oras-kartojimas (Public)
cd DevOps
gh repo clone YOURNAME/oras-kartojimas && cd oras-kartojimas
git remote -v                       # only origin → you
cd failai && ./oras-testas.sh       # ❌ 0: laukta Vėsu, gauta Šalta → Pavyko: 2 iš 3
sed -i 's/-le 0/-lt 0/' oras.sh     # fix the cold boundary
./oras-testas.sh; echo $?           # Pavyko: 3 iš 3 → 0
cd .. && git add failai/oras.sh && git commit -m "Fix cold boundary" && git push
gh run list                         # top run ✓

# --- Task 3: break it, then write a test that really fails ----------------
git switch -c YOURNAME-kartojimas
sed -i 's/-le 15/-lt 15/' failai/oras.sh            # DO NOT fix until task 5
cat > failai/ribu-testas.sh <<'EOF'
…script from §5.3…
EOF
chmod +x failai/ribu-testas.sh
cd failai && ./ribu-testas.sh; echo $?              # ❌ 15 …, code 1

# --- Task 4: finish .github/workflows/oras.yml ----------------------------
$EDITOR .github/workflows/oras.yml                  # content from §4.17
grep -n TODO .github/workflows/oras.yml             # must print nothing

# --- Task 5: red → green in one PR ---------------------------------------
git add -A && git commit -m "Add boundary test + workflow, break boundary"
git push -u origin YOURNAME-kartojimas
gh pr create --fill
gh pr checks --watch                 # testai ✓, ribu-testai ✗, diegimas skipped
gh run view --log-failed             # ❌ 15: laukta Vėsu, gauta Šilta
sed -i 's/-lt 15/-le 15/' failai/oras.sh
cd failai && ./oras-testas.sh && ./ribu-testas.sh && cd ..
git add failai/oras.sh && git commit -m "Restore -le 15" && git push
gh pr checks --watch                 # all ✓ (each twice)
gh pr merge --merge
git switch main && git pull
```

---

## 7. Top 25 speed tips

1. Keep the 12-line workflow skeleton in a scratch file; copy the job block.
2. Write new scripts with a here-doc (`cat > file <<'EOF' … EOF`) — no editor needed.
3. Small edits with `sed -i 's/old/new/' file` instead of opening an editor.
4. `git add -A && git commit -m "…" && git push` as one line.
5. `gh pr create --fill` — no title/body typing.
6. `gh pr checks --watch` instead of refreshing the browser.
7. `gh run view --log-failed` — jump straight to the red line.
8. `gh run watch --exit-status` — a script-friendly wait.
9. `bash -x script.sh` — see exactly what a test script does.
10. `for n in $(seq -5 20); do ./oras.sh "$n"; done` — eyeball every boundary at once.
11. Helper functions / table-driven tests — add a case by adding one line.
12. `./oras-testas.sh && ./ribu-testas.sh` — run everything, stop on failure.
13. `[[ -x f ]] || chmod +x f` — make executable only when needed.
14. `grep -n 'TODO' file` — verify your work in one command.
15. `actionlint` before pushing — catches YAML/`needs`/expression mistakes.
16. `defaults.run.working-directory` — set the folder once per workflow.
17. `on: [push, pull_request]` — shortest correct trigger list.
18. `needs: [a, b]` — shortest correct dependency list.
19. `concurrency` + `cancel-in-progress: true` — don't wait for stale runs.
20. `workflow_dispatch` — run without pushing.
21. Aliases for `git status`, `git log --oneline`, `gh run list`.
22. `Ctrl+R` to recall a long command; `!!` to repeat; `!$` for the last argument.
23. `cd -` to hop back; `pushd`/`popd` for deeper juggling.
24. `git switch -` to return to the previous branch.
25. Read the **last** line of a log first — it names the failing command and code.

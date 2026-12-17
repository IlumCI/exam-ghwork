# Cheatsheet (one page)

> This is the ultra-short version. For the full reference see
> [`../../CHEATSHEET.md`](../../CHEATSHEET.md) (commands, workflow keys, test patterns,
> speed tips) and [`../../THEORY.md`](../../THEORY.md) (how to read things + every
> problem you can hit).

## Git

```bash
git status                 # what changed
git add FILE / .          # stage
git commit -m "msg"       # commit
git push                  # send (main, after clone)
git push -u origin BR     # first push of a new branch
git pull                  # get updates from GitHub
git switch main           # go to main
git switch -c BR          # new branch
git remote -v             # where do push/pull go?
git log --oneline         # history
git clone URL [dir]       # copy a repo locally
```

## GitHub CLI

```bash
gh auth status
gh repo clone OWNER/NAME
gh repo view OWNER/NAME --json isTemplate,visibility
gh run list
gh run view [ID]
gh run view --log-failed
gh pr create --fill
gh pr checks --watch
gh pr merge --merge
```

## Bash essentials

```bash
$0 $1 $# $@ $?            # script name, arg1, arg count, all args, last exit code
echo $?                   # exit code of previous command
exit 2                    # end script with code 2
VAR=$(cmd)                # capture output
VAR=$((VAR + 1))          # arithmetic
[[ $a -lt 7 ]]            # numeric less-than
[[ $a -le 15 ]]           # numeric ≤
[[ $a -eq 0 ]]            # equal
[[ "$s" == "text" ]]      # string equal
[[ $# -ne 1 ]]            # arg count != 1
cmd 2>/dev/null           # hide stderr
cmd || KODAS=$?           # capture failure code
chmod +x script.sh        # make executable
bash -x script.sh         # trace
```

## Workflow skeleton

```yaml
name: Name
on:
  push:
  pull_request:

jobs:
  job-id:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - name: Step name
        run: ./script.sh
        working-directory: failai

  deploy:
    runs-on: ubuntu-latest
    needs: [job-id]
    steps:
      - run: echo done
```

## Exit code rule

`0` = success → green. Non-zero → red. A script's code = its last command's code
(unless `exit N` earlier).

## The exam's expected end state

- `oras.sh`: `-lt 0` for Šalta, `-le 15` for Vėsu, else Šilta.
- `oras-testas.sh`: `Pavyko: 3 iš 3`.
- `ribu-testas.sh`: all ✅, exit 0; with the bug, ❌ + exit 1.
- Workflow: push + pull_request; jobs `testai`, `ribu-testai`, `diegimas` (needs both).
- PR: red once, fixed in the same branch, then all green, merged.

# Troubleshooting (the PDF's table, expanded)

| Symptom | Likely cause | Check / fix |
|---|---|---|
| `Permission denied` running the test | script not executable | `chmod +x failai/ribu-testas.sh`, then `git add`, commit, push (the exec bit must be in the repo – CI clones fresh) |
| `No such file or directory` | wrong directory, or missing checkout | Are you in `failai/`? In the workflow: is there `working-directory: failai` **and** `actions/checkout`? |
| `has no upstream branch` | new local branch never pushed | `git push -u origin BRANCH` |
| Test prints `❌` but the check is green | test script exits 0 despite errors | See task 3: success message must be conditional; last line `[[ $KLAIDA -eq 0 ]]` or `exit 1` |
| No new job appears in the PR | workflow not pushed / YAML broken | Did you push `oras.yml`? Check indentation; `gh run list` |
| `git push` → `403` | `origin` is not your repo, or wrong account | `git remote -v` – origin must be YOUR repository; `gh auth status` |
| `workflow` fails instantly with YAML error | tabs, bad indentation | spaces only; validate with a YAML parser |
| Job red at `actions/checkout` | rarely: bad ref | usually fine; check the log |
| `integer expression expected` | comparing empty/non-numeric with `-lt` | quote and default: `[[ ${1:-0} -lt 7 ]]` |
| `unbound variable` | `set -u` and `$1` with no arg | guard with `$#` first |
| `bad interpreter: No such file or directory` | CRLF line endings or wrong shebang | `sed -i 's/\r$//' file` |
| Checks appear twice | both `push` and `pull_request` triggers | normal – two events, two runs |

## Diagnostic command kit

```bash
git status
git remote -v
gh auth status
gh run list
gh run view --log-failed
ls -l failai/ribu-testas.sh
bash -x failai/ribu-testas.sh
```

## Order of debugging in CI

1. Did the workflow even run? (`gh run list`)
2. Which job is red? (`gh run view`)
3. Which step / line? (`gh run view --log-failed`)
4. Reproduce locally: same folder, same command.
5. Check the file is committed with the right bits (`git ls-files -s`).

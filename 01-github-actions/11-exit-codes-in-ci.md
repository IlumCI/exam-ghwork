# Exit codes in CI (why a test must exit non-zero)

This is the single most important concept for tasks 3 and 5 of the exam.

## The rule

A step succeeds when its command exits with code `0`. A step fails on any
non-zero exit code. A job fails if any step failed (unless allowed otherwise).

```
exit code 0   → step success → job can be green
exit code ≠ 0 → step failure → job red
```

So a test script that finds a bug but still exits `0` makes CI **green** –
the exact bug the exam asks you to fix in task 3:

> "Radęs klaidą, jis turi ne tik ją parašyti, bet ir baigtis kodu 1 – kitaip CI bus žalias."
> *(Having found an error, it must not only print it, but also end with code 1 – otherwise CI will be green.)*

## Where a script's exit code comes from

A script's exit code is the exit code of its **last command**, unless `exit N`
is executed earlier.

```bash
#!/usr/bin/env bash
echo "checking..."
[[ $KLAIDA -eq 0 ]]     # last command: 0 if no errors, 1 if errors
```

That last line is why the template's `oras-testas.sh` ends with
`[[ $KLAIDA -eq 0 ]]` – it returns 0/1 as the script's exit code.

You can also be explicit:

```bash
if [[ $KLAIDA -eq 0 ]]; then
  echo "All good"
  exit 0
else
  exit 1
fi
```

## The `run:` step default shell

On Linux the default is `bash -e {0}`: `-e` = stop at the first failing command.
So in a workflow step, `./ribu-testas.sh` returning `1` fails the step immediately.

Because of `-e`, test scripts themselves should NOT start with `set -e` when they
want to run all checks and count errors – a failing check would abort the script.
In the exam's `ribu-testas.sh` every check is written as
`if ...; then ... else ... fi` so no command "fails the shell" unexpectedly.

## Capturing an exit code without failing

```bash
KODAS=0
./oras.sh 2>/dev/null || KODAS=$?
echo "exit code was $KODAS"
```

`|| KODAS=$?` runs only on failure, so `KODAS` gets the non-zero code and the
overall line still succeeds. The exam hints at exactly this idiom:

> `KODAS=0`, kitoje eilutėje `./oras.sh 2>/dev/null || KODAS=$?`
> *(KODAS=0, on the next line ./oras.sh 2>/dev/null || KODAS=$?)*

## Inspecting codes locally

```bash
./ribu-testas.sh; echo $?      # $? = exit code of the previous command
gh run list                   # remote: look for success/failure per run
gh run view <id> --log-failed # why it failed
```

## `continue-on-error` and `if: failure()`

```yaml
- run: ./maybe-flaky.sh
  continue-on-error: true     # job won't fail because of this step
```

Use this rarely – for a test you don't want to block CI on, not to hide real bugs.

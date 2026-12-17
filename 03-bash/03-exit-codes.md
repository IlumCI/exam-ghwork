# Exit codes

Every command ends with an **exit code** (0–255): `0` = success, non-zero = failure.

```bash
./oras.sh 15
echo $?          # 0
./oras.sh
echo $?          # 2
```

## Conventions

| Code | Usual meaning |
|---|---|
| `0` | success |
| `1` | general failure (tests found errors, bad input…) |
| `2` | misuse of shell builtin / wrong usage (the exam's scripts use this for "no argument") |
| `126` | found but not executable (*Permission denied*) |
| `127` | command not found |
| `128+n` | killed by signal n (130 = Ctrl-C) |

Only the convention matters: any non-zero fails a CI step.

## How a script's exit code is determined

1. `exit N` → immediately N.
2. Otherwise, the exit code of the **last command** executed.

```bash
#!/usr/bin/env bash
echo "checking..."
[[ $KLAIDA -eq 0 ]]      # last command → script exits 0 or 1 accordingly
```

This is why the exam's `ribu-testas.sh` must end with `[[ $KLAIDA -eq 0 ]]`
(or an explicit `exit`), and why the buggy version – which ends with
`echo "Ribų patikros pavyko"` – always exits 0: `echo` succeeds.

## Testing locally

```bash
bash bilietas.sh 6; echo $?
bash bilietas.sh; echo $?
./oras.sh 15; echo $?
```

## In test scripts

- Count errors in a variable and turn the count into an exit code at the end.
- Never let a success message be the last command if errors may exist.
- Don't use `exit` in the middle of a check-loop if you want to run all checks;
  set the final code at the end instead.

## In the exam (task 1 prediction)

For `bilietas.sh`:

| Input | Output | Exit code |
|---|---|---|
| `6` | `Nemokamai` | 0 |
| `7` | `Su nuolaida` | 0 |
| `18` | `Su nuolaida` | 0 |
| `19` | `Pilna kaina` | 0 |
| no argument | `Naudojimas: ./bilietas.sh AMZIUS` (stderr) | **2** |

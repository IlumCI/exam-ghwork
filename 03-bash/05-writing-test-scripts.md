# Writing test scripts

The exam's `ribu-testas.sh` follows the same pattern as the template's
`oras-testas.sh`. Learn the pattern once.

## The pattern

1. Counters: `PAVYKO=0`, `KLAIDA=0`.
2. For each check: run the program, capture output, compare, count.
3. At the end: report, and exit non-zero if any check failed.

```bash
#!/usr/bin/env bash

KLAIDA=0

# --- check 1 ---
GAUTA=$(./oras.sh 15)
if [[ "$GAUTA" == "Vėsu" ]]; then
  echo "✅ 15: $GAUTA"
else
  echo "❌ 15: laukta Vėsu, gauta $GAUTA"
  KLAIDA=$((KLAIDA + 1))
fi

# --- check 2 ---
GAUTA=$(./oras.sh 16)
if [[ "$GAUTA" == "Šilta" ]]; then
  echo "✅ 16: $GAUTA"
else
  echo "❌ 16: laukta Šilta, gauta $GAUTA"
  KLAIDA=$((KLAIDA + 1))
fi

# --- final verdict ---
if [[ $KLAIDA -eq 0 ]]; then
  echo "Ribų patikros pavyko"
fi
[[ $KLAIDA -eq 0 ]]
```

Key points (the exam's exact requirements):

- Success message only when there are no errors → put it inside `if`.
- Last line `[[ $KLAIDA -eq 0 ]]` → exit code 0/1.
- A failing check never aborts the script → every check runs.

## Checking exit codes of commands

For checks of "script should exit with code N":

```bash
KODAS=0
./oras.sh 2>/dev/null || KODAS=$?
if [[ $KODAS -eq 2 ]]; then
  echo "✅ no argument: code 2"
else
  echo "❌ no argument: expected 2, got $KODAS"
  KLAIDA=$((KLAIDA + 1))
fi
```

Why not `$?` directly? Because `if [[ $? -eq 2 ]]` after other commands is fragile –
capture it immediately. Why `|| KODAS=$?`? Because with `set -e` (or the CI shell's
`-e`) a bare failing command could abort; `||` handles the failure. The exam hint:

> `KODAS=0`, next line `./oras.sh 2>/dev/null || KODAS=$?`

`2>/dev/null` hides the usage message on stderr so only the code is checked.

## Why not `set -e` in a test script

`set -e` stops at the first error – you would see only the first failing check.
Test scripts want to run everything and report everything.

## Counting output for the summary

```bash
echo "Pavyko: $PAVYKO iš $((PAVYKO + KLAIDA))"
```

`$(( ))` does arithmetic.

## Run it

```bash
chmod +x ribu-testas.sh
./ribu-testas.sh; echo $?
```

Expected after the exam's bug (`-le 15` → `-lt 15`):

```
❌ 15: laukta Vėsu, gauta Šilta
✅ 16: Šilta
✅ no argument: code 2
```

and exit code `1`. Notice: **no** "Ribų patikros pavyko" line.

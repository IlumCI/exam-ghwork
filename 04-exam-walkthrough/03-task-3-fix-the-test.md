# Task 3 – Fix the test script

From the PDF: create branch `YOURNAME-kartojimas`, break the boundary
(`-le 15` → `-lt 15`) in `failai/oras.sh`, then write `failai/ribu-testas.sh`
that **reports** errors **and exits 1**, and finally add a third check: running
`./oras.sh` with no argument must exit `2`.

## Setup

```bash
git switch -c YOURNAME-kartojimas

# in failai/oras.sh change:
#   elif [[ $1 -le 15 ]]; then
# to:
#   elif [[ $1 -lt 15 ]]; then     ← do NOT fix it until task 5
```

Now `15` falls through to `Šilta` – a bug the test must catch.

## The corrected test script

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

# no argument → exit code must be 2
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

# final exit code: 0 if no errors, 1 otherwise
[[ $KLAIDA -eq 0 ]]
```

## What was wrong in the broken version

```bash
echo "Ribų patikros pavyko"    # ← always printed, even after ❌
```

`echo` always exits 0 → the script always exited 0 → CI green despite the bug.
That is exactly the exam's problem statement: *"Testas randa klaidą, bet vis tiek
rašo Ribų patikros pavyko ir grąžina 0."*

## Run it

```bash
cd failai
chmod +x ribu-testas.sh
./ribu-testas.sh; echo $?
```

Expected while `oras.sh` has `-lt 15`:

```
❌ 15: laukta Vėsu, gauta Šilta
✅ 16: Šilta
✅ be argumento: kodas 2
```

Exit code: `1`, and **no** "Ribų patikros pavyko" line. This matches the PDF's
checkpoint exactly.

## Why the third check works this way

- `./oras.sh` with no argument prints usage to stderr and `exit 2`.
- `2>/dev/null` discards the usage message.
- `|| KODAS=$?` captures the code without aborting the script.
- Do **not** use `$#` here: inside `ribu-testas.sh`, `$#` counts the *test script's*
  own arguments, not `oras.sh`'s (exam hint: *"$# netinka – tai paties testo
  argumentai"*).

## After the fix (task 5)

When `oras.sh` is restored to `-le 15`:

```
✅ 15: Vėsu
✅ 16: Šilta
✅ be argumento: kodas 2
Ribų patikros pavyko
```

Exit code `0`.

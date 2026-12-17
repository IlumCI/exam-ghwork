# Bash script basics

## The shebang

```bash
#!/usr/bin/env bash
```

First line tells the OS which interpreter runs the file. `env bash` finds bash
in `PATH` (more portable than `#!/bin/bash`).

## Two ways to run a script

```bash
bash script.sh        # explicit interpreter: no shebang, no +x needed
./script.sh           # needs shebang AND execute permission (+x)
```

That difference explains *Permission denied* (`./` route without +x) – see
`06-permissions-chmod.md`.

## Variables

```bash
NAME="Vilnius"        # NO spaces around =
echo "$NAME"          # use with $, quote it
```

- `"$NAME"` – safe even with spaces.
- `$NAME` – word-splitting risk.
- `'$NAME'` – single quotes: literal, not expanded.

## Command substitution

```bash
GAUTA=$(./oras.sh 15)     # capture stdout of the command
echo "got: $GAUTA"
```

## Arithmetic

```bash
KLAIDA=0
KLAIDA=$((KLAIDA + 1))    # $(( )) arithmetic expansion
echo $KLAIDA
```

## Comments

```bash
# everything after # is a comment
```

## Reading input

```bash
read -r -p "Name: " NAME
```

## A complete tiny script

```bash
#!/usr/bin/env bash
# greets the user
if [[ $# -ne 1 ]]; then
  echo "Usage: $0 NAME" >&2
  exit 2
fi
echo "Hello, $1!"
```

The exam's `bilietas.sh` and `oras.sh` are exactly this shape: argument check →
business logic → exit codes.

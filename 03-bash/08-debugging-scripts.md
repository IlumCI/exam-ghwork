# Debugging scripts

## Trace what runs

```bash
bash -x script.sh          # print every command before it runs
```

or inside the script:

```bash
set -x     # start tracing
set +x     # stop tracing
```

The trace shows expanded variables – perfect for "why is GAUTA empty?".

## Check syntax without running

```bash
bash -n script.sh
```

## shellcheck – the linter

```bash
shellcheck failai/ribu-testas.sh
```

It flags things like unquoted variables, `[ ]` misuse, unreachable code:

```
SC2086: Double quote to prevent globbing and word splitting.
```

## Common errors and meanings

| Message | Cause / fix |
|---|---|
| `Permission denied` | missing +x → `chmod +x` (see `06-permissions-chmod.md`) |
| `No such file or directory` | wrong folder (cd failai), typo, or CRLF line endings |
| `command not found` | typo, or `./` missing for local script |
| `unbound variable` | `set -u` active and `$1` used with no argument |
| `integer expression expected` | comparing non-number with `-lt`, e.g. empty string |
| `syntax error near unexpected token 'fi'` | missing `then` / mismatched if |
| `unexpected EOF while looking for matching '"'` | unclosed quote |

## CRLF problem (Windows-created scripts)

Symptom: obscure `bash: ./script.sh: /usr/bin/env: bad interpreter: No such file or directory`.

Cause: file saved with Windows line endings (`\r\n`).

Fix:

```bash
sed -i 's/\r$//' script.sh
# or
dos2unix script.sh
```

In the runner (Linux) this matters; the exam works on Linux.

## Print variables to understand state

```bash
echo "GAUTA=[$GAUTA] KLAIDA=$KLAIDA" >&2
```

Brackets reveal invisible spaces or empty values.

## Test in small pieces

```bash
./oras.sh 15                 # the program alone
./oras.sh 15 | cat -A        # show hidden characters
KLAIDA=0; [[ $KLAIDA -eq 0 ]]; echo $?   # the final-status trick alone
```

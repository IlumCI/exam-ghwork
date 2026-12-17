# Conditionals and comparisons

## if / elif / else

```bash
if [[ $1 -lt 7 ]]; then
  echo "Nemokamai"
elif [[ $1 -le 18 ]]; then
  echo "Su nuolaida"
else
  echo "Pilna kaina"
fi
```

The exam's `bilietas.sh` is exactly this; the first matching branch wins.

## `[[ ]]` – the modern test

```bash
if [[ condition ]]; then ... fi
```

Numeric comparisons:

| Operator | Meaning |
|---|---|
| `-eq` | equal |
| `-ne` | not equal |
| `-lt` | less than |
| `-le` | less than or equal |
| `-gt` | greater than |
| `-ge` | greater than or equal |

String comparisons:

| Operator | Meaning |
|---|---|
| `==` | equal |
| `!=` | not equal |
| `-z` | empty |
| `-n` | non-empty |

File tests:

| Operator | True if |
|---|---|
| `-f file` | exists and is a regular file |
| `-d dir` | is a directory |
| `-x file` | is executable |
| `-e path` | exists |

Logic: `&&`, `||`, `!`, parentheses.

```bash
if [[ -f oras.sh && -x oras.sh ]]; then
  echo "ready"
fi
```

## `[ ]` vs `[[ ]]`

- `[ ]` is the old POSIX test: you must quote variables, `<`/`>` need escaping.
- `[[ ]]` is bash-specific and safer (no word splitting, regex `=~`, `&&` built in).

Use `[[ ]]` in bash scripts – the exam scripts do.

## Exam examples decoded

`bilietas.sh`:

```bash
if [[ $# -ne 1 ]]          # argument count is NOT 1
if [[ $1 -lt 7 ]]         # age < 7
elif [[ $1 -le 18 ]]      # age <= 18
```

`oras.sh`:

```bash
if [[ $# -ne 1 ]]         # exactly one argument required
if [[ $1 -le 0 ]]        # 0 and below → Šalta   (bug: should be -lt 0)
elif [[ $1 -le 15 ]]     # 1..15 → Vėsu
else                     # > 15 → Šilta
fi
```

`ribu-testas.sh`:

```bash
if [[ "$GAUTA" == "Vėsu" ]]   # string comparison of captured output
```

## Common mistakes

- `[ $x -lt 7 ]` with empty `$x` → error; quote: `[ "$x" -lt 7 ]`.
- Using `=` for numbers (`[[ 6 = 6 ]]` compares strings – usually still works but `-eq` is correct).
- Forgetting `then` / `fi`.
- `[[ ]]` requires spaces: `[[ $a -eq 1 ]]`, not `[[$a -eq 1]]`.

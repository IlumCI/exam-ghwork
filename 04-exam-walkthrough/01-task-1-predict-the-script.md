# Task 1 – Predict the script

From the PDF: read `bilietas.sh` without running it, write down what it prints for
`6`, `7`, `18`, `19` and with no argument, plus the exit code each time. Then run
and compare with `echo $?`.

## The script

```bash
#!/usr/bin/env bash

if [[ $# -ne 1 ]]; then
  echo "Naudojimas: $0 AMZIUS" >&2
  exit 2
fi

if [[ $1 -lt 7 ]]; then
  echo "Nemokamai"
elif [[ $1 -le 18 ]]; then
  echo "Su nuolaida"
else
  echo "Pilna kaina"
fi
```

## Prediction table

| Run | `$#` | `$1` | First branch | Output | Exit code |
|---|---|---|---|---|---|
| `./bilietas.sh 6` | 1 | 6 | `6 -lt 7` true | `Nemokamai` | 0 |
| `./bilietas.sh 7` | 1 | 7 | `-lt 7` false, `7 -le 18` true | `Su nuolaida` | 0 |
| `./bilietas.sh 18` | 1 | 18 | `-lt 7` false, `18 -le 18` true | `Su nuolaida` | 0 |
| `./bilietas.sh 19` | 1 | 19 | both false | `Pilna kaina` | 0 |
| `./bilietas.sh` | 0 | – | `$# -ne 1` true | `Naudojimas: ./bilietas.sh AMZIUS` (stderr) | **2** |

## Why

- The usage check guards everything: no argument → `exit 2` immediately, nothing else runs.
- `-lt 7`: strictly less. `6` yes, `7` no.
- `-le 18`: less or equal. `18` yes, `19` no.
- The `if/elif/else` runs only the first matching branch.
- Only the no-argument path sets a non-zero code (`exit 2`); every other path ends at a successful `echo` → `0`.

## Verify

```bash
bash bilietas.sh 6;  echo $?   # Nemokamai / 0
bash bilietas.sh 7;  echo $?   # Su nuolaida / 0
bash bilietas.sh 18; echo $?   # Su nuolaida / 0
bash bilietas.sh 19; echo $?   # Pilna kaina / 0
bash bilietas.sh;    echo $?   # Naudojimas: ... / 2
```

## Fork, template or clone? (point 5)

| You want to... | Use | Why |
|---|---|---|
| suggest a fix to someone else's project | **fork** | your own copy that stays linked for a PR back |
| start your own project from an example | **Use this template** | new independent repo, no link |
| have your GitHub repo on your computer | **clone** | local copy of an existing repo |

Details in `../02-git-and-gh/07-fork-template-clone.md`.

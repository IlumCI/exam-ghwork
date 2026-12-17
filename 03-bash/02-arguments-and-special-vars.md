# Positional arguments and special variables

When you run `./bilietas.sh 6`, bash fills special variables:

| Variable | Meaning | Example with `./bilietas.sh 6` |
|---|---|---|
| `$0` | script name as invoked | `./bilietas.sh` |
| `$1` | first argument | `6` |
| `$2` ... `${10}` | further args (braces needed from 10) | – |
| `$#` | **number** of arguments | `1` |
| `$@` | all arguments as separate words | `6` |
| `$*` | all arguments as one word | `6` |
| `$?` | exit code of the previous command | – |
| `$$` | PID of the current shell | – |
| `$!` | PID of the last background command | – |

## The exam's usage check

```bash
if [[ $# -ne 1 ]]; then
  echo "Naudojimas: $0 AMZIUS" >&2
  exit 2
fi
```

Reads as: if the argument count is not 1 → print usage (with the script name) to
stderr and exit with code 2. This is why running with no argument gives code `2`.

## Shifting

```bash
echo "$1"   # first
shift       # drops $1; old $2 becomes $1
echo "$1"   # old second
```

## Looping over arguments

```bash
for arg in "$@"; do     # quote "$@" to preserve spaces
  echo "got: $arg"
done
```

## Useful in the exam

- `$#` is about **the script's own arguments**, not about anything else.
  In a test script, `$#` counts *the test script's* arguments – a trap the exam
  hint warns about: "$# netinka – tai paties testo argumentai."
- `$?` after a command is its exit code: `./oras.sh 15; echo $?`

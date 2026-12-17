# Redirection and pipes

Every program has three streams:

| Stream | FD | Default |
|---|---|---|
| stdin | 0 | keyboard |
| stdout | 1 | terminal |
| stderr | 2 | terminal |

## Redirecting

```bash
command > out.txt        # stdout to file (overwrite)
command >> out.txt      # stdout to file (append)
command < in.txt        # stdin from file
command 2> err.txt       # stderr to file
command 2>> err.txt     # stderr append
command > all.txt 2>&1   # both to same file
command &> all.txt      # bash shorthand for both
command 2>/dev/null     # throw stderr away
echo "error" >&2        # print to stderr
```

Order matters: `2>&1` means "stderr goes where stdout currently goes".

## The exam's idioms

`oras.sh` prints usage to **stderr**:

```bash
echo "Naudojimas: $0 TEMPERATURA" >&2
```

That is why the test hides it with `2>/dev/null` when checking only the exit code:

```bash
KODAS=0
./oras.sh 2>/dev/null || KODAS=$?
```

Without `2>/dev/null` the usage message would pollute the test output.

## Pipes

```bash
gh run list | head -5
cat file | grep error
./oras-testas.sh | tee log.txt     # tee: show AND save
```

## Exit codes with pipes

By default a pipeline's exit code is the **last** command's:

```bash
false | true; echo $?      # 0 !
```

Use `PIPESTATUS` / `pipefail`:

```bash
set -o pipefail
false | true; echo $?      # 1
```

## Capturing combined output

```bash
OUT=$(./oras.sh 15 2>&1)
```

## Here documents (bonus)

```bash
cat <<EOF > notes.txt
hello
EOF
```

# Permissions and chmod (`Permission denied`)

The exam's troubleshooting row:

> **Permission denied** paleidžiant testą → vykdymo teisės:
> `chmod +x failai/ribu-testas.sh`, tada commit'as ir push.

## Why

`./script.sh` requires the file to be **executable**. A freshly written script
is usually `-rw-r--r--` (no `x`), so the shell refuses:

```
bash: ./ribu-testas.sh: Permission denied
```

## The fix

```bash
chmod +x failai/ribu-testas.sh
ls -l failai/ribu-testas.sh
# -rwxr-xr-x  user group ... ribu-testas.sh
```

`chmod` = change mode; `+x` = add execute bit.

Alternatives: `bash ribu-testas.sh` (interpreter given explicitly, `x` not needed).

## Permission bits

`ls -l` shows `-rwxr-xr-x`: owner `rwx`, group `r-x`, others `r-x`.

- `r` read, `w` write, `x` execute.
- Numeric form: `755` = `rwxr-xr-x`, `644` = `rw-r--r--`.

```bash
chmod 755 script.sh      # rwx for owner, rx for others
chmod -x script.sh      # remove execute
```

## Git remembers the execute bit

If you `chmod +x` but don't commit, the next clone/CI copy has no `x` again:

```bash
chmod +x failai/ribu-testas.sh
git add failai/ribu-testas.sh
git commit -m "Make ribu-testas.sh executable"
git push
```

After that the checkout in CI also has `x`, and `./ribu-testas.sh` works in the workflow.

Check what git stored:

```bash
git ls-files -s failai/ribu-testas.sh
# 100755 ... → executable stored
# 100644 ... → NOT executable
```

Fix without touching local file mode:

```bash
git update-index --chmod=+x failai/ribu-testas.sh
```

## In CI specifically

The workflow runs on a fresh clone, so the `x` bit must be **in the repository**.
Locally it may work (your file has +x) while CI fails (checkout without +x) –
a classic "works on my machine".

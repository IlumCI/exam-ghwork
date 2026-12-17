# Environment variables, secrets and contexts

## `env:` at three levels

```yaml
env:                 # 1. whole workflow
  TZ: Europe/Vilnius

jobs:
  test:
    runs-on: ubuntu-latest
    env:             # 2. one job
      MODE: strict
    steps:
      - run: echo "$MODE" "$TZ"
        env:         # 3. one step (wins over the others)
          MODE: debug
```

In the shell, use `$NAME` (Bash syntax). In `${{ }}` expressions, use `env.NAME`.

## Secrets

```yaml
- run: ./deploy.sh
  env:
    TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

- Stored in repo Settings → Secrets and variables → Actions (or with
  `gh secret set DEPLOY_TOKEN`).
- Never printed in logs (GitHub masks them, but don't `echo` them anyway).
- Not available to workflows triggered from forks (by default) – security.

## `GITHUB_TOKEN`

An automatic token for the repo, available as `${{ secrets.GITHUB_TOKEN }}` or
`${{ github.token }}`. Its power is limited by `permissions:`:

```yaml
permissions:
  contents: read
```

The exam doesn't need it, but `gh`-style automation inside workflows uses it.

## Contexts – the `${{ }}` objects

| Context | Example value | Use |
|---|---|---|
| `github` | `github.event_name` = `push` | event info, ref, sha, actor |
| `env` | `env.MODE` | your `env:` values |
| `secrets` | `secrets.GITHUB_TOKEN` | secrets |
| `needs` | `needs.testai.result` | dependency results |
| `matrix` | `matrix.os` | matrix values |
| `runner` | `runner.os` = `Linux` | runner info |
| `steps` | `steps.id.outputs.x` | outputs of previous steps |
| `job` | `job.status` | status of current job |

## `${{ }}` vs `$VAR` – a classic confusion

```yaml
- run: echo "hello $NAME"          # shell variable, expanded by bash at runtime
  env: { NAME: world }

- run: echo "hello ${{ env.NAME }}" # expression, expanded by GitHub BEFORE the shell runs
  env: { NAME: world }
```

Rules of thumb:

- `run:` scripts → mostly `$VAR` (shell).
- `if:`, `with:`, `env:` values, `needs:`, job names → `${{ }}` expressions.
- `if:` can omit `${{ }}` (it is an expression anyway): `if: github.event_name == 'push'`.

## Default variables always present in the shell

`GITHUB_SHA`, `GITHUB_REF`, `GITHUB_WORKSPACE`, `GITHUB_ACTOR`, `CI=true`, ...
Useful for debugging: `env | sort` in a step.

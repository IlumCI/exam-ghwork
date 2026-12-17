# Actions and `uses:` (checkout first)

An **action** is a reusable program you call with `uses:`. Actions can come from:

- the GitHub Marketplace (e.g. `actions/checkout`),
- another public repo (`owner/repo@ref`),
- your own repo (`.github/actions/my-action`),
- a published Docker image.

## Syntax

```yaml
- uses: actions/checkout@v6
  with:
    fetch-depth: 0
```

- `owner/repo@version` – version can be a tag (`v6`), branch (`main`) or commit SHA
  (SHA is the most secure).
- `with:` passes inputs.

## `actions/checkout` – the one used in the exam

```yaml
- uses: actions/checkout@v6
```

It clones the repository into the runner's working directory. Without it:

- no source files exist in the job,
- `./oras-testas.sh` would fail with *No such file or directory*.

Useful inputs:

| Input | Default | Meaning |
|---|---|---|
| `fetch-depth` | `1` | commits fetched; `0` = full history |
| `ref` | the triggering ref | branch/SHA to check out |
| `path` | `.` | clone into a subfolder |
| `submodules` | `false` | also fetch submodules |

## Other very common actions

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20

- uses: actions/setup-python@v5
  with:
    python-version: '3.12'

- uses: actions/upload-artifact@v4
  with:
    name: logs
    path: out/
```

## `uses` vs `run`

| | `uses:` | `run:` |
|---|---|---|
| What | an action (packaged code) | a shell command |
| Example | `actions/checkout@v6` | `./oras-testas.sh` |
| Needs `with:` | optional inputs | – (use `env:` / `working-directory:`) |

## Finding actions

- Marketplace: <https://github.com/marketplace/action>
- Or search the repo: `gh search repos checkout --owner actions`

In the exam you only need `actions/checkout@v6` – twice (once per test job) – plus
plain `run:` steps.

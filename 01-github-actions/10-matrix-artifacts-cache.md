# Matrix, artifacts, caching (extra toolkit)

Not required by the exam's workflow, but standard GitHub Actions basics.

## Matrix – repeat a job with different values

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false        # don't cancel the others when one fails
      matrix:
        os: [ubuntu-latest, macos-latest]
        python: ['3.10', '3.12']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
      - run: ./oras-testas.sh
        working-directory: failai
```

This creates 4 jobs (2 OS × 2 Python versions). Values are read via `matrix.<name>`.

- `include:` adds extra combinations.
- `exclude:` removes combinations.

## Artifacts – keep files from a run

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: test-logs
    path: failai/*.log
```

Download later from the run page, or:

```yaml
- uses: actions/download-artifact@v4
  with:
    name: test-logs
```

```bash
gh run download <run-id>          # from the terminal
```

## Caching – speed up dependencies

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
```

Or let setup actions cache for you (`cache: npm` in setup-node).

## Services (databases etc.)

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
```

## Priority for the exam

Matrix/artifacts/caching are **not needed** for the exam tasks. The must-knows are:
workflow anatomy, `on`, jobs, steps, `uses: actions/checkout`, `run`,
`working-directory`, `needs`, and exit codes.

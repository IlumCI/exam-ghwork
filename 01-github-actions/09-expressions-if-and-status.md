# Expressions, `if:` and status functions

`if:` accepts an expression. It is evaluated before the step/job runs.

## Operators

| Operator | Meaning |
|---|---|
| `==` `!=` | equality (case-insensitive for strings) |
| `>` `<` `>=` `<=` | numeric compare |
| `&&` `||` `!` | and / or / not |
| `( )` | grouping |

```yaml
if: github.event_name == 'pull_request'
if: github.ref == 'refs/heads/main'
if: contains(github.event.head_commit.message, '[skip ci]')
```

## Functions

| Function | Example |
|---|---|
| `success()` | default: run only if previous steps succeeded |
| `failure()` | run only if something failed |
| `always()` | run regardless (cleanup, artifact upload) |
| `cancelled()` | run if the run was cancelled |
| `contains(s, sub)` | `contains(github.ref, 'main')` |
| `startsWith(s, p)` | `startsWith(github.ref, 'refs/tags/')` |
| `endsWith(s, p)` | |
| `fromJSON(s)` | parse JSON |

## Status functions change the default

By default every job/step has an implicit `if: success()`. Writing `if: failure()`
replaces it:

```yaml
- name: Upload logs on failure
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: logs
    path: logs/

- name: Always runs
  if: always()
  run: echo cleanup
```

`if: always()` on a job with `needs` also defeats the "needed job failed → skip".

## Truthiness

Empty string and `false` are falsy; a non-empty string is truthy. `needs.build.result`
is a string: `'success'`.

## The exam's workflow could use `if` like this

```yaml
  diegimas:
    needs: [testai, ribu-testai]
    if: success()          # implied by default anyway
```

But since `needs` alone already gives "wait for both and skip on failure", plain
`needs: [testai, ribu-testai]` is enough – which is what task 4 expects.

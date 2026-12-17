# YAML for workflows

YAML is indentation-based. Every workflow file is YAML, so half of the workflow
mistakes are YAML mistakes.

## The rules that matter

1. **Indent with spaces, never tabs.** A tab character anywhere in the indentation
   is an error: `found character '\t' that cannot start any token`.
2. Indentation defines nesting. Two children of the same parent must start at the
   same column.
3. `key: value` is a mapping; `- item` is a list entry.
4. `#` starts a comment (to the end of the line).
5. Strings usually need no quotes, but quote when the value contains `: `, `#`,
   starts with `{`, `[`, `*`, `&`, `!`, `|`, `>`, `%`, `@`, or could be read as a
   number/boolean.

## Map, list, nested

```yaml
name: Demo            # map entry
on: [push, pull_request]   # inline list
jobs:                 # map entry whose value is a map
  build:              # job id
    runs-on: ubuntu-latest
    steps:            # list
      - run: echo one
      - run: echo two
```

Equivalent style for the `steps` list:

```yaml
    steps:
      - name: First
        run: echo one
      - name: Second
        run: echo two
```

## The `on` key trap

In YAML 1.1, `on` is a boolean (`true`). GitHub's parser knows its own schema and
treats `on:` as the trigger key, so just write it as `on:`. If you quote it
(`"on":`), it still works, but you never need to.

## Strings

```yaml
run: echo "Hello: World"     # needs quotes because of ": "
run: echo Hello World       # fine unquoted
if: github.event_name == 'push'   # single quotes inside expressions
```

## Multi-line strings

```yaml
- name: Multi-line script
  run: |
    echo "line 1"
    echo "line 2"
```

- `|` keeps line breaks.
- `>` joins lines with spaces (folds them).

## Boolean and null values

```yaml
continue-on-error: true
fetch-depth: 0
submodules: false
```

## Empty values

An empty value means `null`; in workflows `push:` with nothing after it means
"all pushes, no filters":

```yaml
on:
  push:
  pull_request:
```

## Common YAML errors and what they mean

| Error message | Cause |
|---|---|
| `mapping values are not allowed in this context` | often a `: ` inside an unquoted string, or bad indentation |
| `could not find expected ':'` | missing colon or wrong indentation |
| `found character '\t' ...` | tab used for indentation |
| `did not find expected '-' indicator` | list item misaligned |
| Workflow runs but job missing | job key accidentally nested inside another job |

## Tools to check YAML before pushing

```bash
python3 -c 'import yaml,sys; yaml.safe_load(open(".github/workflows/oras.yml"))'
# or
ruby -ryaml -e 'YAML.load_file(".github/workflows/oras.yml")'
```

The exam itself reminds you: "YAML įtraukoms naudok tarpus" – *use spaces for YAML
indentation*.

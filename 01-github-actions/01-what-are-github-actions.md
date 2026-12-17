# What are GitHub Actions?

GitHub Actions is GitHub's built-in **CI/CD** system. CI = Continuous Integration
(run tests automatically on every change), CD = Continuous Delivery/Deployment (ship
the result automatically).

You describe work in a **workflow file** (YAML), commit it to the repo, and GitHub runs
it on servers ("runners") whenever a chosen **event** happens (push, pull request, ...).

## Vocabulary (the 6 words you must know)

| Term | Meaning |
|---|---|
| **Workflow** | One YAML file in `.github/workflows/`. The whole automated process. |
| **Event (trigger)** | What starts the workflow: `push`, `pull_request`, `workflow_dispatch`, `schedule`, ... |
| **Job** | A unit of work inside the workflow. Jobs run **in parallel by default**, each on its own fresh runner. |
| **Step** | One task inside a job. Steps run **in order**, in the same runner. A step is either `uses:` (an action) or `run:` (a shell command). |
| **Action** | A reusable package of code, e.g. `actions/checkout` (fetches your repo). From the Marketplace or your own repo. |
| **Runner** | The virtual machine executing a job, e.g. `ubuntu-latest`. Fresh for every job: nothing carries over between jobs. |

## Where workflow files live

```
my-repo/
└── .github/
    └── workflows/
        └── oras.yml      ← any *.yml or *.yaml file here is a workflow
```

Multiple workflows can exist; all of them are evaluated for each event.

## The smallest useful workflow

```yaml
name: Hello
on: push
jobs:
  say-hi:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello from GitHub Actions"
```

What happens on a push:

1. GitHub sees the push event.
2. It matches workflows whose `on:` includes `push`.
3. For each job, it starts a fresh VM (`ubuntu-latest`).
4. It runs the steps in order.
5. The job is **green** (success) only if every step exits with code `0`
   (see `11-exit-codes-in-ci.md`).

## How it relates to the exam

The exam repo `oras-kartojimas` contains:

- `failai/oras.sh` – the program under test,
- `failai/oras-testas.sh` – a test script (3 checks),
- `.github/workflows/oras.yml` – the workflow that runs the tests on every push
  and pull request.

In task 5 you push a **broken** `oras.sh` together with a workflow, watch
`ribu-testai` fail (red), fix the bug, push again, and watch everything pass (green).
That red → green cycle inside one Pull Request is exactly what CI is for.

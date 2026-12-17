# gh repo commands

`gh repo` works with repositories on GitHub.

```bash
gh auth login          # first time: authenticate (browser or token)
gh auth status         # check
```

## View repo info (used in the exam's teacher check)

```bash
gh repo view dkoncius/oras-sablonas --json isTemplate,visibility
# {"isTemplate":true,"visibility":"PUBLIC"}
```

- `--json` picks machine-readable fields; without it you get a human view.
- `isTemplate` = true means the "Use this template" button exists.
- `visibility` = PUBLIC means everyone can see it.

Useful fields for `--json`: `name`, `owner`, `description`, `isFork`, `isTemplate`,
`visibility`, `defaultBranchRef`, `url`.

## Other common ones

```bash
gh repo clone OWNER/NAME          # clone to local disk
gh repo create NAME --public --clone      # new repo, then clone it
gh repo create NAME --private
gh repo fork OWNER/NAME --clone   # fork someone's repo and clone your fork
gh repo view --web               # open in the browser
```

## Template creation

There is no `gh repo create --from-template` in all versions, so the exam does it on the website:
**github.com/dkoncius/oras-sablonas → Use this template → Create a new repository**,
name `oras-kartojimas`, visibility **Public**.

Newer gh versions have:

```bash
gh repo create oras-kartojimas --template dkoncius/oras-sablonas --public --clone
```

If your version supports it, that is the terminal equivalent of the same thing.

## Summary table

| Task | Command |
|---|---|
| clone your repo | `gh repo clone YOU/oras-kartojimas` |
| inspect template status | `gh repo view OWNER/REPO --json isTemplate,visibility` |
| create from scratch | `gh repo create NAME --public --clone` |
| contribute to someone's repo | `gh repo fork OWNER/REPO --clone` |

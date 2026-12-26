# bellcheck-action

Planned GitHub Action that runs [Bellcheck](https://github.com/bellcheck-org/bellcheck) on a Soroban repository and uploads the SARIF report to GitHub code scanning.

> **Status:** planned for after the POC. This repository has no `action.yml` yet on purpose: we do not publish an action before it runs.

## Planned interface

| Input | Default | Purpose |
|---|---|---|
| `path` | `.` | Crate or workspace to scan. |
| `fail-on` | `error` | Exit code 1 when a finding has this severity or higher: `error`, `warn` or `never`. |
| `stellar-cli-version` | empty (detect) | Passed to `bellcheck scan --stellar-cli`. |
| `sarif-file` | `bellcheck.sarif` | Where the SARIF 2.1.0 report is written. |

## Planned usage

```yaml
name: Bellcheck

on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  bellcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: bellcheck-org/bellcheck-action@v1
        with:
          path: contracts
          fail-on: error
```

The action will run `bellcheck scan --format sarif --output <sarif-file>`, leave the file for `github/codeql-action/upload-sarif`, and return the Bellcheck exit code.

## Why it is separate

GitHub Actions work better in their own repository, so others can reference `bellcheck-org/bellcheck-action@v1` with version tags. The Bellcheck tool, its fixtures and the recorded testnet evidence live in [bellcheck](https://github.com/bellcheck-org/bellcheck).

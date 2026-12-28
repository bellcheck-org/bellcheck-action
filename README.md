# bellcheck-action

GitHub Action that runs [Bellcheck](https://github.com/bellcheck-org/bellcheck) on a Soroban repository, writes a SARIF 2.1.0 report, and uploads it to GitHub code scanning.

Landing page and sample report: <https://bellcheck-org.github.io/bellcheck/>. Testnet evidence and contract IDs: [`docs/EVIDENCE.md`](https://github.com/bellcheck-org/bellcheck/blob/main/docs/EVIDENCE.md).

Bellcheck finds Stellar Protocol 28 and 30 migration pitfalls: a `MuxedAddress` used as a storage key (BELL001), a plain `Address` destination that rejects `W` addresses (BELL002), a `MuxedAddress::id()` read where the base may be a contract (BELL003), a custom account `__check_auth` with no external executable reference arm (BELL004), and soroban-sdk and stellar-cli version mismatches (BELL005).

## Usage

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

The action installs the `bellcheck` binary from the Bellcheck repository with `cargo install`, runs `bellcheck scan`, uploads the SARIF file to GitHub code scanning, and returns the Bellcheck exit code.

Rust and Cargo must be on the runner. GitHub-hosted `ubuntu-latest` runners have them. If you use a smaller runner, add `dtolnay/rust-toolchain@stable` before this action.

## Inputs

| Input | Default | Purpose |
|---|---|---|
| `path` | `.` | Crate or workspace to scan. |
| `fail-on` | `error` | Exit code 1 when a finding has this severity or higher: `error`, `warn` or `never`. |
| `stellar-cli-version` | empty (detect) | Passed to `bellcheck scan --stellar-cli`. Empty means run `stellar` on PATH if present. |
| `sarif-file` | `bellcheck.sarif` | Where the SARIF report is written. |
| `upload-sarif` | `true` | Upload the SARIF file to GitHub code scanning. Needs `security-events: write`. |

## Outputs

| Output | Purpose |
|---|---|
| `exit-code` | Exit code from `bellcheck scan`: `0` clean, `1` findings at or above `fail-on`, `2` usage error, `3` internal error. |

## Notes

- The action builds the tool from the Bellcheck repository on each run. Use `@v1`, or pin a commit SHA for a fixed version. The `v1` tag follows the latest 1.x change. The action has a [`v1` release](https://github.com/bellcheck-org/bellcheck-action/releases/tag/v1). Bellcheck also publishes a prebuilt Linux binary in its [Releases](https://github.com/bellcheck-org/bellcheck/releases/latest); the action still builds from source so each job uses the exact tagged code.
- The scan is offline. It reads Rust source and `Cargo.lock` in the checked-out repository. It never builds or runs the scanned code.
- The `bellcheck chain` command reads a deployed contract over Stellar RPC. The action does not run it.
- BELL002 and BELL003 are review prompts, not proof of a bug. Treat warnings as questions.

## License

Apache-2.0. See [LICENSE](LICENSE).

## Testing a change

The [example workflow](.github/workflows/example.yml) runs the local action on a pinned Soroban deposit contract. It expects one BELL002 warning. Upload is disabled to keep deliberate fixture findings out of code scanning. To test a workflow change locally, generate the same report and run the workflow’s jq check.

```sh
bellcheck scan ../bellcheck-fixtures/fixtures/contracts/bell002_broken --stellar-cli 30.0.1 --format sarif --output bellcheck.sarif --fail-on never
```

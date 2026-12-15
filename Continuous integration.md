# Continuous integration

The GitHub Action installs a release archive, checks it against `checksums.txt`, and runs the binary. It does not use `go install`.

```yaml
- uses: omni-line/omni-audit@v0.15.2
```

Pin the action to a release tag. A floating `@main` follows the workflow file, and the default binary is then the latest GitHub release.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `path` | `.` | Directory or manifest, relative to the workspace |
| `args` | empty | Extra flags, parsed like a shell command. Example: `--safe-namespace '@acme/*' --min-severity high` |
| `version` | the tag of the action, or `latest` when the ref is a branch or SHA | Release to download, such as `v0.15.2` |
| `sarif` | `false` | Write SARIF to `sarif-file` instead of text to the log |
| `sarif-file` | `omni-audit.sarif` | Path when `sarif` is true |

## Outputs

| Output | Meaning |
| --- | --- |
| `exit-code` | 0, 1, or 2. The step still exits with that code |
| `sarif-file` | Set when `sarif` is true |

Run the workflow from the repository root so SARIF paths stay repository-relative.

## Code scanning

```yaml
- uses: omni-line/omni-audit@v0.15.2
  with:
    sarif: true
    args: --strict
- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with:
    sarif_file: omni-audit.sarif
```

`if: always()` uploads the file when the scan exits 1. The file declares rules OA001 through OA008. A tree scan reports OA007 only with `--filescan` in `args`, and never reports OA008. Levels are on [[Output]].

## Shell

```bash
omni-audit --format sarif --strict > omni-audit.sarif
```

A module-proxy `go install` has no release checksum. The action and the release archives do. Verification commands are in [SECURITY.md](https://github.com/omni-line/omni-audit/blob/main/SECURITY.md#verifying-releases).

## A quiet job

```bash
omni-audit --min-severity high --strict --no-marketing --format json
```

`--only malicious,typosquat,registry_config,install_hook` makes no network requests, which matters for a runner with no outbound registry access. You give up the unclaimed-name check. `--no-unclaimed` is the same network outcome and keeps every other check, including shadow registries.

## What the action does not pin

`args` is evaluated by the shell in the composite action, the same way a `run:` step is. Treat it as workflow-author input.

Windows ARM64 runners are not a published archive. Linux and macOS x86_64 and arm64, and Windows x86_64, are.

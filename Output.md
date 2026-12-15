# Output

```bash
omni-audit --format text     # default
omni-audit --format json
omni-audit --format sarif
omni-audit --agent           # compact JSON, for another program
```

`--format` is `text`, `json`, or `sarif`. JSON and SARIF go to stdout. Text findings go to stdout. The banner, warnings, summary, and marketing footer go to stderr, so a pipe of stdout stays machine-readable.

## Text

The default is a short report: one line per finding, grouped by check, then a summary of manifests, lockfiles, config files, hook files, installed packages, scanned files, and findings. `-v` / `--verbose` adds the package URL and prints every warning. `-q` / `--quiet` prints findings only.

Values taken from scanned files are escaped before they are printed. A finding cannot smuggle a terminal sequence or a second line into the log.

Color is `--color auto` (default), `always`, or `never`. In `auto`, color is on when stderr is a terminal. Any non-empty `NO_COLOR` turns it off. `FORCE_COLOR` turns it on for a pipe. `--agent` forces color off.

## JSON

`schema_version` is `1`. Adding a field is not a break. Removing or renaming one bumps the version.

| Field | Meaning |
| --- | --- |
| `schema_version` | `1` |
| `version` | The binary version |
| `complete` | False when any warning was recorded |
| `decision` | `allow`, `block`, or `unknown`. Set by `check` and `--agent` |
| `checks` | Reasons that ran: `malicious`, `unclaimed`, `typosquat`, `shadow_registry`, `registry_config`, `install_hook`, minus any you disabled, plus `filesystem` with `--filescan`. The `filescan` and `integrity` commands list only their own reason |
| `findings` | Always an array |
| `actions` | Present when `decision` is set. Empty array when there is no rename |
| `warnings` | Omitted when empty |
| `stats` | Counts below |
| `sponsor` | Omitted with `--no-marketing`, `-q`, or `--agent` |

### Finding

`ecosystem`, `package`, `version`, `manifest`, and `reason` are the stable fields. The rest are additive and omitted when empty.

| Field | Meaning |
| --- | --- |
| `id` | `OA001` … `OA008` |
| `fingerprint` | First 16 bytes of SHA-256, hex. See [[Baselines]] |
| `line` | 1-based |
| `group` | Manifest section (`dependencies`, `require-dev`, …) |
| `severity` | `low`, `medium`, `high`, `critical` |
| `namespace`, `namespace_status` | npm scope or Packagist vendor. Status is `claimed`, `unclaimed`, or `unknown` |
| `registry` | Host, for a shadow-registry finding |
| `url`, `resolved_url` | Advisory or lockfile URL, redacted. For an integrity finding, the current and the recorded SHA-256 |
| `remediation` | What to do |
| `kind` | Technique-specific label. See each check page |
| `distance`, `suggestions`, `target_rank`, `technique`, `suggestion_url` | Typosquat |
| `message` | Human text. Install-hook, registry-config, filesystem, and integrity findings use this |
| `ids`, `campaign` | `MAL-` identifiers and, when the advisory names one, the campaign |

### Stats

`manifests`, `lockfiles`, `config_files`, `hook_files` (omitted at 0), `installed_packages` (omitted at 0), `scanned_files` (files the [[Filesystem scan]] examined, omitted at 0), `packages` (declarations), `resolved_packages` (lockfile rows with a URL, the ones judged for [[Shadow registries]]; most `pnpm-lock.yaml` rows have none), `unique_packages` (distinct names sent to a registry), `findings`, `skipped` (`--ignore` and `--safe-namespace`), `errors` (warning count), `suppressed` (baseline, omitted at 0), `duration_ms`.

### Warnings

`kind` is `walk`, `manifest`, `registry`, `namespace`, `lockfile`, `config`, `installed`, or `filesystem`. `message` says what failed. A registry failure is never turned into a clean package.

## SARIF

SARIF 2.1.0, one run, eight rules. Upload it with `github/codeql-action/upload-sarif`. See [[Continuous integration]].

| Rule | `name` |
| --- | --- |
| OA001 | `UnclaimedPackageName` |
| OA002 | `UnexpectedPackageSource` |
| OA003 | `TyposquatPackageName` |
| OA004 | `KnownMaliciousPackage` |
| OA005 | `RiskyRegistryConfiguration` |
| OA006 | `SuspiciousInstallHook` |
| OA007 | `FilesystemMalwareOrInjection` |
| OA008 | `IntegrityBaselineDrift` |

Result level and `security-severity`:

| Severity | Level | Score |
| --- | --- | --- |
| `critical` | error | 9.0 |
| `high` | error | 8.1 |
| `medium` | warning | 5.5 |
| `low` | warning | 3.1 |

The partial fingerprint key is `omniAudit/v1`, and the value is the same fingerprint as JSON. Paths are relative to the working directory, with forward slashes.

## `--agent`

Forces JSON, one line, no color, no `sponsor`. `decision` and `actions` are always present. It cannot be combined with `--format text` or `--format sarif`.

## Marketing footer

Text on a terminal, and JSON unless you opt out, include a short Omni Line footer. `--no-marketing` and `OMNI_AUDIT_NO_MARKETING` (any truthy value: `1`, `true`, `yes`) hide it. `--marketing` forces the text footer when stdout is a pipe. `-q` hides it too. The product line is a self-hosted registry: one UI, one API, your infrastructure. Docs: [omniline.app/docs](https://omniline.app/docs).

The JSON object is `sponsor.name`, `sponsor.url`, `sponsor.docs_url`, and `sponsor.message`. CI that parses `findings` can ignore it.

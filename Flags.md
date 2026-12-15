# Flags

Flags work before or after the path. There is at most one path. Repeatable flags also accept a comma-separated list.

## Scan

| Flag | Default | Effect |
| --- | --- | --- |
| `--format` | `text` | `text`, `json`, or `sarif`. See [[Output]] |
| `--timeout` | `10s` | Per registry request. Must be positive |
| `--concurrency` | `16` | Parallel registry checks, from 1 to 256 |
| `--retries` | `2` | Retries for 429, 5xx, and network errors, from 0 to 10 |
| `--installed` | off | Also walk `node_modules` and virtualenvs. See [[Install hooks]] |
| `--version` | | Print the version and exit 0 |
| `-h`, `--help` | | Usage, exit 0 |

## Which checks run

| Flag | Effect |
| --- | --- |
| `--only LIST` | Run only these: `unclaimed`, `shadow_registry`, `typosquat`, `malicious`, `registry_config`, `install_hook`, `filesystem`. Cannot be combined with a `--no-*` check flag |
| `--no-unclaimed` | Skip public-registry existence checks. No network |
| `--no-sources` | Skip shadow-registry findings. Lockfiles are still read for malware |
| `--no-typosquat` | Skip the corpus comparison |
| `--no-malicious` | Skip OpenSSF `MAL-` advisories |
| `--no-registry-config` | Skip package-manager config |
| `--no-install-hook` | Skip install hooks, including the `--installed` walk |
| `--filescan` | Also run the [[Filesystem scan]]. Off by default |
| `--custom-hashes FILE` | With `--filescan` or `--only filesystem`: extra SHA-256 indicators, one hex digest per line |

`check` does not accept `--only` or the `--no-*` flags other than `--no-typosquat`. See [[Check command]].

`filescan` and `integrity` are separate commands with a shorter set of flags. See [[Filesystem scan]] and [[Integrity baselines]].

## Typosquats

| Flag | Default | Effect |
| --- | --- | --- |
| `--distance` | `2` | `1` or `2` |
| `--no-scope-peers` | off | Do not compare names inside namespaces the scan already contains |
| `--scope NS` | | Also peer-check this namespace. Still applies with `--no-scope-peers`. Example: `@acme` |
| `--allow NAME` | | Exact name, typosquat only |

## Suppression and policy

| Flag | Effect |
| --- | --- |
| `--baseline FILE` | Hide fingerprints from a previous report. See [[Baselines]] |
| `--ignore GLOB` | Skip the package name for every check |
| `--safe-namespace GLOB` | Skip the namespace for every check except install hooks |
| `--exclude GLOB` | Skip a directory name or a path relative to the scan root |
| `--expected-host HOST` | Flag every lockfile host that is not in this list. See [[Shadow registries]] |

## Gating

| Flag | Default | Effect |
| --- | --- | --- |
| `--fail-on` | `any` | `any` exits 1 on a finding at or above `--min-severity`. `none` exits 0 |
| `--min-severity` | `low` | `low`, `medium`, `high`, or `critical` |
| `--strict` | off | Exit 2 when the scan is incomplete and nothing else failed |

`check` exits 2 on an incomplete lookup even without `--strict`. See [[Exit codes]].

## Presentation

| Flag | Default | Effect |
| --- | --- | --- |
| `--color` | `auto` | `auto`, `always`, `never`. `NO_COLOR`, `FORCE_COLOR` |
| `-q`, `--quiet` | off | Findings only. No banner, warnings, summary, or marketing |
| `-v`, `--verbose` | off | URLs and every warning |
| `--no-marketing` | off | Hide the footer and the JSON `sponsor`. Also `OMNI_AUDIT_NO_MARKETING` |
| `--marketing` | off | Force the text footer when stdout is not a terminal |
| `--agent` | off | Compact JSON, no marketing, with `decision` and `actions`. Rejects a non-JSON `--format` |

## Environment

| Variable | Effect |
| --- | --- |
| `NO_COLOR` | Any non-empty value disables color in `auto` |
| `FORCE_COLOR` | Enables color for a non-terminal in `auto` |
| `OMNI_AUDIT_NO_MARKETING` | `1`, `true`, `yes`, or `on` hides marketing |
| `HTTPS_PROXY`, `NO_PROXY` | Standard Go proxy settings for registry calls |

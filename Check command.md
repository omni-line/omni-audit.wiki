# Check command

```bash
omni-audit check --ecosystem npm lodash
omni-audit check --ecosystem pypi requests urllib3
omni-audit check --ecosystem npm --agent crossenv
```

`check` looks up names you are about to add. It does not walk a tree. Pass the package name, not a version spec: `lodash`, not `lodash@4`. `--ecosystem` is required. The ids are on [[Ecosystems]].

## Checks that run

| Check | Runs |
| --- | --- |
| [[Unclaimed names]] | Always |
| [[Typosquats]] | Unless `--no-typosquat` |
| [[Malicious packages]] | Always. There is no `--no-malicious` on this command |

[[Shadow registries]], [[Registry configuration]], and [[Install hooks]] need files. They are not part of `check`, and `checks` in the JSON omits them.

A name the ecosystem would reject is an error before any request. Several names are checked in one invocation.

## Decision

`check` always sets `decision`. `--agent` does the same on a tree scan. See [[Output]].

| `decision` | Meaning |
| --- | --- |
| `allow` | No finding at or above `--min-severity`, and every lookup finished |
| `block` | At least one finding is at or above `--min-severity` |
| `unknown` | A lookup failed and nothing blocked. This is not a clean name |

`actions` is present whenever `decision` is. It is an empty list when there is nothing to apply. The only action is `rename`, and only for a typosquat with one suggestion at distance 1:

```json
{"type":"rename","ecosystem":"npm","package":"crossenv","replacement":"cross-env","confidence":"high"}
```

Distance 2, or two equally close names, is left for a person.

## Exit codes

`check` treats an incomplete result as a failure even without `--strict`.

| Code | Meaning |
| --- | --- |
| 0 | `allow` |
| 1 | `block` |
| 2 | `unknown`, or a usage error (missing ecosystem, bad name, bad flag) |

`--fail-on none` still returns 0 when there are findings. A failed lookup still returns 2.

## Flags this command accepts

`--format`, `--timeout`, `--concurrency`, `--retries`, `--fail-on`, `--strict`, `--min-severity`, `--color`, `-q` / `--quiet`, `--no-marketing`, `--marketing`, `-v` / `--verbose`, `--version`, `--no-typosquat`, `--distance`, `--no-scope-peers`, `--agent`, `--baseline`, `--safe-namespace`, `--ignore`, `--allow`, `--scope`.

It does not accept `--only`, `--no-unclaimed`, `--no-malicious`, `--no-sources`, `--no-registry-config`, `--no-install-hook`, `--installed`, `--exclude`, or `--expected-host`.

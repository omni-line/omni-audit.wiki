# Check command

```bash
omni-audit check --ecosystem npm lodash
omni-audit check --ecosystem pypi requests urllib3
omni-audit check --ecosystem npm --agent crossenv
omni-audit check --ecosystem npm --agent chalk@5.6.2
```

`check` looks up names you are about to add. It does not walk a tree. `--ecosystem` is required. The ids are on [[Ecosystems]].

## Names and versions

Pass a package name, or a name with the exact version you will install (since v0.14.0):

| Ecosystem | With a version |
| --- | --- |
| npm, Go, Cargo, RubyGems | `name@1.2.3` (`@scope/name@1.2.3`, `module@v1.2.3`) |
| PyPI | `name==1.2.3` |
| Composer | `vendor/name:1.2.3` |
| Maven | `group:artifact:1.2.3` |
| Docker, Conan | No version |

A range (`chalk@^5`) is a usage error. The registry and typosquat checks use the bare name. The version only matters for a package with some malicious versions: without one, the finding is `high` and lists `affected_versions`; with a version outside that list, the result is `allow`; with a listed one, it is `critical`. See [[Malicious packages]].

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

`actions` is present whenever `decision` is. It is an empty list when there is nothing to apply. The only action is `rename`, for a plain typo (since v0.15.1). All of these must hold:

* The name does not exist on the registry: there is an `unclaimed` finding for it.
* The typosquat has one suggestion, at distance 1.
* The name has at least 6 letters and digits.

```json
{"type":"rename","ecosystem":"pypi","package":"reqeusts","replacement":"requests","confidence":"high"}
```

A name that exists is never renamed, even one edit from a popular package. It may be a different real package (`authx` and `authy` on PyPI) or a published typosquat (`crossenv`): it is blocked, and a person picks the package. A failed lookup, distance 2, two equally close names, and short names are also left for a person.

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

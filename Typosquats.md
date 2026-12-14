# Typosquats

`reason=typosquat`, rule **OA003**. Offline. Each declared name is compared with an embedded snapshot of popular packages, and with other names in the same namespace. A scan does not generate candidate squats and ask the registry which of them exist. It asks whether a name you already depend on is one or two edits from a popular one.

## Distance

The distance is optimal string alignment: insert, delete, substitute, and transposition of two adjacent characters count as one edit. `reqeusts` is one edit from `requests`. Separators `-`, `_`, and `.` are stripped before a second comparison, so `crossenv` is one edit from `cross-env`. Comparison is on bytes. Package names are ASCII. A non-ASCII lookalike scores as a larger distance and is often missed past the cap.

`--distance` is `1` or `2`. The default is `2`.

## Techniques

`technique` says which edit was observed:

| `technique` | Meaning |
| --- | --- |
| `case` | Letter case only |
| `separator` | Only `-`, `_`, or `.` differ |
| `transposition` | Two adjacent characters swapped |
| `extra-character` | One extra character |
| `missing-character` | One character missing |
| `substitution` | One character replaced |
| `multiple-edits` | Two edits |

`suggestions` lists up to three popular names. `suggestion_url` is the public page of the first. `target_rank` is that name's rank in the corpus when it came from the popular list. `distance` is the edit count.

## Kinds and severity

| `kind` | When | Severity |
| --- | --- | --- |
| `popular` | Near a high-download package, distance 1 | `critical` |
| `popular` | Near a high-download package, distance 2 | `high` |
| `scope-peer` | Near another name in the same namespace, distance 1 | `high` |
| `scope-peer` | Near another name in the same namespace, distance 2 | `medium` |

Scope peers are the namespaces already present in the scan, plus any `--scope` you pass (for example `@acme`). `--no-scope-peers` turns off the automatic ones. Explicit `--scope` still applies. Two popular packages in the same namespace are not reported as typos of each other (`laravel/sail` is not a typo of `laravel/pail`).

npm `@types` packages that encode a popular module are trusted and not reported. `@types/scope__pkg` is treated as `@scope/pkg`.

## Allowing a name

`--allow` is an exact name, repeatable or comma-separated, and it applies only to this check. Use it when the name is intentional. `--ignore` skips the name for every check, which is broader than you usually want. See [[Baselines]].

## Agent rename

`--agent` and `check` add an `actions` entry of type `rename` only for a name that does not exist on the registry, with one suggestion at distance 1 and at least 6 letters and digits (since v0.15.1). A name that exists is never renamed, since it may be a real package one edit from a popular one. Everything else is left for a person. See [[Check command]].

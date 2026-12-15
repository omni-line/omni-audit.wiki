# Baselines

Five flags hide findings. They are not interchangeable.

This page is about the findings of a scan. For the hashes of a directory, see [[Integrity baselines]].

| Flag | Matches | Effect |
| --- | --- | --- |
| `--baseline FILE` | Fingerprint | Hides that finding. `stats.suppressed` counts it. The scan still did the work |
| `--ignore GLOB` | Package name | Skips the name before every check, including install hooks |
| `--allow NAME` | Exact package name | Skips the name for [[Typosquats]] only |
| `--safe-namespace GLOB` | Namespace | Skips matching names for every check except [[Install hooks]] |
| `--exclude GLOB` | Path or directory name, relative to the scan root | The walk does not enter it |

`--ignore`, `--safe-namespace`, `--exclude`, and `--expected-host` are repeatable or comma-separated. Globs use `*` and `?`.

`filescan` accepts `--baseline` and `--exclude`. See [[Filesystem scan]].

## Fingerprint

JSON and SARIF share one fingerprint: the first 16 bytes of SHA-256, written as hex. The input is ecosystem, package, report path, and reason, plus the resolved URL when there is one, plus `kind` when there is one. Version and line are not included, so a constraint bump or a moved line still matches the baseline.

The report path is relative to the working directory when the file is inside it, with forward slashes and no leading `./`. Run the tool from the same directory you will use in CI, or the path half of the fingerprint changes.

## Baseline file

`--baseline` accepts either of these, and a file that has both:

* A previous omni-audit JSON report. Every `findings[].fingerprint` is suppressed.
* `{"fingerprints": ["abc…", "def…"]}`

An empty list is valid and suppresses nothing. A file that is neither shape is an error and the process exits 2.

```bash
omni-audit --format json > baseline.json
omni-audit --baseline baseline.json
```

Suppressed findings are absent from text, JSON, and SARIF. They do not fail the build. New findings still do.

## When to use which

Use `--allow` for a name that is a deliberate near-miss of a popular package.

Use `--ignore` for a name that should not be checked at all, including its install scripts.

Use `--safe-namespace '@acme/*'` only after `namespace_status` is `claimed` for that scope. The flag hides the name from the unclaimed check even when the scope is still unclaimed, which is the condition you most want to see. It does not hide an install hook: a namespace you own can still ship a malicious `postinstall`.

Use `--baseline` for findings you have reviewed and will fix later. Commit the file. Do not baseline a `critical` malicious package.

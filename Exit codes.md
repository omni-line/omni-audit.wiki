# Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Clean, or findings that `--fail-on none` or `--min-severity` chose to ignore |
| 1 | At least one finding is at or above `--min-severity`, and `--fail-on` is `any` |
| 2 | Usage error, runtime error, a cancelled scan, or an incomplete scan that the policy treats as a failure |

Findings win. A scan that both found something and could not read a file exits 1, not 2, so `1` always means "a finding is in the report."

## Incomplete scans

`complete` is false when any warning was recorded. Warning kinds are on [[Scanning]].

| Invocation | Incomplete, no finding | Incomplete, with a finding |
| --- | --- | --- |
| Tree scan, default | 0 | 1 |
| Tree scan, `--strict` | 2 | 1 |
| `check` | 2 | 1 |
| `filescan`, default | 0 | 1 |
| `filescan`, `--strict` | 2 | 1 |

`check` sets the unknown-fails policy so a registry timeout is not reported as a safe name. A tree scan does not, unless you pass `--strict`. Use `--strict` in CI when a failed lookup must fail the job.

`integrity check` records no warnings: it exits 0 with no drift and 1 with drift. `filescan` and `integrity` exit 2 when the directory does not exist, and `integrity check` exits 2 when the baseline is missing or cannot be read. See [[Filesystem scan]] and [[Integrity baselines]].

## Severity gate

`--min-severity` defaults to `low`, so every finding fails the build. A finding with no severity is treated as `high`. Rank is `low` < `medium` < `high` < `critical`.

```bash
omni-audit --min-severity high
```

That ignores `low` (a claimed npm scope) and `medium` (a distance-2 scope peer, or plain HTTP). It still fails on `high` and `critical`.

`--fail-on none` prints the report and exits 0 regardless of severity. An incomplete `check`, a usage error, and `--strict` still exit 2.

## Usage errors

Exit 2, with `error:` on stderr: more than one path, a bad `--format`, `--distance` other than 1 or 2, `--timeout` that is not positive, `--concurrency` outside 1–256, `--retries` outside 0–10, `--only` combined with a `--no-*` check flag, `--agent` combined with `--format text` or `--format sarif`, a baseline file of the wrong shape, a `--custom-hashes` line that is not a SHA-256, an unknown ecosystem, or a package name the registry would reject.

`--help` and `--version` exit 0.

Ctrl-C prints `error: interrupted` and exits 2. Findings collected before the cancel are still written.

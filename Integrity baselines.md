# Integrity baselines

`reason=integrity`, rule **OA008**. Offline. `integrity init` records the SHA-256 of every file in a directory. `integrity check` compares the directory with that record and reports each file that was added, modified, or deleted. It does not need a `.git` directory. Since v0.15.0.

```bash
omni-audit integrity init ./release-dir
omni-audit integrity check ./release-dir
```

This is a separate command. A tree scan does not run it, and `--only` does not name it.

This page is about file hashes of a directory. To hide reviewed findings of a scan, see [[Baselines]].

## `integrity init`

Writes the baseline and prints the path and the number of files. The path defaults to the current directory.

| Flag | Default | Effect |
| --- | --- | --- |
| `--output FILE` | `.omni-audit-integrity` | Where to write the baseline. A relative path is under the scanned directory |
| `--exclude GLOB` | | Skip a directory name, or a path relative to the scanned directory. Repeatable or comma-separated |

The file is text, sorted by path, so the same tree always gives the same entries:

```
# omni-audit-integrity-v1
# generated: 2026-12-15T17:38:32Z
# root: /srv/release-dir
# path<TAB>sha256<TAB>size
b.txt	e258d248fda94c63753607f7c4494ee0fcbe92f1a76bfdac795c9d84101eb317	6
src/a.txt	5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03	6
```

Paths use forward slashes. A path that starts with `#`, or contains a tab, a newline, or a backslash, is escaped.

## `integrity check`

| Flag | Default | Effect |
| --- | --- | --- |
| `--manifest FILE` | `.omni-audit-integrity` | The baseline to compare with. A relative path is looked up under the scanned directory first |
| `--exclude GLOB` | | The same as for `init`. Pass the same values, or the excluded files are reported as added |

`--format`, `--agent`, `--fail-on`, `--min-severity`, `--color`, `-q`, `-v`, `--no-marketing`, and `--marketing` mean what they mean on a tree scan. See [[Flags]].

| `kind` | `severity` | Meaning |
| --- | --- | --- |
| `added` | `critical` | A file that is not in the baseline |
| `modified` | `high` | A file whose hash changed |
| `deleted` | `high` | A file in the baseline that is gone |

## What is hashed

Every regular file under the directory, including `node_modules`, `vendor`, `dist`, `build`, and `target`.

Not hashed:

* `.git`, `.svn`, `.hg`, and the caches `bower_components`, `jspm_packages`, `.bundle`, `__pycache__`, `site-packages`, `.eggs`, `.tox`, `.nox`, `.mypy_cache`, `.pytest_cache`, `.ruff_cache`, `.venv`, and `venv`
* anything `--exclude` matches
* the baseline file itself, when it is inside the directory. Only that exact path is left out
* a symlink whose target leaves the directory, FIFOs, and device files

## In the report

| Field | Value |
| --- | --- |
| `package` | The file name |
| `manifest` | The path relative to the scanned directory |
| `ecosystem` | `integrity` |
| `url` | The current SHA-256, for `added` and `modified` |
| `resolved_url` | The SHA-256 in the baseline, for `modified` and `deleted` |

`checks` is `["integrity"]`.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | No drift at or above `--min-severity`, or `--fail-on none`. `init` exits 0 when the baseline was written |
| 1 | Drift at or above `--min-severity` |
| 2 | Usage error, a directory that does not exist, or a baseline that is missing or cannot be read |

## Remediation

Investigate the drift. If it was not expected, restore the directory from a trusted release. Write a new baseline only after that review.

## Limits

A baseline detects change. It does not judge content: a tree that was already compromised when `init` ran is recorded as it is. Store the baseline where the process you are guarding against cannot rewrite it. To look for known malware in a tree, use [[Filesystem scan]].

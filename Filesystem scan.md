# Filesystem scan

`reason=filesystem`, rule **OA007**. Offline. Nothing is executed and nothing is downloaded. The scanner reads the files of a tree, such as a deployed application, a release directory, or a checkout, and reports known malware and injected code. Since v0.15.0.

It is opt-in. A default scan does not run it.

```bash
omni-audit filescan ./deployed-app    # this check alone
omni-audit --filescan                 # a tree scan, plus this check
omni-audit --only filesystem          # a tree scan with this check alone
```

`filescan` takes at most one path, the current directory by default. A path that does not exist is an error and exits 2. On a tree scan with `--filescan`, a walk that fails is a `filesystem` warning and the other checks still run.

## What is flagged

`kind` names the technique. The message describes it. It does not quote the file.

| `kind` | `severity` | What it flags |
| --- | --- | --- |
| `hash_ioc` | `critical` | The SHA-256 of the file is a known indicator, from the embedded list or from `--custom-hashes` |
| `signature` | `critical` or `high` | Marker strings of a known webshell or cryptominer |
| `php_webshell`, `php_exec` | `critical` | A PHP sink next to a decode step or a superglobal, or a shell command fed from request input |
| `js_eval_payload`, `js_shell_exec`, `js_credential_exfil` | `high` | JavaScript or TypeScript that decodes and evaluates, shells out with a payload, or reads a credential and makes a network call |
| `python_exec` | `high` | Python that decodes or downloads next to `exec`, `subprocess`, or `pty.spawn` |
| `shell_reverse` | `critical` | A reverse shell |
| `shell_download_exec` | `high` | A download piped into a shell (`curl \| sh`), or encoded PowerShell |
| `ci_persistence` | `critical` | The shell patterns above in `.git/hooks/` or `.github/workflows/` |
| `upload_script` | `high` | PHP or shell under an upload or image directory, such as `uploads/` or `images/` |
| `magic_mismatch` | `high` | ELF, Mach-O, or PE content, or PHP or shell content, in a file with an image or text extension |
| `trojan_source` | `high` or `medium` | A bidirectional override character (`high`), or a zero-width character between identifier characters (`medium`) |
| `high_entropy` | `medium` | A long, high-entropy line next to a dangerous sink |

A pattern needs two things to fire: obfuscation or untrusted input, and a dangerous sink. A call to `eval` or `exec` by itself is not a finding. `.d.ts` files are skipped by the JavaScript patterns. `js_credential_exfil` needs a read of a credential file or of the environment. The zero-width rule does not apply to JSON or `.d.ts` files.

## What the walk reads

This walk is not the dependency walk on [[Scanning]]. It enters `node_modules`, `vendor`, `dist`, `build`, and `target`, so a payload planted there is seen.

It does not enter `bower_components`, `jspm_packages`, `.bundle`, `.svn`, `.hg`, `__pycache__`, `site-packages`, `.eggs`, `.tox`, `.nox`, `.mypy_cache`, `.pytest_cache`, `.ruff_cache`, `.venv`, or `venv`. Inside `.git` it reads only `hooks/`. `--exclude` adds directory names or globs relative to the scan root.

Symlinked directories are not followed. A symlinked file whose target leaves the scan root is skipped, with a `filesystem` warning. FIFOs and device files are not opened.

A file larger than 2 MiB is hashed in full for `hash_ioc`. The other layers read its first 2 MiB, and a `filesystem` warning records that the file was only partly read.

Entropy scoring skips `dist/`, `build/`, `vendor/`, `node_modules/`, `*.min.js`, and lockfiles, where long dense lines are normal. Hashes, signatures, and patterns still apply there.

## Your own indicators

```bash
omni-audit filescan --custom-hashes iocs.txt
```

The file holds one SHA-256 per line, as 64 hex characters. A `sha256:` or `sha256=` prefix is accepted. Blank lines and lines that start with `#` are ignored. Any other line is an error and exits 2.

## In the report

| Field | Value |
| --- | --- |
| `package` | The file name |
| `manifest` | The path of the file |
| `line` | The first line that matched, 1-based |
| `ecosystem` | A file class: `php`, `javascript`, `python`, `shell`, `ci`, `web`, `binary`, `unicode`, or `file` |
| `group`, `ids` | The signature or indicator that matched, when there is one. A hash indicator is shown as `sha256:` and its first 16 hex characters |

`stats.scanned_files` counts the files examined. `checks` contains `filesystem`. With `--agent`, `decision` is `block` when a finding remains, and `actions` is always empty.

`--baseline` hides reviewed findings by fingerprint. See [[Baselines]].

## Flags of `filescan`

`--custom-hashes`, `--exclude`, `--baseline`, `--format`, `--agent`, `--fail-on`, `--min-severity`, `--strict`, `--color`, `-q`, `-v`, `--no-marketing`, `--marketing`, and `--version`. They mean what they mean on a tree scan. See [[Flags]].

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | No finding at or above `--min-severity`, or `--fail-on none` |
| 1 | A finding at or above `--min-severity` |
| 2 | Usage error, a path that does not exist, or a warning with `--strict` |

## Remediation

Quarantine the file, find out how it arrived, and restore it from a trusted source. Do not execute it.

## Limits

This check is a set of hashes, signatures, and patterns. A payload written to avoid them is not flagged, and a quiet scan is not proof that a tree is clean. To detect any change in a directory you already trust, use [[Integrity baselines]].

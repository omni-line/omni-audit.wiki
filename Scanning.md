# Scanning

```bash
omni-audit                  # current directory
omni-audit ./apps/api       # a directory
omni-audit ./requirements.txt   # one file
```

The path is optional and there is at most one. Flags may appear before or after the path.

## What the walk reads

Discovery is the same for every ecosystem. A file is a manifest when one registered ecosystem claims it. The walk then, separately:

* reads lockfiles for [[Shadow registries]] and [[Malicious packages]]
* reads package-manager config for [[Registry configuration]]
* reads install-time files for [[Install hooks]]

Directories that are never descended into:

`node_modules`, `bower_components`, `jspm_packages`, `vendor`, `.bundle`, `.git`, `.svn`, `.hg`, `dist`, `build`, `target`, `.venv`, `venv`, `__pycache__`, `site-packages`, `.eggs`, `.tox`, `.nox`, `.mypy_cache`, `.pytest_cache`, `.ruff_cache`

`--exclude` adds directory names or globs relative to the scan root. `--installed` is the exception: it enters `node_modules`, `.venv`, `venv`, and `site-packages` for the install-hook check only. See [[Install hooks]].

`--filescan` adds a second walk with its own rules. It reads every file, and it enters `node_modules`, `vendor`, `dist`, `build`, and `target`. See [[Filesystem scan]].

Symlinked directories are not followed. A symlinked file is read only when its target stays inside the scan root. FIFOs and device files are rejected before they are opened, so a hostile tree cannot hang the process. Each file is capped at 10 MiB.

## What is collected from a manifest

Each dependency keeps the name as the registry would see it, the version constraint as written, the section (`dependencies`, `require-dev`, …), and the 1-based line. Local paths, VCS specs, and platform packages are skipped by the parser for that ecosystem. npm aliases are checked under the real package name.

The same name is looked up once per ecosystem, not once per declaration. Every declaration still becomes its own finding when the name is bad, so each file and line is reported.

## Order of checks

1. [[Unclaimed names]] for every distinct dependency, in parallel (`--concurrency`, default 16).
2. Namespace ownership for npm scopes and Packagist vendors, which sets severity.
3. [[Shadow registries]] from lockfile URLs. The same parse feeds [[Malicious packages]].
4. [[Registry configuration]].
5. [[Install hooks]].
6. [[Filesystem scan]], only with `--filescan`.
7. [[Typosquats]], offline, against the embedded corpus.
8. [[Malicious packages]]. A name that is both unclaimed and known malware keeps only the malicious finding, because "claim this name" is the wrong fix for a package the registry has already removed.

Cancellation (Ctrl-C, SIGTERM) stops work that has not started. In-flight registry calls finish or time out. A cancelled scan returns what it has and exits 2.

## Single file

Pointing the command at one manifest still runs the other file-based checks under that file's directory when the path is a directory. When the path is a single file, discovery visits that file. Installed-tree scanning needs a directory.

## Warnings

A problem that does not abort the scan is a warning. `complete` is false when any warning was recorded. Kinds:

| `kind` | Meaning |
| --- | --- |
| `walk` | A path could not be walked, or a symlink left the root |
| `manifest` | A manifest could not be read or parsed |
| `registry` | A name lookup failed. The name is not treated as clean |
| `namespace` | Ownership of a scope or vendor could not be checked. Severity stays high |
| `lockfile` | A lockfile could not be read or parsed |
| `config` | A configuration file could not be read |
| `installed` | An installed-tree path could not be read, or the walk hit its cap |
| `filesystem` | With `--filescan`: a file could not be read, was larger than 2 MiB and only partly read, or is a symlink that leaves the root |

Without `--strict`, warnings do not change the exit code. With `--strict`, any warning exits 2. See [[Exit codes]].

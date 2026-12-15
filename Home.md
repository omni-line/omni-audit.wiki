Omni Audit is a zero-config command-line scanner for supply-chain risk in dependency manifests, lockfiles, and package-manager configuration. It is a single Go binary. A scan does not install packages, and the only network calls are existence checks of package names against public registries.

This wiki describes the behavior released in **v0.15.2**. Source and releases: [omni-line/omni-audit](https://github.com/omni-line/omni-audit).

## What one scan does

A default run walks the tree and performs every check below. Each check has a stable `reason` and a SARIF rule id.

| Check | `reason` | Rule | Network | Page |
| --- | --- | --- | --- | --- |
| Unclaimed public names (dependency confusion) | `unclaimed` | OA001 | Yes | [[Unclaimed names]] |
| Near-misses of popular packages | `typosquat` | OA003 | No | [[Typosquats]] |
| OpenSSF malicious-package advisories | `malicious` | OA004 | No | [[Malicious packages]] |
| Lockfile resolutions outside your proxy | `shadow_registry` | OA002 | No | [[Shadow registries]] |
| Risky registry settings and plaintext tokens | `registry_config` | OA005 | No | [[Registry configuration]] |
| Install-time payloads, and lockfile drift with `--installed` | `install_hook` | OA006 | No | [[Install hooks]] |

`--only malicious,typosquat,registry_config,install_hook` makes no network requests. `--no-unclaimed` is the other way to drop the only networked check.

Two more checks read the files of a tree directly. Both are offline, and a default run does not perform them.

| Check | `reason` | Rule | How to run it | Page |
| --- | --- | --- | --- | --- |
| Known malware and injected code in the files of a tree | `filesystem` | OA007 | `--filescan`, or `omni-audit filescan` | [[Filesystem scan]] |
| Files added, modified, or deleted since a recorded baseline | `integrity` | OA008 | `omni-audit integrity` | [[Integrity baselines]] |

## Commands

| Command | What it does | Page |
| --- | --- | --- |
| `omni-audit [path]` | Scan a tree, or one manifest file | [[Scanning]] |
| `omni-audit check --ecosystem <name> <package>` | Look up names without walking a tree | [[Check command]] |
| `omni-audit filescan [path]` | Look for malware and injected code in the files of a tree | [[Filesystem scan]] |
| `omni-audit integrity init [path]`, `omni-audit integrity check [path]` | Record the hashes of a directory, then report what changed | [[Integrity baselines]] |

`check` runs unclaimed, typosquat, and malicious only. Shadow registry, registry configuration, and install hooks need files on disk.

## Ecosystems

npm, Composer, PyPI, Go, Cargo, RubyGems, Maven, Conan, and Docker Hub. Manifests, registries, and which lockfiles are read are on [[Ecosystems]].

## Output, gating, and CI

* [[Output]] covers text, JSON (`schema_version` 1), SARIF 2.1.0, `--agent`, colors, and the marketing footer.
* [[Baselines]] covers fingerprints, `--baseline`, `--ignore`, `--allow`, `--safe-namespace`, and `--exclude`.
* [[Flags]] is every flag, with its default.
* [[Exit codes]] is 0, 1, and 2, including `--strict` and `--min-severity`.
* [[Continuous integration]] is the GitHub Action, SARIF upload, and a shell install.
* [[Security]] is what leaves the machine, what is never executed, and how hostile files are handled.

## What this tool does not do

Omni Audit is not a CVE scanner, an SBOM generator, or a sandbox. It does not score package age, maintainer changes, or sigstore provenance. It does not parse `Cargo.lock`, `Gemfile.lock`, `go.sum`, Gradle, `conanfile.py`, or images on GHCR, Quay, or ECR. Those gaps are listed on [[Roadmap]].

## Install

Binaries, `go install`, and release verification are on [[Installing]].

# Malicious packages

`reason=malicious`, rule **OA004**. Offline. Every lockfile resolution and every declared dependency is checked against the OpenSSF malicious-packages database (`MAL-` advisories) embedded from [mal-check](https://github.com/omni-line/mal-check) `pkg/maldb`. As of v0.15.2 the snapshot is the OpenSSF data of 2026-12-15, about 243,000 advisories. Fresher data ships when that module is bumped. A scan never downloads it.

## What is compared

Lockfile versions are exact, so they decide. If a lockfile already resolves a name, the manifest range for that same name is not checked again.

A manifest version counts as exact when it is one concrete version: `1.2.3`, `v1.2.3`, or `==1.2.3`. Ranges (`^`, `~`, `*`, commas, spaces, comparison operators) are not exact.

## Severity

| Verdict | `severity` |
| --- | --- |
| This exact version is malware, or every published version is | `critical` |
| Some versions are malware and this declaration is not pinned to a known-clean one | `high`, with `affected_versions` listing the versions and ranges to avoid (since v0.14.0) |
| This exact version is not in the advisory | no finding |

A package that was hijacked once and later republished clean is not reported at the clean version.

`ids` lists the `MAL-` identifiers. `campaign` is set when the advisory names one. `url` points at the advisory. The message names the package and the identifiers. It does not include file contents.

## Interaction with unclaimed names

Registries remove malicious publishes, so the name often 404s. When the same declaration is both `unclaimed` and `malicious`, the unclaimed finding is dropped. The remediation for malware is to remove the package, not to register the name.

## Remediation

Remove the package, delete installed trees and caches, and reinstall from a clean lockfile. If that version was ever installed on a laptop or in CI, treat the environment as compromised and rotate every secret the install could read.

## Coverage gap

Lockfiles that this tool does not parse still contribute their manifest names, but not a pinned version. The list is on [[Ecosystems]]. `--no-malicious` disables the check. `--no-sources` disables shadow-registry findings and still reads lockfiles for this check.

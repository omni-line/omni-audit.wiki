# Security

Report a vulnerability in Omni Audit itself through [SECURITY.md](https://github.com/omni-line/omni-audit/blob/main/SECURITY.md). Do not open a public issue for it.

## What a scan sends

The only network calls are existence checks of package names, and of npm scopes and Packagist vendors, against the public registries listed on [[Ecosystems]]. The request is the name, over HTTPS, TLS 1.2 or newer. Redirects from HTTPS to HTTP are refused. Redirects to loopback, link-local, private, or cloud-metadata addresses are refused. A name the registry would reject is not sent.

`--no-unclaimed`, or `--only` without `unclaimed`, makes no registry calls. Typosquat, malicious-package, shadow-registry, registry-config, and install-hook checks are offline. The popular-package corpus and the OpenSSF database are compiled into the binary. `make corpus` is a maintainer step. It is not part of a scan.

`HTTPS_PROXY` and `NO_PROXY` apply to those existence checks.

## What a scan never does

* It does not install a package.
* It does not execute a lifecycle script, `setup.py`, `.pth`, or `binding.gyp`.
* It does not download a tarball, a wheel, or an image.
* It does not copy a credential value into a finding. The message names the setting and the host. URLs are redacted. See [[Shadow registries]] and [[Registry configuration]].
* It does not quote an install script. The finding names the pattern (`shell_exec`, `decode_exec`, `credential_exfil`).

## Hostile trees

The walk skips dependency caches and VCS directories. See [[Scanning]]. Symlinked directories are not followed. A symlinked file is read only when its target stays inside the scan root. FIFOs and device files are rejected before they are opened. Each file is capped at 10 MiB.

Text output escapes values taken from scanned files, so a manifest cannot inject terminal control sequences into the log.

A credential in a file that a `.gitignore` in the tree excludes is not reported. The value is still not printed. A committed `.npmrc` token is reported as `plaintext_credential` without the token.

## Findings are not a clean bill of health

A `complete: true` scan means every file the tool tried to read was read, and every name it tried to look up answered. It does not mean the dependency is safe. The tool does not score CVEs, package age, maintainer changes, or signatures. Install-hook detection is a set of patterns. A payload written to avoid those patterns is not flagged. Lockfiles this tool does not parse do not contribute an exact version. See [[Roadmap]].

If a malicious version was installed, the remediation on the finding applies: remove the package, delete installed trees and caches, and rotate secrets the install could have read. The scanner will not do that for you.

## Release artifacts

Each release publishes `checksums.txt`, a keyless cosign bundle, a Syft SBOM per archive, and a GitHub build-provenance attestation. The commands are in [SECURITY.md](https://github.com/omni-line/omni-audit/blob/main/SECURITY.md#verifying-releases). The GitHub Action checks the archive against `checksums.txt` before it runs. See [[Installing]] and [[Continuous integration]].

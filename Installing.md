# Installing

Omni Audit is one static binary. It does not need Node, Python, PHP, or a package-manager runtime of its own. The module requires Go 1.20 or newer when you build from source.

## Prebuilt binaries

Download a release from [GitHub Releases](https://github.com/omni-line/omni-audit/releases).

Archives are named `omni-audit_<OS>_<arch>.tar.gz` (`.zip` on Windows):

| OS | Architectures |
| --- | --- |
| Linux | x86_64, arm64 |
| macOS | x86_64, arm64 |
| Windows | x86_64 only |

Each release publishes `checksums.txt`, a keyless cosign bundle on that file, a Syft SBOM per archive, and a GitHub build-provenance attestation. The commands are in [SECURITY.md](https://github.com/omni-line/omni-audit/blob/main/SECURITY.md#verifying-releases).

## From source

```bash
go install github.com/omni-line/omni-audit/cmd/omni-audit@v0.15.2
```

Or clone the repository and run `make build`. The binary is `bin/omni-audit`. `go install` records the module version. A local `make build` stamps the version from `git describe` via `-ldflags`.

A module-proxy install has no release checksum. Prefer a verified archive in CI. See [[Continuous integration]].

## Confirm it runs

```bash
omni-audit --version
omni-audit --help
```

`--version` prints the release version and exits 0.

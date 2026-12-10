# Roadmap

These are not implemented. A scan today does not do them, and a page elsewhere in this wiki that describes current behavior is the one to trust.

## Planned

* Scope-aware `.npmrc` policy: an internal `@scope` with no `@scope:registry` mapping.
* An optional Omni Line registry URL, to check that a private name exists on your registry and not only that it is missing from the public one.
* Poetry and `Pipfile` table-style dependency maps. Requirements files and PEP 621 `pyproject.toml` are already manifests. `Pipfile` is already read for [[Registry configuration]].
* Gradle manifests, `conanfile.py`, and container registries other than Docker Hub (GHCR, Quay, ECR).
* Malicious-package and lockfile checks for `Gemfile.lock`, `Cargo.lock`, and NuGet lockfiles. [mal-check](https://github.com/omni-line/mal-check) covers those lockfiles today.
* Auditing the package a registry tarball URL names, as well as the name and version the lockfile entry records ([#27](https://github.com/omni-line/omni-audit/issues/27)).

## Out of scope

* CVE and OSV scoring.
* SBOM generation.
* Sigstore or other provenance checks of the packages you depend on.
* Executing install scripts, including in a sandbox.
* Keyboard-adjacency typosquat models. Distance is byte-wise optimal string alignment. A non-ASCII lookalike often scores past `--distance`. See [[Typosquats]].
* `GOPRIVATE` and other environment-level Go privacy settings. Go has no config file for [[Registry configuration]].
* Yarn Berry lockfiles that contain no `resolved` lines. Those files yield no shadow-registry or exact-version malware rows.
* Python version drift under `--installed`. npm drift needs a `package-lock.json`, `npm-shrinkwrap.json`, classic `yarn.lock`, or `pnpm-lock.yaml`.
* Multi-registry OCI and image digests.

The embedded corpus and the malicious-package database update when a release rebuilds them. They are not fetched at scan time.

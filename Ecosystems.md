# Ecosystems

Nine ecosystems are built in. Adding one does not require a branch in the walker, the scanner, or the reporter. The registry client, the manifest parser, and the corpus snapshot are registered on their own.

`check --ecosystem` accepts the `id` column. Names are case-insensitive.

| `id` | Manifests | Public registry | Namespace severity |
| --- | --- | --- | --- |
| `npm` | `package.json` | registry.npmjs.org | `@scope` |
| `composer` | `composer.json` | Packagist | vendor (`acme/pkg`) |
| `pypi` | `pyproject.toml` (PEP 621 and PEP 735), `requirements*.txt`, any `requirements/*.txt` | pypi.org | no |
| `go` | `go.mod` `require` | proxy.golang.org | no |
| `cargo` | `Cargo.toml` dependency tables | crates.io | no |
| `rubygems` | `Gemfile`, `*.gemspec` | rubygems.org | no |
| `maven` | `pom.xml` `groupId:artifactId` | Maven Central | no |
| `conan` | `conanfile.txt` `[requires]` and `[tool_requires]` | ConanCenter | no |
| `docker` | `Dockerfile`, `Dockerfile.*`, `docker-compose.yml`, `docker-compose.yaml`, `compose.yml`, `compose.yaml` | Docker Hub | no |

## What each parser skips

* **npm.** Local and VCS specs. Aliases are checked as the target name. `@types` packages that encode a popular module are not typosquat findings. See [[Typosquats]].
* **Composer.** Platform packages (`php`, `ext-*`).
* **Cargo.** Path, git, and workspace dependencies.
* **Docker.** Only unqualified names and `docker.io` / Docker Hub refs. Official images are matched as `library/<name>` against the corpus. GHCR, Quay, and ECR are not queried.
* **PyPI.** A project registered on PyPI with no releases is not reported as unclaimed.

`Pipfile` and Poetry tables are not dependency manifests. PEP 621 and requirements files are. `Pipfile` is still read for [[Registry configuration]]. `conanfile.py`, Gradle, and `go.sum` are not manifests.

## Lockfiles

These are read for [[Shadow registries]] and for exact versions in [[Malicious packages]].

| File | Ecosystem |
| --- | --- |
| `package-lock.json`, `npm-shrinkwrap.json` | npm (lockfileVersion 1, 2, and 3) |
| `yarn.lock` | npm, classic Yarn. A Yarn Berry file with no `resolved` lines yields no entries |
| `pnpm-lock.yaml` | npm (lockfileVersion 5.x, 6.x, and 9.x) |
| `poetry.lock` | PyPI |
| `composer.lock` | Composer |

Not read: `bun.lock`, `Cargo.lock`, `Gemfile.lock`, `uv.lock`, `pdm.lock`, `go.sum`, NuGet lockfiles. Declared names in the manifest are still checked. A range cannot mark one locked version `critical` for malware. Use [mal-check](https://github.com/omni-line/mal-check) for those lockfiles today.

### pnpm

pnpm writes no URL for a package from the configured registry unless `lockfileIncludeTarballUrl` is set, so most `pnpm-lock.yaml` entries carry only an exact version. That version still decides [[Malicious packages]]: a `"chalk": "catalog:"` declaration is judged by the version pnpm installed. A `catalog:` or `catalog:<name>` declaration is also resolved from the nearest `pnpm-workspace.yaml` (since v0.14.1), so a clean pin in the catalog is not reported as unpinned. When the catalog has no entry for the name, the declaration has no version. [[Shadow registries]] sees the URLs pnpm does record: tarball and git dependencies, the downloads of a runtime (node, deno, bun), one entry per host, and, in lockfiles before 9.x, the `registry` field of a resolution, which pnpm 7 and earlier download from. Directory (`file:`) dependencies count as locked and are not checked as registry packages.

Each entry is read as pnpm reads it. The name and version come from the package key, and the resolution type alone picks what is fetched. A lockfile that cannot be read that way is a `lockfile` warning (exit 2 with `--strict`) instead of being read in part. That includes anchors, aliases, or tags, a URL on a line of its own or that pnpm could resolve to another host, a name or version field that contradicts the key, a name or version that would change the registry download URL, a resolution, name, or version in a snapshot, 9.x packages without snapshots, and a `lockfileVersion` that comes after the packages.

## Where the corpus comes from

Typosquat matching uses a snapshot embedded at build time. Refresh it with `make corpus` (network, maintainer-only). A scan never downloads the corpus.

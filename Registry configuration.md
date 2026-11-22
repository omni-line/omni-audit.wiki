# Registry configuration

`reason=registry_config`, rule **OA005**. Offline. Package-manager config is read for settings that let a public package replace an internal one, that store a registry credential in the repo, or that disable TLS. `kind` is the risk. The secret value is never copied into the finding. URLs are redacted (`https://deploy:xxxxx@…`).

`stats.config_files` counts the files audited.

## Risks

| `kind` | Severity | What is flagged |
| --- | --- | --- |
| `extra_index` | high | `--extra-index-url`, `extra-index-url`, `PIP_EXTRA_INDEX_URL` in `pip.conf` / `pip.ini`, requirements and constraints files, Dockerfiles, CI pipelines, Makefiles, and shell scripts. Also `install_search_all_sources = true` in a `Pipfile`. pip asks every index and installs the highest version, which is how a public `99.0` of an internal name wins |
| `unsafe_index_strategy` | high | uv `index-strategy = "unsafe-…"` in `pyproject.toml` or `uv.toml`, `--index-strategy unsafe-…`, and `UV_INDEX_STRATEGY=unsafe-…` |
| `non_canonical_repository` | high | `composer.json` repositories with `"canonical": false`, so Composer also looks at later repositories |
| `multiple_global_sources` | high | A `Gemfile` or `gems.rb` with more than one global `source`. A `source` block that wraps a group of gems is fine |
| `plaintext_credential` | high | Literal tokens and passwords in `.npmrc`, `.yarnrc.yml`, `.yarnrc`, Composer `auth.json`, `.cargo/config.toml`, `.cargo/credentials.toml`, Maven `settings.xml`, and `https://user:pass@…` registry URLs |
| `insecure_transport` | medium | Plain-HTTP registry URLs, except loopback. Also `strict-ssl=false`, `enableStrictSsl: false`, `unsafeHttpWhitelist`, `--trusted-host`, `verify_ssl = false`, and `"secure-http": false` |

`uv pip install --extra-index-url` is not an `extra_index` finding. uv's default `first-index` strategy does not merge indexes the way pip does. An explicit `unsafe-*` strategy is still flagged.

## Files

| Ecosystem | Files |
| --- | --- |
| npm | `.npmrc`, `.yarnrc.yml`, `.yarnrc.yaml`, `.yarnrc` |
| PyPI | `pip.conf`, `pip.ini`, requirements and constraints files, `pyproject.toml`, `uv.toml`, `Pipfile` |
| PyPI, also | Dockerfiles, `Dockerfile.*`, `Containerfile`, `.gitlab-ci.yml`, `bitbucket-pipelines.yml`, `azure-pipelines.yml`, `Jenkinsfile`, `Makefile`, `*.sh`, and `.yml` / `.yaml` under `.github/workflows` and `.circleci` |
| Composer | `composer.json` repositories, `auth.json` |
| RubyGems | `Gemfile`, `gems.rb` |
| Cargo | `.cargo/config`, `config.toml`, `credentials`, `credentials.toml` |
| Maven | `settings.xml` |

Go has no file-level equivalent. `GOPRIVATE` is an environment variable and is not read.

## What is not a finding

* `${VAR}` and other environment references, instead of a literal token.
* Maven passwords already wrapped as `{…}` encrypted values.
* A credential in a file that a `.gitignore` in the tree excludes. That is a local setting, not a committed leak. The value is still not printed.

`--no-registry-config` disables the check.

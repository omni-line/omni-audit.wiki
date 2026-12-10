# Shadow registries

`reason=shadow_registry`, rule **OA002**. Offline. Lockfile URLs are parsed and the host is compared with a policy. A resolution that hits the public internet, or any host you did not list, is a finding: the install bypasses the company proxy and its controls.

Supported lockfiles are on [[Ecosystems]].

## Without `--expected-host`

Only well-known public registry hosts are flagged:

`registry.npmjs.org`, `registry.npmjs.com`, `registry.yarnpkg.com`, `pypi.org`, `pypi.python.org`, `files.pythonhosted.org`, `repo.packagist.org`, `packagist.org`, `proxy.golang.org`, `sum.golang.org`, `index.crates.io`, `static.crates.io`, `repo1.maven.org`, `central.maven.org`, `repo.maven.apache.org`, `rubygems.org`, `index.rubygems.org`, `center.conan.io`, `docker.io`, `registry-1.docker.io`, `production.cloudflare.docker.com`

Any other host, including your internal proxy, is left alone. That is why a repo that has already been migrated to a proxy stays quiet until you opt into a stricter policy.

## With `--expected-host`

Pass a hostname or a URL, repeatable or comma-separated. Every resolution whose host is not in that set is a finding, public or not. Use this when the team is supposed to resolve through one proxy.

```bash
omni-audit --expected-host registry.example.com
```

Give an internationalized hostname in its `xn--` form, as lockfiles hold it. A host that is not plain ASCII is refused.

## How hosts are compared

Hosts are compared the way package managers read them. Only ASCII letters are lowercased. A host that is not plain ASCII is always a finding, with or without `--expected-host`: the client maps it to another host before it connects, and that host cannot be known offline. An `http` or `https` URL whose host cannot be parsed, such as one with a percent-escape or no `//`, is a finding too, since clients still download from it.

## URLs that are not registry installs

These schemes are ignored: `file:`, `link:`, `workspace:`, `portal:`, `git:`, `git+`, `github:`, `gitlab:`, `bitbucket:`, `gist:`, `ssh:`, `hg+`, `bzr+`, `svn+`.

## What is stored on the finding

`registry` is the host. `url` and `resolved_url` pass through the same redaction as every other URL the tool prints. A password in the URL becomes `xxxxx` and the username is kept. A username with no password, which is how some registries pass a token, becomes `xxxxx`. Query parameters named `token`, `access_token`, `auth`, `auth_token`, `api_key`, `apikey`, `key`, `password`, `secret`, or `client_secret` become `xxxxx`. In a URL that cannot be parsed, the whole query and anything up to an `@` become `xxxxx`. Text output also escapes the value the way it escapes every other field taken from a scanned file.

`severity` is `high`.

## Turning it off

`--no-sources` drops these findings. Lockfiles are still parsed for [[Malicious packages]]. `--ignore` and `--safe-namespace` skip matching package names before a URL is judged.

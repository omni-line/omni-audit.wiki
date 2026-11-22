# Unclaimed names

`reason=unclaimed`, rule **OA001**. This is the dependency-confusion check, and the only check that uses the network.

A declared name is sent to its public registry. A 404 is a finding: anyone can publish that name, and a build that resolves the public registry instead of your private source will install the publisher's code. A lookup that fails is a warning with `kind=registry`, never a clean result.

Each distinct name is checked once per ecosystem. npm and Composer also check whether the scope or vendor itself exists.

## Severity

| Situation | `severity` | `namespace_status` |
| --- | --- | --- |
| No namespace (PyPI, Go, Cargo, and the rest) | `high` | omitted |
| npm `@scope` or Packagist vendor is unclaimed | `critical` | `unclaimed` |
| The namespace exists on the public registry | `low` | `claimed` |
| The namespace lookup failed | `high` | `unknown` |

`low` means the org already owns the scope or vendor, so a new package under it is less exposed than an unclaimed vendor. Gate CI with `--min-severity high` when those low findings are noise. Do not silence an `unclaimed` namespace: that is the name an attacker registers.

## What is sent

Only the package name, over HTTPS, TLS 1.2 or newer. Redirects from HTTPS to HTTP are refused, and redirects to loopback, link-local, private, or cloud-metadata addresses are refused. A name the registry would reject is not sent. `HTTPS_PROXY` and `NO_PROXY` are honored.

`--timeout` is per request (default 10s). `--retries` retries 429, 5xx, and network errors (default 2, maximum 10) with jittered backoff. `--concurrency` is the worker pool (default 16, maximum 256).

## Turning it off

`--no-unclaimed` skips every registry call. The other checks still run. `--only` without `unclaimed` does the same.

`--safe-namespace` and `--ignore` skip matching names before any request. See [[Baselines]]. A safe namespace hides the finding entirely, including a scope that is still unclaimed. Confirm `namespace_status` is `claimed` before you add that flag.

## Fix

The finding's `remediation` is specific to the ecosystem. In general: claim the name, or the scope or vendor, on the public registry, and point the package manager at one internal URL that serves both internal and public packages.

# Install hooks

`reason=install_hook`, rule **OA006**. Offline. Nothing is executed and nothing is downloaded. The scanner reads files that package managers run at install time and looks for payload patterns. A lifecycle script by itself is not a finding. `node-gyp rebuild` and `husky` stay quiet.

`severity` is `high` for every kind. The message names the pattern. It does not quote the script, so a finding cannot echo a stolen token into the log.

## Project tree, always on

| File | What is read |
| --- | --- |
| `package.json` | `preinstall`, `install`, `postinstall`, `prepare`, `prepublish`. `prepublishOnly` is not an install hook. `test`, `build`, and `start` are not read |
| The one local program a lifecycle script launches | `node`, `python`, `bash`, `sh`, `pwsh`, or `powershell` plus a relative path. `node -e` and `python -c` stay inline. `..`, absolute paths, globs, and URLs are not opened |
| `setup.py` | The whole file |
| `*.pth` | The whole file. A `.pth` line that starts with `import` runs at interpreter startup |
| `binding.gyp` | The whole file. node-gyp runs its actions at install |

Files under the skipped directories on [[Scanning]] are not part of this pass. That includes `node_modules` and virtualenvs, unless you opt in.

## `--installed`

```bash
omni-audit --installed
```

A second walk enters `node_modules`, `.venv`, `venv`, and `site-packages`. For each installed npm package it reads `package.json` lifecycle scripts, the one local file they launch, and a sibling `binding.gyp` or `setup.py`. Under a virtualenv or `site-packages` it reads `setup.py` and `*.pth`.

Workspace links are skipped when the symlink points outside that `node_modules` tree, because those are the project's own packages and the first pass already read them. A symlink that leaves the scan root is not followed. pnpm's real packages under `node_modules/.pnpm/.../node_modules/<name>` are read once. The top-level symlink to the same directory is not reported twice.

The walk stops if it exceeds its caps (directory depth, 20,000 npm packages, or 5,000 Python files). That is a warning with `kind=installed`, and `--strict` then exits 2.

### Lockfile drift

With `--installed`, each installed npm package is compared with the nearest `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, or `pnpm-lock.yaml`, walking up from the project that owns that `node_modules`. pnpm packages are read from `node_modules/.pnpm/<id>/node_modules/<name>`. A nested app uses its own lockfile when it has one.

| `kind` | Meaning |
| --- | --- |
| `version_mismatch` | The name is locked, at a different version. The message lists up to three locked versions |
| `not_in_lockfile` | The nearest lockfile does not name this package |

Drift is skipped when that project has no supported npm lockfile. There is no Python version-drift check.

`--safe-namespace` does not suppress this check. A namespace you own can still ship a malicious install script. `--ignore` does skip the package name, for payloads and for drift.

## Patterns

A short file (40 lines or fewer), a `.pth`, a `binding.gyp`, a shell script, and a lifecycle-script string are judged as a whole. A longer source file uses a 12-line window, so a comment and an unrelated call do not combine.

| `kind` | Pattern |
| --- | --- |
| `shell_exec` | `curl`, `wget`, `certutil` (optional `.exe`), `bash -c` / `sh -c` / `dash -c` / `zsh -c`, a pipe into a shell, `base64 -d` / `base64 --decode`, PowerShell, `pwsh`, or `cmd /c`. In a source file this must sit next to an exec API (`execSync`, `spawn`, `child_process`, `os.system`, `subprocess`). In a script that the package manager runs, the shell token is enough |
| `decode_exec` | `eval`, Python `exec`, or `Function(` next to `base64`, `atob(`, `b64decode`, `fromCharCode(`, or `Buffer.from(` |
| `credential_exfil` | `.npmrc`, `.git-credentials`, `id_rsa`, a path under `.ssh`, `.aws`, or `.kube`, a quoted `.env`, or the tokens `NPM_TOKEN`, `NODE_AUTH_TOKEN`, `AWS_SECRET_ACCESS_KEY`, `AWS_ACCESS_KEY_ID`, `GITHUB_TOKEN`, `GH_TOKEN`, next to a network call (`http://`, `https://`, `fetch(`, `http.get`, `requests.get`, `urlopen`, `urllib`, `XMLHttpRequest`, `axios`). `process.env` alone is not a credential |

`https://curl.se` does not match `curl`, because the next character is a dot.

## Remediation

For a payload kind: treat the machine as compromised, remove the package, delete the installed tree, and reinstall from a trusted lockfile.

For drift: reinstall from the lockfile (`npm ci`, `yarn install --frozen-lockfile`, or `pnpm install --frozen-lockfile`). A package or version that exists only on disk was not part of the review.

`--no-install-hook` disables the check, including `--installed`.

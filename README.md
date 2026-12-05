# ci-templates

Shared CI scripts and templates for all wadeck-app repos. Copy or reference these files; do not edit per-repo copies — update here and propagate.

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/compute-version.sh` | Canonical version string computation. Outputs `version`, `dist_tag`, `is_prerelease`, `tag` to `$GITHUB_OUTPUT`. |
| `scripts/generate-dist-package.sh` | **Launcher-less (no Go).** Generates the ONE package `packages/<cli>-cli-dist` (JS shim + `package.json`, no `optionalDependencies`). `PLATFORMS` is required. |
| `scripts/verify-dist-package.sh` | **Launcher-less.** Pre-publish gate, any runner, no install: native file (name and magic bytes), version stamped (not `0.0.0*`, equal to the expected one), no `optionalDependencies` (nor `dependencies` unless `ALLOW_DEPENDENCIES=1`), `bin/<cli>.js --version` prints the expected version. Usage: `bash verify-dist-package.sh <package dir> <cli> <expected version>`. |
| `scripts/smoke-packed-dist.sh` | **Launcher-less.** Packs and installs the CLI into a throwaway prefix on a macOS or Linux runner; fails on any native file in the tarball (name or magic bytes), on declared dependencies, or when `--version` / `--help` fail. |
| `scripts/generate-platform-packages.sh` | Legacy (Go launcher). Generates one npm package directory per platform in `PLATFORMS` (`<cli>-cli-<platform>`) and a dist package with the JS shim. Run in CI before copying binaries. |
| `scripts/restore-exec-bits.sh` | Legacy (Go launcher). Restores the exec bit that `download-artifact` drops. Run before `npm pack` / `npm publish`. |
| `scripts/smoke-packed.sh` | Legacy (Go launcher). Packs and installs the CLI plus its platform package; fails if a tarball entry lacks the exec bit or `--version` / `--help` fail. |

## Templates

| File | Purpose |
|------|---------|
| `templates/bin-shim.js.tmpl` | **Launcher-less** JS shim. Placeholders: `{{CLI_NAME}}`, `{{PKG_NAME}}` (full scoped package name), `{{PLATFORMS}}`, `{{INJECT_BUNDLE_OVERRIDE}}` (generator env `INJECT_BUNDLE_OVERRIDE=1`, default off: the shim sets `LAUNCHER_BUNDLE_OVERRIDE=<own bundle>` in the child environment, see "LAUNCHER_BUNDLE_OVERRIDE" below; an unrendered placeholder means off). Refuses any host outside `PLATFORMS`; runs `node <bundle> <args>` for EVERY command (args as an array, no shell); installs nothing at run time. Logic is `run(deps)` (injectable side effects): consumers unit-test it. |
| `templates/bin-launcher.js.tmpl` | Legacy shim (Go launcher). JS shim of published CLI packages. Placeholders: `{{CLI_NAME}}`, `{{PKG_PREFIX}}`, `{{PLATFORMS}}`. Refuses any host outside `PLATFORMS`; runs `node <bundle>` directly for every command except `start`; only `start` uses the Go launcher (auto-installed, exec bit restored if missing). Every exec failure is printed with its code, path and fix. Logic is `run(deps)` (injectable side effects): consumers unit-test it, see `task/packages/task-cli/src/binShim.unit.test.ts`. |

## Which template set

| Set | Files | Use when |
|-----|-------|----------|
| Launcher-less | `bin-shim.js.tmpl`, `generate-dist-package.sh`, `smoke-packed-dist.sh` | The CLI has no daemon to supervise. One package, no platform package, no native file (the company MDM flags unsigned executables). |
| Legacy Go launcher | `bin-launcher.js.tmpl`, `generate-platform-packages.sh`, `restore-exec-bits.sh`, `smoke-packed.sh` | The CLI still ships the Go launcher. Only `agent-fleet-sbx` is left (checked 2026-12-05); remove the set once it migrates. |

Who uses what (checked 2026-12-05, local clones of every repo of the org that has a workflow):

| Repo | State |
|------|-------|
| task | launcher-less set, byte-identical copies |
| agent-fleet (flow) | launcher-less; shim identical except one header line; own `copy-bundles.sh` |
| project | `generate-dist-package.sh` identical; shim = template + the 4 `LAUNCHER_BUNDLE_OVERRIDE` lines (the option below) |
| queue, agent-manager | hand-adapted copies of the shim (queue: non-TTY stdio, in-process `wait`; agent-manager: header, `PLATFORMS` hard-coded, override) and of the generator |
| machine | own pipeline (`generate-dist-package.mjs`, own `smoke-packed.sh`) |
| orchestrator, app-core | own scripts; platform packages stay for the tray and supervisor binaries |
| agent-fleet-sbx | legacy Go set (copies under its `ci/`) |
| wdrive | own forked copies, out of scope |

Every consumer uses only `.github/actions/compute-version@main` from this repo. A CLI with a real daemon needs its own supervisor (orchestrator: Node watchdog started from its bundle), not a template.

### Unused files (candidates for removal)

`.github/workflows/{build-go-launcher,publish-npm,self-check-gate}.yml` and `.github/actions/publish-platform-packages`: no `uses:` of them in any local clone. GitHub-side: code search is unusable here (it returns nothing even for the known `compute-version` callers), so the workflows of the org repos without a local clone were read by hand: `todo` (plain CI), `wapp` and `herdr-custom-mods` (no workflow folder); `assistant.wadeck.ch-on-infomaniak` (deploy workflows) was not read. Remove them after that last check.

### LAUNCHER_BUNDLE_OVERRIDE

Set by the shims of queue, project, agent-manager (their own bundle path); not set by task and flow. Read by `shared-cli` `resolveOwnBundlePath`: honoured only when its basename is this CLI's bundle, otherwise ignored with a `[warn]` on every command. So a CLI started under a queue/project shim that does not set its own value prints that warning. Recommendation: every CLI whose bundle uses `resolveOwnBundlePath` generates its shim with `INJECT_BUNDLE_OVERRIDE=1` (the child then always carries its own path); the guard in the bundle stays (task: `TaskBundleName.ts`) for launchers that still leak a foreign value.

### Publish guards

One gate for every repo: call `verify-dist-package.sh` in the build job after the version is stamped, then `smoke-packed-dist.sh` in the smoke job. Today the same checks are inlined per repo, in different shapes (grep counts, 2026-12-05):

| Repo | Native file (name + magic) | Stamped version | `bin/<cli>.js --version` before publish | Packed install smoke |
|------|---|---|---|---|
| project | inline step | inline | yes | no |
| queue | inline step | inline (`0.0.0*` refused) | yes | no |
| agent-fleet (flow) | inline step | inline (`0.0.0*` refused) | yes | no |
| agent-manager | inline step | compared with the expected version | yes | own `verify-install.sh` / `verify-update.sh` |
| task | in `smoke-packed-dist.sh` (post-install) | the smoke needs the expected version printed | in the smoke | yes (`smoke-packed-dist.sh`) |
| machine | named in the workflow, own `verify-package.mjs` | yes | `machine.cjs --version` | own `smoke-packed.sh` |

Migration of a repo = replace its inline step with `verify-dist-package.sh`; nothing is changed in other repos from here.

### Migrating a CLI to the launcher-less set

1. Copy `bin-shim.js.tmpl`, `generate-dist-package.sh`, `smoke-packed-dist.sh` under `ci/`; delete the legacy copies and the launcher build (script, config, workflow step, `singleton-daemon-kit` dependency).
2. Workflow: `PLATFORMS=<list> bash ci/scripts/generate-dist-package.sh <cli>[:extra]`, copy the bundles into `packages/<cli>-cli-dist/`, `npm pkg set version=...` on that one directory, run `verify-dist-package.sh packages/<cli>-cli-dist <cli> "$VERSION"`, upload it; smoke job `bash ci/scripts/smoke-packed-dist.sh packages <cli> "$VERSION" <platforms>`; publish that one package only. No exec-bit restore step: `npm install` makes `bin` entries executable and the smoke runs the installed command.
3. Extra smoke commands: `SMOKE_VERSION_COMMANDS="--version;cli version"`.
4. Shim tests: render the template with `sed` (delimiter `|`, the package name holds a `/`) and inject `run(deps)`, as `task/packages/task-cli/src/binShim.unit.test.ts` does.
5. Old installs keep the stale `<cli>-cli-<platform>` packages (and the unsigned exe) until `npm uninstall -g @wadeck-app/<cli>-cli-<platform>`; `npm deprecate` is a manual publish-side step.

## Usage

### compute-version.sh

```bash
# In a GitHub Actions workflow step:
bash ci/scripts/compute-version.sh
# Reads: GITHUB_EVENT_NAME, VERSION_INPUT, BREAKING_INPUT, GITHUB_SHA
# Writes to $GITHUB_OUTPUT: version, dist_tag, is_prerelease, tag
```

Version format: `YYYY.MM.DD-NNN-<sha8>` (edge) or `<semver>` (stable, via `workflow_dispatch`).

### generate-platform-packages.sh

```bash
# Single CLI:
bash ci/scripts/generate-platform-packages.sh flow

# CLI with extra bundled files:
bash ci/scripts/generate-platform-packages.sh flow:worker.cjs task

# Environment overrides:
TEMPLATES_DIR=path/to/templates REGISTRY=https://npm.pkg.github.com/ PKG_SCOPE=wadeck-app \
PLATFORMS=win32-x64,darwin-arm64 PKG_VERSION="$VERSION" \
  bash ci/scripts/generate-platform-packages.sh flow
```

Generates under `packages/`: `<cli>-cli-<platform>/` for each platform in `PLATFORMS`, and `<cli>-cli-dist/`. An unknown platform key fails the script.

`PLATFORMS` defaults to `win32-x64,darwin-arm64,darwin-x64` (not `linux-x64`) so existing consumers keep building; set it explicitly in every consumer (the same list for `restore-exec-bits.sh` and `smoke-packed.sh`).

`PKG_VERSION` (the version of the build) pins each platform package in the dist `optionalDependencies`. Without it the range is `latest` (the rule for every internal `@wadeck-app` lib), which resolves the dist-tag and may differ from the build; the script warns. Never use `>=0.0.0-0`: it does not match a prerelease version (every edge build `YYYY.MM.DD-NNN-sha8`), so npm drops the package (no platform package installed, `npm ci` "Missing ... from lock file").

### restore-exec-bits.sh and smoke-packed.sh

```yaml
- uses: actions/download-artifact@v4
  with: { name: <cli>-cli-packages, path: packages }
- run: bash ci/scripts/restore-exec-bits.sh packages <cli> win32-x64,darwin-arm64
- run: bash ci/scripts/smoke-packed.sh packages <cli> "$VERSION" win32-x64,darwin-arm64   # macOS or Linux runner only
```

`macos-14` (Apple silicon) runs the smoke job. Make it `continue-on-error` until the runner is proven reliable.

## Supported platforms

`PLATFORMS` selects among:

| Key | OS | Arch |
|-----|----|------|
| `win32-x64` | Windows | x64 |
| `darwin-arm64` | macOS | arm64 |
| `darwin-x64` | macOS | x64 |
| `linux-x64` | Linux | x64 |

# ci-templates

Shared CI scripts and templates for all wadeck-app repos. Copy or reference these files; do not edit per-repo copies — update here and propagate.

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/compute-version.sh` | Canonical version string computation. Outputs `version`, `dist_tag`, `is_prerelease`, `tag` to `$GITHUB_OUTPUT`. |
| `scripts/generate-dist-package.sh` | **Launcher-less (no Go).** Generates the ONE package `packages/<cli>-cli-dist` (JS shim + `package.json`, no `optionalDependencies`). `PLATFORMS` is required; `NODE_ENGINE` (default `>=24`) is written as `engines.node`; `INJECT_BUNDLE_OVERRIDE=1` see below. |
| `scripts/verify-dist-package.sh` | **Launcher-less.** Pre-publish gate, any runner, no install: native file (name and magic bytes), version stamped (not `0.0.0*`, equal to the expected one), no `optionalDependencies` (nor `dependencies` unless `ALLOW_DEPENDENCIES=1`), `bin/<cli>.js --version` prints the expected version. Usage: `bash verify-dist-package.sh <package dir> <cli> <expected version>`. |
| `scripts/verify-install.sh` | **Post-publish.** Installs `@<scope>/<cli>-cli@<version>` globally in a temp environment (prefix, config, home redirected), checks no platform package or native file, `--version`, `cli self-check`; optional CLI-specific steps (`FUNCTIONAL_STEPS_FILE`) and app-module register/unregister (`APP_MODULE=1`). `CLI_NAME` required, other parameters in the script header. |
| `scripts/verify-update.sh` | **Post-publish.** Installs the previous published version, `cli update` to `<version>`, `cli rollback`, update again; `APP_MODULE=1` adds the app-module registration checks, `CHECK_ROLLBACK_STATE=1` the update record and blocked-versions checks (needs shared-cli >= 2026.12.6-054 in the CLI). Skips loudly when there is no previous version. |
| `scripts/verify-lib.sh` | Helpers sourced by the two scripts above (isolation, `run_cli`, retries against a registry that has not indexed yet, annotated failures). Keep it next to them, with `free-port.mjs` and `previous-version.mjs`. |
| `scripts/previous-version.mjs` | The CalVer version published just before a given one (`npm view <pkg> versions --json` on stdin); prints nothing when there is none. |
| `scripts/free-port.mjs` | Prints a TCP port nothing listens on (makes "app-core is not running" certain). |
| `scripts/annotate-failure.mjs` | `<title> <log file>`: prints a GitHub `::error` annotation with the end of the log (the job logs need admin rights); always exits 0 in an `if: failure()` step. |
| `scripts/smoke-packed-dist.sh` | **Launcher-less.** Packs and installs the CLI into a throwaway prefix on a macOS or Linux runner; fails on any native file in the tarball (name or magic bytes), on declared dependencies, or when `--version` / `--help` fail. |

## Templates

| File | Purpose |
|------|---------|
| `templates/bin-shim.js.tmpl` | **Launcher-less** JS shim. Placeholders: `{{CLI_NAME}}`, `{{PKG_NAME}}` (full scoped package name), `{{PLATFORMS}}`, `{{INJECT_BUNDLE_OVERRIDE}}` (generator env `INJECT_BUNDLE_OVERRIDE=1`, default off: the shim sets `LAUNCHER_BUNDLE_OVERRIDE=<own bundle>` in the child environment, see "LAUNCHER_BUNDLE_OVERRIDE" below; an unrendered placeholder means off). Refuses any host outside `PLATFORMS`; runs `node <bundle> <args>` for EVERY command (args as an array, no shell); installs nothing at run time. Logic is `run(deps)` (injectable side effects): consumers unit-test it. |

## Which template set

| Set | Files | Use when |
|-----|-------|----------|
| Launcher-less | `bin-shim.js.tmpl`, `generate-dist-package.sh`, `smoke-packed-dist.sh` | The CLI has no daemon to supervise. One package, no platform package, no native file (the company MDM flags unsigned executables). |
| (removed 2026-12-05) | `bin-launcher.js.tmpl`, `generate-platform-packages.sh`, `restore-exec-bits.sh`, `smoke-packed.sh` | The Go-launcher set is gone from this repo. `agent-fleet-sbx` (a stale working copy on branch `sbx/requirements`, which publishes only from `main`/`integration`) keeps its own copies under `ci/`; migrate it with the steps below, or recover the files from the git history of this repo. |

Who uses what (checked 2026-12-05, local clones of every repo of the org that has a workflow):

| Repo | State |
|------|-------|
| task | launcher-less set, byte-identical copies |
| agent-fleet (flow) | launcher-less; shim identical except one header line; own `copy-bundles.sh` |
| project | `generate-dist-package.sh` identical; shim = template + the 4 `LAUNCHER_BUNDLE_OVERRIDE` lines (the option below) |
| queue, agent-manager | hand-adapted copies of the shim (queue: non-TTY stdio, in-process `wait`; agent-manager: header, `PLATFORMS` hard-coded, override) and of the generator |
| machine | own pipeline (`generate-dist-package.mjs`, own `smoke-packed.sh`) |
| orchestrator, app-core | own scripts; platform packages stay for the tray and supervisor binaries |
| agent-fleet-sbx | stale working copy with the legacy Go set (own copies under its `ci/`; the files were removed from this repo) |
| wdrive | own forked copies, out of scope |

Every consumer uses only `.github/actions/compute-version@main` from this repo. A CLI with a real daemon needs its own supervisor (orchestrator: Node watchdog started from its bundle), not a template.

### Removed files (2026-12-05)

`.github/workflows/{build-go-launcher,publish-npm,self-check-gate}.yml` and `.github/actions/publish-platform-packages` were removed: no `uses:` of them in any local clone, and the org repos without a local clone were read by hand on GitHub (code search returns nothing here, even for the known `compute-version` callers): `todo`, `wapp`, `herdr-custom-mods` and `assistant.wadeck.ch-on-infomaniak`. The only reference found anywhere is `compute-version`, pinned by commit in `assistant.wadeck.ch-on-infomaniak` (its history must stay intact). Recover the removed files from git history if a caller turns up.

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

Post-publish gates (`verify-install.sh`, `verify-update.sh`) replace the near-copies of project and agent-manager (`ci/scripts/verify-*.sh`, `annotate-failure.mjs`, `free-port.mjs`, `previous-version.mjs`). Differences the shared version absorbs by parameter: CLI and package name, config folder (`CONFIG_DIR_NAME`, `CONFIG_DIR_ENV`), the CLI's own smoke steps (project: add/list/resolve; agent-manager: status/stop with no daemon, passed as `FUNCTIONAL_STEPS_FILE`), app-module checks, the updater log text. The shared version also keeps agent-manager's stricter native-file check and rollback diagnosis. The flow `smoke-update-rollback.sh` is folded into `verify-update.sh` (`CHECK_ROLLBACK_STATE=1`): same assertions, but in an isolated environment instead of the runner's global install.

Example (project): `CLI_NAME=project APP_MODULE=1 UPDATER_LOG_TEXT="re-registering the project pages" FUNCTIONAL_STEPS_FILE=ci/scripts/project-steps.sh bash ci/scripts/verify-install.sh "$VERSION"`.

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

## Supported platforms

`PLATFORMS` selects among:

| Key | OS | Arch |
|-----|----|------|
| `win32-x64` | Windows | x64 |
| `darwin-arm64` | macOS | arm64 |
| `darwin-x64` | macOS | x64 |
| `linux-x64` | Linux | x64 |

# Guiding Principles — ci-templates

## Single source of truth
- This repo is the canonical location for all shared CI scripts and templates.
- Never edit copies in individual repos — update here and propagate manually.
- Individual repos hold files under `ci/`; those are copies, not sources.
- `verify-install.sh` / `verify-update.sh` (+ `verify-lib.sh`, `previous-version.mjs`, `free-port.mjs`) are post-publish gates: CI-only, they install from the registry in a temp environment; the CLI name is a parameter (`CLI_NAME`), never hard-coded, and a CLI's own smoke steps come in through `FUNCTIONAL_STEPS_FILE`.

## Execution context
- Scripts target GitHub Actions exclusively; they depend on `$GITHUB_OUTPUT`, `$GITHUB_EVENT_NAME`, `$GITHUB_SHA`, and related env vars.
- `generate-dist-package.sh` and `verify-dist-package.sh` also run locally (Git Bash, no network): consumers test them on a scratch directory; `smoke-packed-dist.sh` is CI-only (macOS or Linux runner).

## Platform support
- Selectable among `win32-x64`, `darwin-arm64`, `darwin-x64`, `linux-x64` via `PLATFORMS`. Linux is x64 only (no `linux-arm64` yet).
- Consumers set `PLATFORMS` explicitly; the shim refuses every host outside the list. The owner runs Apple silicon only: new CLIs list `win32-x64,darwin-arm64,linux-x64` (Linux for the Linux machine).

## Versioning
- Edge builds (push): `YYYY.MM.DD-NNN-<sha8>` format.
- Stable builds (workflow_dispatch): semver.
- BUILD number zero-padded to 3 digits (`001` not `1`) — required for lexicographic sort correctness.

## Configuration
- npm scope defaults to `wadeck-app`, overridable via `PKG_SCOPE` env var.
- Registry defaults to `https://npm.pkg.github.com/`, overridable via `REGISTRY` env var.
- Template variables in `bin-launcher.js.tmpl` use `{{CLI_NAME}}`, `{{PKG_PREFIX}}` and `{{PLATFORMS}}` (comma list) substituted by `sed` at generation time.
- A shim failure is never silent: every error prints what failed, the path and the fix.
- Artifact transfers drop file modes: run `restore-exec-bits.sh` after `download-artifact`, and `smoke-packed.sh` on macOS before publishing.

## Launcher-less model (preferred)
- One package `@<scope>/<cli>-cli`: JS shim + bundles, no platform package, no native file, no `optionalDependencies`.
- The shim forwards EVERY command to `node <bundle>` with the args as an array (no shell, no command-string rebuilding); it never installs anything at run time and special-cases no command.
- `{{PKG_NAME}}` is the full scoped name: the scope is never hardcoded in the template.
- No exec-bit restore step: `npm install` chmods `bin`; `smoke-packed-dist.sh` runs the installed command and fails on any native file in the tarball.
- A CLI with a daemon supervises it from its own bundle (orchestrator: Node watchdog), never from the shim.

## Distribution model (legacy, Go launcher)
- Three-layer structure: platform packages (binary, OS+CPU restricted) → dist package (JS launcher + `optionalDependencies`) → extra bundled CJS files.
- `generate_dist` inlines extra file names into `files[]` in the dist `package.json`.
- On every platform, commands run `node <bundle>` directly except `start`, which requires the Go launcher to daemonize (Windows launcher is a SUBSYSTEM:WINDOWS GUI binary that swallows stdio).

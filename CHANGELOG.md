# Change Log

## 0.6.1

### Changed
- Raised the minimum supported VS Code version from 1.137 to 1.146, and updated `@types/vscode` to match. Users on VS Code older than 1.146 will stay on the previously published version of the extension.
- Bumped the bundled Okteto CLI from 3.23.1 to 3.25.0. New installs and upgrades driven by the extension now pull the current stable CLI.
- Updated dependencies to their latest compatible versions. Runtime: `execa` 10.2.1, `got` 16.2.0, `semver` 7.8.6. Tooling: `eslint` 10.15.0, `typescript-eslint` 8.73.0, `mocha` 12.0.3, `chai` 6.3.0, `@vscode/vsce` 4.1.1, `glob` 13 to 14, `markdown-it` 14 to 15, plus `@types/node` and `@types/sinon` patches. TypeScript stays on 6.x and `@types/node` on 22.x.

### Internal
- The Marketplace publish workflow now authenticates with OpenID Connect trusted publishing (`vsce publish --oidc`) instead of the long-lived `VSCE_TOKEN` personal access token.
- The packaged extension now contains only the bundled `dist/extension.js`, `package.json`, the icon, `README.md`, `CHANGELOG.md` and `LICENSE`. `.vscodeignore` is now an allowlist, so repo docs, lockfiles, configs, scripts and the source map are no longer shipped.

## 0.6.0

### Fixed
- Fixed every `Okteto:` command failing on PowerShell with `Unexpected token '<subcommand>' in expression or statement`. Shell-aware quoting wrapped the binary path in single quotes, and PowerShell parses a leading quoted string as a string expression rather than a command. The binary is now invoked through the call operator (`&`) on PowerShell, which keeps stdout and stderr attached to the integrated terminal. POSIX shells and `cmd.exe` are unchanged. Thanks to @Zionett.
- Errors rethrown from a `catch` block now carry the original error as `cause`, so the underlying failure is no longer lost when an install, download, rename, chmod, or SSH readiness check fails.

### Changed
- Raised the minimum supported VS Code version from 1.109 to 1.137, and updated `@types/vscode` to match. Users on VS Code older than 1.137 will stay on the previously published version of the extension.
- Removed Sentry from the extension. The extension no longer initializes an error tracking client, and no longer sends exceptions, user ids, machine ids, session ids, or OS and version tags to sentry.io. `Reporter.captureError` now only writes to the extension's output channel, so errors stay on the user's machine. The `@sentry/node` and `@sentry/cli` dependencies, the `publish-sentry` release step, and the Sentry source map upload were all dropped. Mixpanel usage analytics are unchanged and still respect `okteto.telemetry` and VS Code's global telemetry setting.
- Bumped the bundled Okteto CLI from 3.19.0 to 3.23.1. New installs and upgrades driven by the extension now pull the current stable CLI.
- Dropped the deprecated `okteto-pipeline.yml` / `okteto-pipeline.yaml` names from the built-in supported manifest list and removed references to the deprecated `okteto-pipeline.*` and `okteto-stack.*` manifests from the docs and examples. The generic `okteto-*` / `okteto.*` filename patterns still match custom manifest names.
- Updated dependencies to their latest stable versions. Runtime: `execa` 9 to 10, `got` 15 to 16, `mixpanel` 0.22 to 0.24, plus `semver` and `yaml` patches. Tooling: ESLint 9 to 10, `mocha` 11 to 12, `@vscode/vsce` 3 to 4, `@vscode/test-electron` 2 to 3, `typescript-eslint` 8.70.0, and matching type packages. Removed the deprecated `@types/glob`, since `glob` v13 ships its own types.
- `tsconfig.json` now targets ES2022 instead of ES6, matching the Node 22 runtime the bundle is already built for.
- Updated the project's own `okteto.yml` to the current Okteto Manifest (v2) `dev:` format.

### Internal
- Fixed the end-to-end test suite, which could not launch VS Code. `@vscode/test-electron` 2.5.2 looked for an `Electron` binary, but current VS Code builds ship it as `Code`, so every run failed with `spawn ... /Contents/MacOS/Electron ENOENT`. Upgrading to `@vscode/test-electron` 3.1.0 resolves the binary correctly.
- CI now runs on pull requests, not just pushes. The required `build` check could never be produced for a pull request from a fork, which made every external contribution unmergeable without an admin bypass.
- Added a regression guard for the manifest discovery glob, asserting it stays a superset of `isManifestSupported` so the picker cannot silently hide a supported manifest.
- Bumped `actions/checkout` and `actions/setup-node` to v7.

## 0.5.4

### Features
- Added an `All services` option to `Okteto: Down` that matches `okteto down --all`.
- Added progress and completion notifications for `Okteto: Down`.
- Expanded manifest file pattern support for all commands
  - Now supports `okteto-*.yml`, `okteto-*.yaml` (e.g., `okteto-stack.yml`, `okteto-compose.yml`)
  - Now supports `okteto.*.yml`, `okteto.*.yaml` (e.g., `okteto.dev.yml`, `okteto.prod.yaml`)
  - All commands (Up, Deploy, Destroy, Test) support the same manifest patterns
  - Enables environment-specific, feature-based, and component-based manifest organization

### Internal Improvements
- Migrated from webpack to esbuild for faster builds and smaller bundle size (64% reduction: 4.43 MB → 1.59 MB)
- Replaced console.log/error with VS Code's LogOutputChannel API for better debugging
  - Users can now access logs via Output panel > "Okteto"
  - Structured logging with severity levels (info, debug, error)
- Added ESLint v9 with typescript-eslint flat config for better code quality
- Improved type safety by replacing `any` with `unknown` in catch blocks
- Added VS Code telemetry compliance (`isTelemetryEnabled`, `onDidChangeTelemetryEnabled`)
- Modernized async patterns using stream/promises

### Bug Fixes
- Fixed `sleep()` function ignoring the `ms` parameter
- Fixed file watcher memory leaks in context/namespace switching
- Fixed infinite recursion bug in error message handling
- Fixed `splitStateError` join bug

### Testing
- Increased test coverage from 12 to 66 tests (+450%)
  - Added 40 unit tests covering core modules
  - Added 10 E2E tests for extension integration
  - Added 14 manifest pattern matching tests
  - Added edge case tests for path handling and error parsing
  - Added manifest validation tests
  - Added automated smoke test suite for end-to-end validation

### Development
- Added a default `Run Extension` VS Code debug configuration.
- Fixed the Mocha debug configuration to load the VS Code test mock.
- Removed legacy files (tslint.json, .snyk, unused dependencies)
- Improved build performance with esbuild
- Added comprehensive developer documentation (AGENT.md, CLAUDE.md)

### Dependencies
- Updated all dependencies to latest versions
- Fixed security vulnerabilities
- Updated minimum required Okteto CLI version to 3.19.0
- Refreshed documentation references for minimum supported CLI version

## 0.5.3
- Updated minimum required Okteto CLI version to 3.11.0
- Updated dependencies

## 0.5.2
- Updated minimum required Okteto CLI version to 3.6.0
- Updated dependencies

## 0.5.1
- Updated minimum required Okteto CLI version to 3.1.0
- Updated dependencies

## 0.5.0
- Updated minimum required Okteto CLI version to 3.0.0
- Added a command to run tests using "Okteto Test"
- Removed "okteto create" command since the CLI doesn't support it anymore
- Removed support for Okteto Stacks or Okteto Manifest 1.0 since they have been fully deprecated
- Namespace is no longer read from the manifest; instead, you need to set it via the `context` command
- Updated dependencies

## 0.4.15
- Updated minimum required Okteto CLI version to 2.29.3
- Updated dependencies  

## 0.4.14
- Updated minimum required Okteto CLI version to 2.28.0
- Updated dependencies

## 0.4.13
- Update minimum required Okteto CLI version to 2.25.4

## 0.4.12
- Update minimum required Okteto CLI version to 2.23.1

## 0.4.11
- Update to Okteto CLI 2.21.0
- Fix issue when doing a clean installation of the okteto cli
- Improved error messages
- Updated dependencies
- Removed TSLint in favor of ESLint

## 0.4.10
- Update to Okteto CLI 2.18.0
- Fixed issue that prevented telemetry from being properly disabled

## 0.4.9
- Update to Okteto CLI 2.15.3

## 0.4.8
- Update to Okteto CLI 2.14.1
- Use `got` to download binary dependencies.

## 0.4.7
- Update to Okteto CLI 2.11.0
- Fix race condition when activating telemetry.

## 0.4.6
- Support docker-compose.yaml files
- Deploy and Destroy commands will ask the user to pick a file if there's more than one Okteto or docker-compose manifests in the root of the repository.
- Update minimum version to Okteto CLI 2.9.1.

## 0.4.5
- Update minimum version to Okteto CLI 2.9.0.
- Automatically pick the manifest if there's a single `okteto.yml` or `docker-compose.yml` file in the repository.
- Fix connectivity issue when using Remote-SSH mode. 
- Automatically calculate the `workdir` based on the sync folders if `workdir` is not declared in the manifest.

## 0.4.4
- Update minimum version to Okteto CLI 2.4.2.
- Add an optional parameter to increase the timeout of the okteto up command.

## 0.4.3
- Fix error with Windows Paths

## 0.4.2
- Fix error on the create manifest task
- Fix compatibility with v1 manifests

## 0.4.1
- Support for [Okteto CLI 2.0](https://www.okteto.com/blog/announcing-the-launch-of-okteto-cli-2-0/).
- You can know [set up a context](https://www.okteto.com/docs/reference/okteto-cli/#context) that will be applied to all commands, independently of your kubernetes context.
- New commands to deploy and delete your development environment, and to set the default namespace for Okteto commands.
- Option to enable/disable Remote-SSH mode.
- Enable SSH-RSA keys for the SSH host created by okteto.
- Handle $HOME directory with spaces correctly.
- Install the correct binary in ARM64 devices.
- Update dependencies.

## 0.3.4
- Update to okteto `1.13.10`
- Add custom icon to the terminal
- Build with Typescript 4

## 0.3.3
- Fix regression on `okteto up`

## 0.3.2
- Update to okteto `1.13.2`

## 0.3.1
- Update to okteto `1.13.1`

## 0.3.0
- Update to okteto `1.12.12`
- Update to syncthing `1.16`

## 0.2.1
- Update to okteto `1.12.5` to explicitly set `PubkeyAcceptedKeyTypes` in the SSH configuration.

## 0.2.0
- Support starting multiple `okteto up` from the same window.
- Update to okteto `1.10.5`.
- Update to syncthing `1.12.0`.
- Detect if `okteto up` crashes.

## 0.1.30
- Change the log level (and add other flags) to the `okteto up` via the `Up Flags` setting.
- Update to okteto `1.9.4`.
- Update to syncthing `1.10.0`.
- Update dependencies to next major version.

## 0.1.29
- Update to okteto `1.8.21` to fix synchronization issues reported by our users.

## 0.1.28
- Update to okteto `1.8.17`.
- Update to syncthing `1.8.0`.
- Update dependencies to next major version.

## 0.1.27
- Update to okteto `1.8.13`.
- Clean leftover syncthing processes

## 0.1.26
- Update to okteto `1.8.12`.
- Show more detail when `okteto up` fails.

## 0.1.25
- Update to okteto `1.8.11`.
- Correctly calculate $HOME for windows users with more than one drive.

## 0.1.24
- Update to okteto `1.8.9`.
- Update dependencies to next major version.
- `okteto down` won't show an error if there's an `up` active.
- Improved error reporting.

## 0.1.23
- Update to okteto `1.8.2` to upgrade to syncthing `1.4.0`.
- Fix issue with Windows install path.
- Update `webpack`.

## 0.1.22
- Update to okteto `1.8.0` to upgrade to syncthing `1.3.4` and improved monitoring.

## 0.1.21
- Update to okteto 1.7.4 to solve sync issues with okteto down.

## 0.1.20
- Fix issue with invalid yaml in the okteto manifest.

## 0.1.19
- Require Okteto `1.7.1`.
- Handle malformed kubeconfig files.
- Don't fail to load extension if machine ID can't be generated.
- Add timeout to long running tasks.
- Update dependencies.
 

## 0.1.18
- Require Okteto `1.6.5`.
- Customize the path to the kubeconfig if needed.

## 0.1.17
- Require Okteto `1.6.3`.
- Update dependencies.

## 0.1.15
- Calculate the correct paths when the namespace is defined in the manifest.
- Support `okteto.yml` and `okteto.yaml`.
- Require okteto `1.6.0`.

## 0.1.14
- Fix missing status message.

## 0.1.13
- Automatically open the correct folder in the remote environment.
- Run `okteto up` by right clicking on the `okteto.yml` file directly.

## 0.1.12
- Change dependency install location to `$HOME/.okteto` on OSX/Linux and `$HOME\AppData\Local\Programs`.
- Download the binaries directly from Github.

## 0.1.11
- `Git Bash mode` setting.

## 0.1.10
- Give the namespace in the manifest the highest priority.

## 0.1.9
- Capture errors if telemetry is enabled.
- Require okteto 1.5.3.
- Install the okteto binary in `%LOCALAPPDATA%` when in Windows.

## 0.1.8
- Include path to subdirectory in the manifest dialog.
- Update README and sample.
- Use port 22100 for remote SSH.

## 0.1.7
- Require okteto 1.5.1.
- New file picker to select the Okteto manifest.
- Improved error messages and reporting.


## 0.1.6
- Added `Okteto: Create manifest`command to initialize the Okteto manifest.

## 0.1.5
- Clean the SSH config when the terminal is disposed.
- Keep the selected manifest in memory instead of in the workspace state.
- Wait until the SSH server can handle connections.
- Automatically upgrade the okteto binary if not compatible with the plugin.

## 0.1.4
- Use `default` if there's no namespace defined in the context.

## 0.1.3
- On `Okteto: Up` failure, automatically open the terminal to show the user what went wrong.
- Set the `cwd` of the terminal to that of the okteto manifest.

## 0.1.2

- Initial release 🎉🎊.
- `Okteto: Install` command to install the Okteto binaries.
- `Okteto: Up command` to start a development environment in your Kubernetes cluster, create an entry in ssh-config and connect with the `Remote - SSH` extension.
- `Okteto: Down` command to clean everything up.

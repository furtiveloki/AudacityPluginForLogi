# AGENTS.md

Instructions for AI coding assistants working in this repository (Claude Code, Copilot, Cursor, Codex and others). People: see `README.md` and `CONTRIBUTING.md`.

## What this project is

Logi Actions SDK plugin (C#, net10.0) that drives Audacity from Loupedeck / MX Creative Console hardware over Audacity's `mod-script-pipe` scripting module. Windows and macOS. User-facing docs: `README.md`. Release history: `CHANGELOG.md`.

## Commands

Run from the repo root.

| Task | Command | Side effects |
| --- | --- | --- |
| Build | `dotnet build -c Debug` | Copies `src/package/` into `bin/Debug/`, writes `%LocalAppData%\Logi\LogiPluginService\Plugins\AudacityPlugin.link` and reloads the plugin in Logi Plugin Service |
| Safe build (compile only) | `dotnet msbuild src/AudacityPlugin.csproj -restore -t:Compile -p:Configuration=Debug -p:SolutionDir=<repo root>/` | None |
| Test | `dotnet test --project tests/AudacityPlugin.Tests` | None. Bare `dotnet test` at the root builds the plugin project and so has the build's side effects |
| Lint and analysis | Part of the build; Markdown: `rumdl check .` | As for the build; `rumdl` has none |
| Dependency audit | `dotnet list src/AudacityPlugin.csproj package --vulnerable --include-transitive`, and the same for `tests/AudacityPlugin.Tests` | None |
| Secret scan | `gitleaks git --redact` | None |
| Hooks (once per clone) | `git config core.hooksPath .githooks` | None |
| Package | `dotnet tool restore`, then `dotnet logiplugintool pack ./bin/Release ./Audacity.lplug4` | None outside the repo |
| Install | `dotnet logiplugintool install ./Audacity.lplug4` | Installs the package into Logi Plugin Service |
| Check command ids | `python tools/verify_commands.py` (Audacity running) | Opens Audacity's pipe, which only one client can hold (see "Audacity scripting facts") |

Details:

- Always build from the root solution or pass `SolutionDir`. Building `src/AudacityPlugin.csproj` on its own puts intermediates in `src/obj/`, whose generated `.cs` files then break later builds with duplicate-attribute errors (fix: delete `src/obj/`).
- Lint: analyzers (`latest-recommended`) and `.editorconfig` style rules are enforced with warnings as errors, in both the plugin and test projects. Markdown config: `.markdownlint.json`.
- Test: xUnit v3 on Microsoft.Testing.Platform, set in `global.json`.
- Tests compile plugin sources as linked files (see `tests/AudacityPlugin.Tests/AudacityPlugin.Tests.csproj`), not via ProjectReference; add a folder there when its classes need tests.
- Dependency audit: the plugin has no NuGet packages, so DLLs bundled with `PluginApi.dll` are not covered. CI runs the test-project audit in `build.yml` and fails on any advisory.
- Secret scan: the pre-commit hook scans staged changes.
- Hooks: gitleaks pre-commit, Conventional Commits commit-msg.
- LogiPluginTool is pinned in `dotnet-tools.json`, the same version as CI.
- Release: push a `vX.Y.Z` tag. `.github/workflows/release.yml` gates on `build-and-test` and the CodeQL `Analyze` checks passing for the tagged commit, checks the csproj and manifest versions, `CHANGELOG.md` and `RELEASE_NOTES_vX.Y.Z.md`, then packs, verifies and publishes the GitHub release. Steps: `docs/release-process.md`.
- Manifest check: after any change to `LoupedeckPackage.yaml`, pack and run `logiplugintool verify <package>.lplug4` (it rejects unknown `supportedDevices` names); `logiplugintool metadata <package>.lplug4` shows what was parsed.
- Plugin log: `%LocalAppData%\Logi\LogiPluginService\Logs\plugin_logs\Audacity.log`.
- Debug: attach to `LogiPluginService.exe` (`.vscode/launch.json`).

## Must follow

<!-- Shared by every project that uses this template. Keep this block as it is; add project rules in the next section. -->

- **Commits:** Conventional Commits (`type(scope): description`; types feat, fix, refactor, test, docs, chore, build, ci; `!` for breaking changes), explaining why, not just what. One logical change per commit, with the build and tests green. The `commit-msg` hook checks the format.
- **Where work goes:** people, and AI sessions a person is watching, commit to `main` (unless "Branch strategy" below says otherwise). Autonomous agents with no one reviewing each step work on a short-lived `agent/<topic>` branch (in its own worktree when local), open a PR and stop. They never merge their own PR or push to `main`.
- **Tests first** for new logic and bug fixes: a failing test, then the code. Never delete or weaken a test to make it pass. Keep logic out of I/O, UI and framework code so it can be tested.
- **Zero warnings:** the build, analysers and lint run with warnings as errors.
- **Secrets:** never commit secrets, tokens, keys or personal data. The `pre-commit` hook runs gitleaks.
- **External input and APIs:** treat all external input as untrusted. Don't write an external API call or data model from memory: check it against the docs, a vendored spec or a real response.
- **Markdown** must pass `rumdl check .`: blank lines around headings, lists and code blocks; no bare URLs; generics such as `List<T>` in backticks; ordered lists that increment.
- **GitHub Actions:** pin every action to a commit SHA; a top-level `permissions: contents: read`; wider scopes only on the job that needs them.
- **Ask first** before breaking changes, new dependencies, schema or API changes, deleting code, authentication, cryptography, data storage, new network calls, or permission changes.
- **Docs:** when behaviour, architecture, dependencies or commands change, update the docs below in the same commit.

## Project rules

- `PluginApi.dll` isn't on NuGet and must never be committed or shipped (Logitech proprietary). The plugin's `PluginApi` reference is `Private=false`, and CI fails if the DLL appears in `bin/Release`.
- Never send Audacity anything the user didn't trigger: any scripting command closes open menus.
- `this.` on all member access, BCL type names (`String`, `Int32`, `Boolean`), `using` directives inside the namespace, Allman braces, `_camelCase` private fields (all from `.editorconfig`).
- One class per file; folders by role (`Actions/`, `Adjustments/`, `Pipe/`, `Helpers/`) matching sub-namespaces of `Loupedeck.AudacityPlugin`.
- Infrastructure is `internal sealed`; SDK-facing action classes are `public`.
- Async: `ConfigureAwait(false)`, fire-and-forget as `_ = ...`, exception filters on specific types.
- `// VERIFY:` marks assumptions not yet confirmed against Audacity or the SDK.
- Comments explain why, not what.

## Architecture

- `src/AudacityPlugin.cs`: plugin root. Owns the single `AudacityPipeClient`; sets plugin status from its connection state.
- `src/AudacityApplication.cs`: links the plugin to Audacity (process `Audacity`, bundle `org.audacityteam.audacity`).
- `src/Actions/AudacityCommand.cs`: all buttons as parameters of one `PluginDynamicCommand`, table-driven (`Defs`). Parameter key = Audacity scripting command id.
- `src/Adjustments/`: Scrub, Zoom and Gain dials; ticks go through `TickCoalescer`.
- `src/Pipe/`:
  - `AudacityPipeClient`: one connection and one `Channel` queue, so request/response pairs never interleave.
  - Reconnects on a 2 s poll; while connected, the poll checks `Plugin.IsApplicationRunning()` instead.
  - The queue is capped at 32.
  - A 10 s response timeout disconnects, so a late reply can't be read as the next command's.
  - Response parsing is in `PipeResponseReader`.
  - Transports behind `IPipeTransport`: `WindowsPipeTransport` (`\\.\pipe\ToSrvPipe` and `FromSrvPipe`) and `UnixFifoTransport` (`/tmp/audacity_script_pipe.{to,from}.<uid>`).
- State is in memory only. Transport state and gain are optimistic: the pipe has no state query or events.
- Icons: `src/Images/<name>[-active|-off].png`, 80x80, embedded resources; regenerate with `python tools/make_icons.py src` (needs Pillow).

## Audacity scripting facts (checked against Audacity 3.7.9)

- `GetInfo: Type=Tracks Format=JSON` lists one entry per track (stereo = one entry, `channels:2`) with `selected`, `kind` and `volume` as **linear** gain.
- `SetTrack: Volume=<dB>` sets the **selected** tracks; there is no track index. `SetTrack: Gain=` (pre-3.x name) returns OK but does nothing, and `tools/verify_commands.py` checks command ids only, not parameters.
- Audacity's JSON doesn't escape backslashes; `TrackListParser` repairs that.
- Any scripting command runs on Audacity's UI thread and closes open menus.
- Only one client can hold the pipe. To probe Audacity while the plugin is loaded, rename `%LocalAppData%\Logi\LogiPluginService\Plugins\AudacityPlugin.link` to `.link.off`, open `loupedeck:plugin/Audacity/reload`, probe, then rename it back and reload.

## SDK notes

- Use the `logi-sdk` skill (from the `logi-actions-sdk` plugin); it searches a local copy of the SDK docs.
- `pluginFolderWin`/`pluginFolderMac` in `LoupedeckPackage.yaml` must match the build output folder (`bin/`), or the plugin won't load.
- `supportedDevices` names must exist in `Loupedeck.DeviceType` (MX Creative Console is `LoupedeckExtendedFamily`).

## Where to look

| When you are | Read |
| --- | --- |
| Writing or changing SDK code, the manifest or packaging | The `logi-sdk` skill, then "SDK notes" above |
| Adding or changing an Audacity command | "Audacity scripting facts" above, then run `tools/verify_commands.py` |
| Changing the pipe client | "Architecture" above and the tests in `tests/AudacityPlugin.Tests` |
| Releasing | `docs/release-process.md` |
| Changing CI | `.github/workflows/`, `.github/actions/` and the `house-rules` skill |

## Docs that must change with the code

<!-- docs-sync and pr-checker read this table. -->

| Doc | Must change when |
| --- | --- |
| `README.md` | Features, actions, setup or commands users see change |
| `CHANGELOG.md` | Any user-visible change (under Unreleased) |
| `AGENTS.md` | Commands, rules or layout change |
| `docs/release-process.md` | Release steps or `release.yml` change |
| `docs/adr/` | A decision that is hard to reverse, or chosen over a real alternative, is made or changed (new ADR; never rewrite an accepted one) |

## CI

- `.github/workflows/build.yml` ("Build and test", windows-latest), check `build-and-test`: builds Release, runs the tests and the test-project dependency audit. This is the check that proves the tests passed.
  - `PluginApi.dll` isn't on NuGet, so CI silently installs Logi Options+ from Logitech's download and checks its Authenticode signature before building.
  - The Options+ install and the package-contents check are local composite actions in `.github/actions/`, shared with `release.yml`.
- `.github/workflows/codeql.yml`, checks `Analyze (csharp)` and `Analyze (actions)`: scans the C# source and the workflows on every push and PR to main and weekly, with `build-mode: none`, so it needs no `PluginApi.dll`.
- `.github/workflows/markdown-lint.yml`, check `rumdl`.
- `.github/workflows/release.yml`: runs on `vX.Y.Z` tags only (see "Commands").
- Actions are pinned to commit SHAs. Dependabot (`.github/dependabot.yml`) raises:
  - one grouped PR a month to bump the actions;
  - a weekly grouped PR for the test project's NuGet packages;
  - a monthly one for LogiPluginTool.

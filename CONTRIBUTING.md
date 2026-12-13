# Contributing

Thanks for helping. Bug reports and feature ideas go in [Issues](https://github.com/furtiveloki/AudacityPluginForLogi/issues).

## Making a change

1. Fork the repository and clone your fork.
2. Run `git config core.hooksPath .githooks` once.
3. Build, test and lint with the commands in the "Commands" table in [AGENTS.md](AGENTS.md). Note that `dotnet build` deploys the plugin to your local Logi Plugin Service; the table gives a compile-only alternative.
4. Write a failing test first for new logic or a bug fix, then the code.
5. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages, for example `fix(pipe): reconnect after Audacity restarts`.
6. Update `README.md` and `CHANGELOG.md` (under Unreleased) when users would notice the change.
7. Open a pull request against `main`. CI must pass. Pull requests are squash-merged, so your commits don't need to be signed.

Never commit `PluginApi.dll`: it belongs to Logitech and comes with Logi Options+.

## AI assistants

- `AGENTS.md` holds the instructions for AI coding assistants, and `CLAUDE.md` points Claude Code at it. Most other assistants read `AGENTS.md` directly.
- Claude Code offers to install this project's plugins (listed in `.claude/settings.json`) when you trust the folder. Accept to get the project's SDK knowledge and agents.
- Run `git config core.hooksPath .githooks` once after cloning. The hooks check commit messages and scan staged changes for secrets ([gitleaks](https://github.com/gitleaks/gitleaks) must be installed).
- Don't skip the hooks (`--no-verify`): CI doesn't repeat the secret scan or the commit message check.

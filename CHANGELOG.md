# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- MCP mode: `gchat mcp` serves the CLI as a stdio MCP server for Claude, Codex, Antigravity,
  Gemini CLI and other clients, with `--read-only`. It needs the new `mcp` extra.
- Remote MCP server: `gchat mcp --http` serves the tools over HTTP with FastMCP, with
  authentication, and never uses credentials stored on the server. It needs the new `remote` extra;
  a `Dockerfile` is included.

## [0.1.4] - 2026-12-29

### Changed

- The setup guide is now in the README, with the common errors, and `docs/` is gone. The message about
  a missing OAuth client points there.

## [0.1.3] - 2026-12-28

### Changed

- Project links now point to the new GitHub username, `rolench`.

## [0.1.2] - 2026-12-20

### Changed

- Dependency and CI updates (Dependabot).

## [0.1.1] - 2026-10-03

### Added

- First release published to PyPI (`pipx install google-chat-cli`).

### Changed

- The release workflow can be re-run safely: it updates an existing GitHub release.

## [0.1.0] - 2026-10-03

### Added

- `auth login | status | logout | scopes`: OAuth Desktop-app login with scope presets
  (`readonly`, `default`, `full`), `0600` token file or OS keyring, `--no-browser` mode,
  7-day Testing-mode warning.
- `spaces list | get | search | find-dm | create`.
- `messages list | get | send | reply | edit | delete`, with time filters (`--since 2h`),
  `--unread`, threads, DMs by email, stdin/file input and attachments.
- `members list | get`, `reactions list | add | remove`, `attachments get | download`,
  `read-state get | mark-read`.
- `api` escape hatch for any Chat REST method, `schema` for machine-readable command
  descriptions, `config show | init`.
- JSON / NDJSON / table output, `--fields`, `--raw`, stable exit codes and JSON errors.
- Safety rails: local read/write allowlists, read-only mode, DM write blocking, mandatory
  `--yes` for non-interactive writes, `--dry-run`, strict resource-name validation.
- Retries with exponential backoff on 429/5xx.
- Agent skill (`skills/gchat/SKILL.md`) and Claude Code plugin marketplace manifest.

[Unreleased]: https://github.com/rolench/google-chat-cli/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/rolench/google-chat-cli/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/rolench/google-chat-cli/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/rolench/google-chat-cli/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/rolench/google-chat-cli/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/rolench/google-chat-cli/releases/tag/v0.1.0

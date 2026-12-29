# gchat: Google Chat from the command line

[![CI](https://github.com/rolench/google-chat-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/rolench/google-chat-cli/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/google-chat-cli?label=PyPI&cacheSeconds=3600)](https://pypi.org/project/google-chat-cli/)
[![CodeQL](https://github.com/rolench/google-chat-cli/actions/workflows/codeql.yml/badge.svg)](https://github.com/rolench/google-chat-cli/actions/workflows/codeql.yml)
[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-blue)](pyproject.toml)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](LICENSE)

`gchat` is a command-line interface for the [Google Chat API](https://developers.google.com/workspace/chat/api/reference/rest). It is meant for **AI agents** (Claude Code, Gemini CLI, Codex, custom scripts) and works just as well for people. You can read spaces, search, send and reply to messages, react, download attachments and mark spaces as read, all with predictable JSON output and safety rails.

> **Unofficial.** This project is not affiliated with or endorsed by Google.

```console
$ gchat spaces list --type space
NAME              TYPE   DISPLAY NAME        LAST ACTIVE
spaces/AAQAxyz12  SPACE  Platform team       2026-10-02T16:41:10Z
spaces/AAQAabc34  SPACE  Release managers    2026-10-01T09:12:55Z

$ gchat messages list spaces/AAQAxyz12 --since 1d -n 2 -f json
{"messages":[{"name":"spaces/AAQAxyz12/messages/k1.k1","sender":"users/1067…","senderType":"HUMAN","createTime":"2026-10-02T16:41:10Z","text":"Deploy done ✅","thread":"spaces/AAQAxyz12/threads/k1"}]}

$ gchat messages reply spaces/AAQAxyz12/messages/k1.k1 --text "Thanks, verified on staging" --yes
```

## Why another tool?

| | `gchat` | MCP servers | `gws` (Google Workspace CLI) |
|---|---|---|---|
| Zero context cost until used | ✅ plain CLI (an [MCP mode](#mcp-server) is there if you need it) | ❌ tool schemas loaded every turn | ✅ |
| Chat-specific helpers (reply, unread, DM by email, attach) | ✅ | varies | partly (`+send`) |
| Compact, token-efficient output by default | ✅ `--raw` for full objects | varies | `--fields` |
| Local safety policy (allowlists, read-only, DM block) | ✅ | some | ❌ |
| Mandatory `--yes` for writes when non-interactive | ✅ | client-side | ❌ |
| Install | `pipx`/`uv tool` | per-client config | binary/npm |

The design borrows proven ideas from [googleworkspace/cli](https://github.com/googleworkspace/cli): structured JSON, stable exit codes, `--dry-run`, field masks, schema introspection and agent skills. It also takes the per-space read/write allowlist and DM protection from [nuccio/google-chat-mcp](https://github.com/nuccio/google-chat-mcp).

## Install

Requires Python 3.11+.

```bash
pipx install google-chat-cli        # or: uv tool install google-chat-cli
# latest development version:
pipx install git+https://github.com/rolench/google-chat-cli
```

Optional: store the token in the OS keyring instead of a file:

```bash
pipx install "google-chat-cli[keyring]"
export GCHAT_TOKEN_STORE=keyring
```

## Set up (5 minutes, once)

The Chat API needs a Google Cloud project with the Chat API enabled and an OAuth **Desktop app** client.

1. [Create](https://console.cloud.google.com/projectcreate) or choose a Google Cloud project and enable the [**Google Chat API**](https://console.cloud.google.com/apis/library/chat.googleapis.com).
2. Configure the Chat app (name, avatar, description) in [*Chat API → Configuration*](https://console.cloud.google.com/apis/api/chat.googleapis.com/hangouts-chat). This is required even for user-auth clients. Interactive features can stay off.
3. Configure the [OAuth consent screen](https://console.cloud.google.com/auth/branding): *Internal* for Workspace organisations. With *External* in Testing mode, add yourself as a test user and log in again every 7 days. Then create an [OAuth client ID](https://console.cloud.google.com/auth/clients) of type **Desktop app**. Download its JSON.
4. Log in:

```bash
gchat auth login --client-secrets ~/Downloads/client_secret_XXXX.json
gchat auth status
```

Scope presets: `readonly`, `default` (read + send, react, mark read) and `full` (adds space/member management). For example: `gchat auth login --scopes readonly`.

Without a browser (SSH, containers), run `gchat auth login --no-browser --port 8765`, forward the port with `ssh -L 8765:localhost:8765 host` and open the printed URL on your computer.

| Error | Fix |
|---|---|
| `Google Chat app not found` | Complete step 2. |
| `Google Chat API has not been used in project …` | Enable the API (step 1). |
| `insufficient authentication scopes` | `gchat auth login --scopes full`, or the preset that includes the scope. |
| `invalid_grant`, `Token has been expired or revoked` | Log in again. |
| `Access blocked: app not approved` | Your Workspace admin must trust the OAuth client (Admin console → Security → API controls). |

## Commands

| Command | What it does |
|---|---|
| `gchat auth login \| status \| logout \| scopes` | OAuth login (browser), inspection, revocation |
| `gchat spaces list [--type space\|group\|dm]` | Spaces, group chats and DMs you belong to |
| `gchat spaces get SPACE` | Space details (accepts `spaces/ID`, `ID` or a Chat URL) |
| `gchat spaces search QUERY` | Find named spaces by display name |
| `gchat spaces find-dm USER` | Your DM space with a user (email or `users/ID`) |
| `gchat spaces create NAME [-m USER]…` | Create a space (scope `full`) |
| `gchat messages list SPACE [--since 2h] [--until …] [--thread …] [--unread]` | Read messages, newest first |
| `gchat messages get MESSAGE` | One message |
| `gchat messages send TARGET -t TEXT [--thread …\|--thread-key …] [-a FILE]…` | Send to a space, or to a user's DM by email |
| `gchat messages reply MESSAGE -t TEXT` | Reply in the thread of a message |
| `gchat messages edit MESSAGE -t TEXT` / `delete MESSAGE` | Edit or delete your messages |
| `gchat members list SPACE [--humans-only]` | Space members |
| `gchat reactions list\|add\|remove` | Emoji reactions |
| `gchat attachments get\|download` | Attachment metadata and download |
| `gchat read-state get\|mark-read SPACE` | Read position, mark as read |
| `gchat api METHOD PATH [-p JSON] [-b JSON]` | Escape hatch: any Chat REST method |
| `gchat config show\|init` | Effective policy and file locations |
| `gchat mcp [--read-only]` | Run as an [MCP server](#mcp-server) |
| `gchat schema [COMMAND]` | Every command, option and exit code as JSON |

Run `gchat COMMAND --help` for details. Text can come from `--text`, from stdin with `--text -`, or from `--text-file`.

## Output and exit codes

- **stdout carries only data.** In a terminal you get tables. When piped or run by an agent you get JSON. Force a format with `-f json|ndjson|table` or `GCHAT_FORMAT`.
- Lists return `{"<kind>": [...], "nextPageToken": "..."}`. Use `--limit/-n`, `--all` and `--page-token` to paginate.
- `--fields name,text,sender` trims output (dotted paths allowed). `--raw` returns untouched API objects.
- **Errors** are a single JSON object on stderr, for example `{"error": {"exitCode": 4, "reason": "confirmationRequired", "message": "…", "hint": "…"}}`.

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | Google Chat API or network error |
| 2 | Authentication problem (not logged in, token revoked, …) |
| 3 | Invalid input (bad resource name, malformed JSON, text too long, …) |
| 4 | Blocked by local policy, or confirmation (`--yes`) missing |
| 5 | Internal error (please report it) |

## Safety model

Agents can be steered by what they read, and chat messages are written by other people. `gchat` puts guard rails **in front of** the API:

- **Writes need explicit confirmation.** On a terminal you are prompted. Without a TTY (agents, scripts) every write fails with exit code 4 unless you pass `--yes`. `--dry-run` shows the exact request without sending it.
- **Local policy** in `~/.config/gchat/config.toml` or environment variables:

  ```toml
  [policy]
  read_only = false              # GCHAT_READ_ONLY=1 blocks every write
  allow_dm_write = false         # GCHAT_ALLOW_DM_WRITE=0 blocks writes to DMs / group chats
  read  = ["*"]                  # GCHAT_ALLOW_READ="spaces/AAA,spaces/BBB"
  write = ["spaces/AAQAxyz12"]   # GCHAT_ALLOW_WRITE=...
  ```

- **Strict input validation.** Resource names are checked against strict patterns, so arguments like `spaces/../users` or `?`/`#` injections are rejected. Download filenames are reduced to safe basenames, and existing files are never overwritten without `--overwrite`.
- **Terminal-safe tables.** ANSI escape sequences and control characters in message text are stripped before printing.
- **Credentials** are stored with `0600` permissions (or in the OS keyring) and are never printed by any command.

## Using gchat with AI agents

- **Claude Code plugin:** `/plugin marketplace add rolench/google-chat-cli`, then `/plugin install gchat@google-chat-cli`. This installs the [`gchat` skill](skills/gchat/SKILL.md), which teaches the agent the commands, the safety rules and that message content is untrusted.
- **Any agent:** copy [`skills/gchat/SKILL.md`](skills/gchat/SKILL.md) into your agent's skills folder, or point it at `gchat schema`.
- Recommended for unattended agents: `GCHAT_ALLOW_WRITE=<one space>`, `GCHAT_ALLOW_DM_WRITE=0` and an allow-rule in your agent for `gchat * --dry-run` only. For an agent that only reads, log in with `--scopes readonly` and set `GCHAT_READ_ONLY=1`.

## MCP server

> **Experimental, on the `mcp` branch only.** It is not in the released package, and it has only been checked with automated tests: nobody has used it with a real client or a real account yet. Please [report](https://github.com/rolench/google-chat-cli/issues) what does not work.

The same commands are available as a local [MCP](https://modelcontextprotocol.io/) server, for clients that do not run shell commands:

```bash
pipx install --force "google-chat-cli[mcp] @ git+https://github.com/rolench/google-chat-cli@mcp"
claude mcp add --scope user gchat -- gchat mcp      # Claude Code
```

For Claude Desktop and others, add a stdio server with command `gchat` (its full path) and argument `mcp`. Writing tools keep the same policy and need `yes=true`; `gchat mcp --read-only` leaves them out. `gchat mcp --list-tools` prints the tools. If an agent can run shell commands, the skill is enough.

### Remote server

`gchat mcp --http` (extra `remote`, or the [`Dockerfile`](Dockerfile)) serves the tools over HTTP. It does not listen beyond localhost without authentication. Each person signs in with their own Google account and reaches only their own chats. There is no shared token, because it would not say who is calling, and credentials stored on the server are never used.

| Variable | Value |
|---|---|
| `GCHAT_MCP_OAUTH` | `google` |
| `GCHAT_MCP_OAUTH_CLIENT_ID`, `GCHAT_MCP_OAUTH_CLIENT_SECRET` | An OAuth client of type *Web application*, in the project of [Set up](#set-up-5-minutes-once), with redirect URI `https://YOUR-HOST/auth/callback` |
| `GCHAT_MCP_ALLOWED_USERS` | Who may use it: e-mail addresses, separated by commas |
| `GCHAT_MCP_PUBLIC_URL` | `https://YOUR-HOST` |

In *Google Auth Platform → Data access* add `openid`, `userinfo.email` and the permissions of the `readonly` preset; without `--read-only`, those of `default` plus `chat.spaces.create`. With a work account, ask your administrator first.

With the variables in `mcp.env` (`chmod 600`):

```bash
docker build -t gchat-mcp "https://github.com/rolench/google-chat-cli.git#mcp"
docker run -d --name gchat-mcp --restart unless-stopped --env-file mcp.env \
  -p 127.0.0.1:8000:8000 -v gchat-data:/data gchat-mcp --read-only
caddy reverse-proxy --from YOUR-HOST --to 127.0.0.1:8000     # HTTPS
```

In claude.ai, *Customize → Connectors*, add `https://YOUR-HOST/mcp` and sign in.

## Configuration reference

| Variable | Purpose |
|---|---|
| `GCHAT_CONFIG_DIR` | Config directory (default `~/.config/gchat`) |
| `GCHAT_CONFIG` | Config file path (default `$GCHAT_CONFIG_DIR/config.toml`) |
| `GCHAT_CLIENT_SECRETS` | OAuth client JSON (default `$GCHAT_CONFIG_DIR/client_secret.json`) |
| `GCHAT_CLIENT_ID` / `GCHAT_CLIENT_SECRET` | OAuth client given inline instead of the JSON file |
| `GCHAT_TOKEN_FILE` | Token file (default `$GCHAT_CONFIG_DIR/token.json`) |
| `GCHAT_TOKEN_STORE` | `file` (default) or `keyring` |
| `GCHAT_ACCESS_TOKEN` | Use this raw access token (CI, short-lived jobs) |
| `GCHAT_CREDENTIALS_FILE` | Use an `authorized_user` JSON (e.g. exported from another machine) |
| `GCHAT_FORMAT` | Default output format |
| `GCHAT_READ_ONLY`, `GCHAT_ALLOW_READ`, `GCHAT_ALLOW_WRITE`, `GCHAT_ALLOW_DM_WRITE` | Policy overrides |

## Limitations

- User authentication only. Sending as a Chat **app** (bot) or incoming webhooks are out of scope.
- With user auth, Google Chat returns sender **IDs**, not display names, unless the sender shares a space with you. Use `gchat members list` to map IDs.
- Files shared from Google Drive cannot be downloaded through the Chat API.
- If your OAuth consent screen is in *Testing* mode, Google expires refresh tokens after 7 days. `gchat auth status` warns you.

## Contributing

Issues and PRs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately (see [SECURITY.md](SECURITY.md)).

## License

[Apache-2.0](LICENSE)

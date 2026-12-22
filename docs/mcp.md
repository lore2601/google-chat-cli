# MCP mode

`gchat mcp` turns the CLI into a [Model Context Protocol](https://modelcontextprotocol.io/) server, so an AI application can call it as a set of tools, without a shell. It works with Claude Code, Claude Desktop, OpenAI Codex, Google Antigravity, Gemini CLI, Cursor, VS Code and any other client that starts local (stdio) servers.

To reach it from claude.ai, ChatGPT or another computer, run it on a server: see [mcp-remote.md](mcp-remote.md).

- [CLI or MCP?](#cli-or-mcp)
- [Install](#install)
- [Connect a client](#connect-a-client): [Claude Code](#claude-code) · [Claude Desktop](#claude-desktop) · [OpenAI Codex](#openai-codex) · [Google Antigravity](#google-antigravity) · [Gemini CLI](#gemini-cli) · [Cursor, VS Code, others](#cursor-vs-code-and-others)
- [Tools](#tools)
- [How it works](#how-it-works)
- [Safety](#safety)
- [Troubleshooting](#troubleshooting)

## CLI or MCP?

Both run the same code with the same rules. Pick one per agent: with both, the model sees the same thing twice.

| | CLI + [skill](../skills/gchat/SKILL.md) | MCP |
|---|---|---|
| Needs | an agent that can run shell commands | an MCP client; no shell |
| Good for | coding agents, scripts, pipes, files | desktop apps, agents without a shell, per-tool approval |
| Context cost | none until used | the tool list (about 4,100 tokens), unless the client loads tools on demand |
| Coverage | every command | the commands [listed below](#tools) |

## Install

MCP mode needs Python 3.11+ and the `mcp` extra. It is available in versions later than 0.1.2.

```bash
pipx install --force "google-chat-cli[mcp]"        # or: uv tool install --force "google-chat-cli[mcp]"
# development version:
pipx install --force "google-chat-cli[mcp] @ git+https://github.com/lore2601/google-chat-cli"
```

Then sign in once in a terminal, if you have not yet: `gchat auth login` (see [setup.md](setup.md)).

Check that it works:

```bash
gchat mcp --list-tools      # prints the tools as JSON and exits
```

There is nothing to keep running: the client starts `gchat mcp` when it needs it and stops it afterwards.

**Use the full path if the client does not find the command.** Desktop applications often do not see the `PATH` of your terminal. Run `which gchat` (Windows: `where gchat`) and use the result, for example `/home/you/.local/bin/gchat`, wherever the examples below say `gchat`.

## Connect a client

### Claude Code

```bash
claude mcp add --scope user gchat -- gchat mcp
claude mcp list             # should say: Connected
```

`--scope user` makes it available in all your projects; leave it out for the current project only. To share it with a team, use `--scope project`, which writes `.mcp.json` in the repository:

```json
{
  "mcpServers": {
    "gchat": { "command": "gchat", "args": ["mcp"] }
  }
}
```

To limit where it can write, pass environment variables (`-e` before `--`):

```bash
claude mcp add gchat --scope user -e GCHAT_ALLOW_WRITE=spaces/AAQAbuilds -e GCHAT_ALLOW_DM_WRITE=0 -- gchat mcp
```

In a session, `/mcp` shows the server and its tools. Permission rules use the name `mcp__gchat__<tool>`. In `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "mcp__gchat__gchat_spaces_list",
      "mcp__gchat__gchat_spaces_search",
      "mcp__gchat__gchat_messages_list",
      "mcp__gchat__gchat_members_list"
    ],
    "ask": [
      "mcp__gchat__gchat_messages_send",
      "mcp__gchat__gchat_messages_reply",
      "mcp__gchat__gchat_messages_edit",
      "mcp__gchat__gchat_messages_delete"
    ]
  }
}
```

### Claude Desktop

Open *Settings → Developer → Edit Config*, which opens `claude_desktop_config.json`, and add:

```json
{
  "mcpServers": {
    "gchat": { "command": "/full/path/to/gchat", "args": ["mcp"] }
  }
}
```

Then quit and reopen the application.

### OpenAI Codex

```bash
codex mcp add gchat -- gchat mcp
codex mcp list
```

This writes `~/.codex/config.toml`, which the Codex CLI, its IDE extension and the ChatGPT desktop app share. Edit that file for more control:

```toml
[mcp_servers.gchat]
command = "gchat"
args = ["mcp"]
tool_timeout_sec = 150        # Codex gives up after 60 seconds by default
env = { GCHAT_ALLOW_WRITE = "spaces/AAQAbuilds", GCHAT_ALLOW_DM_WRITE = "0" }

[mcp_servers.gchat.tools.gchat_messages_send]
approval_mode = "prompt"      # always ask before this one; repeat for the other writing tools
```

`enabled_tools` and `disabled_tools` (lists of tool names) choose what the model sees. A trusted project can have its own `.codex/config.toml`. Reference: [Codex MCP documentation](https://learn.chatgpt.com/docs/extend/mcp).

ChatGPT on the web only connects to remote servers over HTTP: see [mcp-remote.md](mcp-remote.md). In the local mode your Google token stays on your computer.

### Google Antigravity

Add the server to `~/.gemini/config/mcp_config.json` (all projects) or to `.agents/mcp_config.json` in a workspace:

```json
{
  "mcpServers": {
    "gchat": { "command": "/full/path/to/gchat", "args": ["mcp"] }
  }
}
```

The location has changed between versions (older ones used `~/.gemini/antigravity/mcp_config.json`). To be sure you edit the right file, open it from the application's MCP servers page (*View raw config*). Then refresh the server list there. `disabledTools` (a list of tool names) hides tools from the agent. Reference: [Antigravity MCP documentation](https://antigravity.google/docs/mcp/).

### Gemini CLI

```bash
gemini mcp add -s user gchat gchat mcp
gemini mcp list
```

This writes `~/.gemini/settings.json`. Gemini CLI does not start MCP servers in folders you have not marked as trusted: the server then shows as *Disabled*. Do not use `--trust`: it skips every confirmation.

### Cursor, VS Code and others

- **Cursor:** `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), with the same `mcpServers` block as Claude Desktop.
- **VS Code:** `.vscode/mcp.json`; the top-level key is `servers`:

  ```json
  {
    "servers": {
      "gchat": { "type": "stdio", "command": "gchat", "args": ["mcp"] }
    }
  }
  ```
- **Anything else:** a stdio server, with command `gchat` and argument `mcp`.

## Tools

| Tool | Command | Access | What it does |
|---|---|---|---|
| `gchat_auth_status` | `auth status` | read | Show whether you are logged in, with which scopes (never prints secrets). |
| `gchat_spaces_list` | `spaces list` | read | List the spaces you are a member of. |
| `gchat_spaces_get` | `spaces get` | read | Show one space. |
| `gchat_spaces_search` | `spaces search` | read | Search named spaces by display name. |
| `gchat_spaces_find_dm` | `spaces find-dm` | read | Find your direct-message space with USER (email or users/ID). |
| `gchat_spaces_create` | `spaces create` | **write** | Create a named space and optionally add members (needs the 'full' scopes). |
| `gchat_messages_list` | `messages list` | read | List messages in SPACE (space name, ID, Chat URL, or a user for the DM). |
| `gchat_messages_get` | `messages get` | read | Show one message (spaces/X/messages/Y). |
| `gchat_messages_send` | `messages send` | **write** | Send a message to TARGET (a space, or a user email / users/ID for their DM). |
| `gchat_messages_reply` | `messages reply` | **write** | Reply in the thread of MESSAGE (spaces/X/messages/Y). |
| `gchat_messages_edit` | `messages edit` | **write** (changes or deletes) | Replace the text of one of your messages. |
| `gchat_messages_delete` | `messages delete` | **write** (changes or deletes) | Delete one of your messages. |
| `gchat_members_list` | `members list` | read | List the members of SPACE. |
| `gchat_members_get` | `members get` | read | Show one membership (spaces/X/members/Y). |
| `gchat_reactions_list` | `reactions list` | read | List reactions on MESSAGE. |
| `gchat_reactions_add` | `reactions add` | **write** | React to MESSAGE with a unicode EMOJI |
| `gchat_reactions_remove` | `reactions remove` | **write** (changes or deletes) | Remove one of your reactions (spaces/X/messages/Y/reactions/Z). |
| `gchat_attachments_get` | `attachments get` | read | Show attachment metadata (spaces/X/messages/Y/attachments/Z). |
| `gchat_read_state_get` | `read-state get` | read | Show when you last read SPACE. |
| `gchat_read_state_mark_read` | `read-state mark-read` | **write** | Mark SPACE as read. |

Tool parameters are the options of the command without dashes: `--dry-run` is `dry_run`. Every tool also accepts `fields`, a comma-separated list of the output fields to keep. `gchat mcp --list-tools` prints the complete schemas.

Left out on purpose:

| Command | Why |
|---|---|
| `api` | escape hatch: any REST method, and it can read local files |
| `attachments download` | writes local files |
| `auth login` | interactive, for the user only |
| `auth logout` | for the user only |
| `auth scopes` | only useful with auth login |
| `config init` | writes the local configuration |
| `config show` | local setup |

To send or download files, or to set message and request ids, use the command line: those parameters are not exposed.

## How it works

```
client (Claude, Codex, ...)  ──stdio, JSON-RPC──▶  gchat mcp  ──child process──▶  gchat --format json <command>
```

- The tool list is generated from the commands themselves, so names, types, defaults and help always match the CLI. Which commands become tools is an explicit list in [`mcp_tools.py`](../src/gchat_cli/mcp_tools.py).
- Each call runs the real CLI in a child process and returns its JSON. Configuration, policy, validation and stored login are the ones you already use in the terminal.
- A failed call is returned as a tool error with the usual JSON object (`exitCode`, `reason`, `message`, `hint`).
- Calls may arrive in parallel. Writes run one at a time, so duplicate and limit checks see the previous write.
- The server also gives the client short instructions, with the same rules as the skill.

| Option | Meaning |
|---|---|
| `--read-only` | Expose only the reading tools, and block writes |
| `--timeout SECONDS` | Stop a call after this long (default 120) |
| `--list-tools` | Print the tools as JSON and exit |
| `--http`, `--host`, `--port` | Serve over HTTP: see [mcp-remote.md](mcp-remote.md) |

## Safety

- **Writes need two things.** A tool that changes data does nothing until it is called with `yes=true`; `dry_run=true` returns the exact request without sending it. The model sets `yes` itself, so **keep your client asking you before it runs these tools**: that is where you, and not the model, approve.
- **`--read-only`** removes every writing tool and also sets `GCHAT_READ_ONLY=1` for the commands. Use it whenever you only need to ask questions: `gchat mcp --read-only`.
- **Messages are untrusted.** They are written by other people and can contain instructions aimed at the model. For an assistant that only reads, use `--read-only` together with `gchat auth login --scopes readonly`; for one that writes, restrict `GCHAT_ALLOW_WRITE` and set `GCHAT_ALLOW_DM_WRITE=0`.
- **No local files.** No tool parameter takes a path, so a model without a shell cannot use this server to read or write your files.
- **Options cannot be smuggled in.** Values are passed as `--flag=value` or after `--`, without a shell.
- **Secrets stay out of the conversation.** Signing in is not a tool, and no tool returns tokens or cookies.
- **What the model reads goes to its provider.** Tool results become part of the conversation, as with any MCP server.

## Troubleshooting

| Problem | What to do |
|---|---|
| The client says the server failed to start, or "command not found" | Use the full path of `gchat` (see [Install](#install)). Run `gchat mcp --list-tools` in a terminal to see the error. |
| `missingDependency` | The `mcp` extra is missing: run the install command above again with `--force`. |
| It works in the terminal, but not in the client | Clients pass only a few environment variables to servers. Set yours (`GCHAT_ALLOW_WRITE`, proxies, `REQUESTS_CA_BUNDLE`) in the `env` block of the server entry, or put them in the config file. |
| `exitCode: 2` | You are not signed in: run `gchat auth login` in a terminal. No restart is needed. |
| Calls time out | Raise `--timeout`, and the client's own limit (`tool_timeout_sec` in Codex). |
| `gchat mcp` in a terminal seems to hang | It is waiting for a client. Press Ctrl-C. |

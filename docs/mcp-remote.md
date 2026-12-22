# Remote MCP server

`gchat mcp --http` serves the same tools as [MCP mode](mcp.md) over HTTP, so the CLI can run on a server and be used from clients that cannot start a local program: claude.ai, ChatGPT, a phone, another computer. It is built on [FastMCP](https://gofastmcp.com/).

If your client runs on your own computer, you do not need this: [the local mode](mcp.md) is simpler and safer.

- [Read this first](#read-this-first)
- [Try it on your computer](#try-it-on-your-computer)
- [Put it on a server](#put-it-on-a-server)
- [Whose credentials](#whose-credentials)
- [Authentication](#authentication)
- [Connect a client](#connect-a-client)
- [Reference](#reference)
- [Troubleshooting](#troubleshooting)

## Read this first

**The server never uses stored credentials.** Each person signs in with their own Google account and reads only their own chats. This is enforced in the code, and tested: logins saved on that machine, in files or in variables, are not passed to the commands, and every call starts from an empty directory.

Also:

- Without Google sign-in the server does not start, not even on your computer.
- Start with `--read-only`, as in the examples below. Leave it out only when you want to write from remote clients too: writes still need `yes=true` and follow the same policy, but it is the client that decides whether to ask you.
- Use HTTPS. The server itself speaks plain HTTP and expects a reverse proxy, or your hosting platform, to add TLS.
- While people are connected, the server keeps their Google tokens, encrypted, in `/data`, and the key is on the same machine. Whoever controls the machine could use them: choose it accordingly. If no token may leave your computer, use [the local mode](mcp.md).
- With a work account, ask your administrator whether company chats may pass through a server of yours.

## Try it on your computer

```bash
pipx install --force "google-chat-cli[remote]"
gchat mcp --http
```

It needs the Google settings [below](#authentication) even here; use `GCHAT_MCP_PUBLIC_URL=http://localhost:8000` and add `http://localhost:8000/auth/callback` to the redirect URIs. The address is then `http://localhost:8000/mcp`.

## Put it on a server

You need a machine with Docker and a domain name that points to it. The repository has a `Dockerfile`; [Caddy](https://caddyserver.com/) gets the TLS certificate by itself.

**1. Settings.** Create `mcp.env`, readable only by you (`chmod 600 mcp.env`):

```bash
GCHAT_MCP_PUBLIC_URL=https://gchat.example.com
GCHAT_MCP_OAUTH=google
GCHAT_MCP_OAUTH_CLIENT_ID=...
GCHAT_MCP_OAUTH_CLIENT_SECRET=...
GCHAT_MCP_ALLOWED_USERS=you@example.com
GCHAT_ALLOW_DM_WRITE=0
```

**2. `compose.yaml`**, next to it:

```yaml
services:
  gchat:
    build: https://github.com/lore2601/google-chat-cli.git
    command: ["--read-only"]
    env_file: mcp.env
    volumes: ["data:/data"]
    restart: unless-stopped
    read_only: true
    tmpfs: ["/tmp"]
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
  caddy:
    image: caddy:2
    command: caddy reverse-proxy --from gchat.example.com --to gchat:8000
    ports: ["80:80", "443:443"]
    volumes: ["caddy:/data"]
    restart: unless-stopped
volumes:
  data:
  caddy:
```

**3. Start it** and check that strangers are kept out:

```bash
docker compose up -d --build
curl https://gchat.example.com/health                                    # {"status":"ok"}
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://gchat.example.com/mcp   # 401
```

**Without Docker:** install the `remote` extra as above, set the same variables, run `gchat mcp --http` under systemd or similar, and point your reverse proxy at `127.0.0.1:8000`.

**On a hosting platform** (Cloud Run, Fly.io, Render...): deploy the `Dockerfile`, add the arguments `--port N` if the platform expects a port other than 8000, and store the variables as secrets. You need one persistent disk on `/data`, or people must sign in again after each restart, and a single instance. Health checks must send your public name, or `localhost`, as `Host`.

**Several of these CLIs on one machine:** give each its own name (`gchat.example.com`, `other.example.com`).

## Whose credentials

Those of the person who signs in, and nobody else's. Do not run `gchat auth login` on the server or copy a `token.json` there: they would not be used. The Google token of each caller is passed to the command for that call only.

## Authentication

Each person signs in with Google. That login says who they are and gives the server access to **their** chats, and only theirs. There is no shared token: the server refuses to start with `GCHAT_MCP_TOKEN`, because a token does not say who is calling.

The server lets in **only the accounts you list**; anyone else can sign in with Google, but every call is refused.

| Variable | Value |
|---|---|
| `GCHAT_MCP_OAUTH` | `google` |
| `GCHAT_MCP_OAUTH_CLIENT_ID`, `GCHAT_MCP_OAUTH_CLIENT_SECRET` | from the OAuth application you create, see below |
| `GCHAT_MCP_ALLOWED_USERS` | who may use the server, separated by commas. E-mail addresses, one by one |
| `GCHAT_MCP_PUBLIC_URL` | the public address, `https://`, without a path |

In a Google Cloud project where the Google Chat API and the Chat app are configured ([setup.md](setup.md), steps 1 to 3):

1. *Google Auth Platform → Data access*: add the permissions. With `--read-only`: `openid`, `userinfo.email` and those of the `readonly` preset. Without: those of the `default` preset, plus `chat.spaces.create`.
2. *Audience*: choose **Internal** if you have Google Workspace, so that Google itself keeps out people of other organizations. With *External* in testing mode, add each person as a test user; Google then ends logins every 7 days.
3. *Clients → Create client → Web application*. Authorized redirect URI: `https://gchat.example.com/auth/callback`. Do not reuse the Desktop client of `gchat auth login`.

Everybody must accept all the permissions on Google's page, or access is refused. Adding or removing `--read-only` changes them, so everybody must then connect again. To withdraw access, use [your Google account](https://myaccount.google.com/connections).

The first time, the server shows a page that names the application asking for access. Approve it only if you have just started the connection yourself. The state of these logins is stored, encrypted, in `/data/fastmcp`. Changes to the list take effect when the container is created again (`docker compose up -d`).

## Connect a client

The address is always `https://gchat.example.com/mcp`.

### Claude Code

```bash
claude mcp add --scope user --transport http gchat https://gchat.example.com/mcp
```

Then run `/mcp` in a session and choose to authenticate.

### claude.ai, Claude Desktop and mobile

Add a custom connector in the *Connectors* settings and paste the address; the Google sign-in opens when you connect. The connection starts from Anthropic's servers, so the address must be reachable from the internet. Reference: [authentication for connectors](https://claude.com/docs/connectors/building/authentication).

### ChatGPT

Turn on developer mode in the settings, create a connector with the address above and choose OAuth. The menus change often and depend on the plan.

### OpenAI Codex

```bash
codex mcp add gchat --url https://gchat.example.com/mcp
codex mcp login gchat
```

### Google Antigravity, Gemini CLI, Cursor, VS Code and others

Use the address as a "streamable HTTP" server (`serverUrl` in Antigravity, `httpUrl` in Gemini CLI, `url` in Cursor and VS Code), without headers, and sign in when the client asks. It must support OAuth for remote servers.

## Reference

| Option | Meaning |
|---|---|
| `--http` | Serve over HTTP |
| `--host ADDRESS` | Address to listen on (default `127.0.0.1`; `0.0.0.0` in the container) |
| `--port N` | Port (default 8000) |
| `--read-only` | Expose only the reading tools, and block writes |
| `--timeout SECONDS` | Stop a call after this long (default 120) |

Secrets are read only from environment variables, because other users of a machine can see command lines. The commands that the server runs receive neither the `GCHAT_MCP_*` variables nor any credential of the server: only the `GCHAT_READ_ONLY` and `GCHAT_ALLOW_*` limits and the policy in `config.toml`.

```
client ──HTTPS──▶ reverse proxy ──HTTP──▶ gchat mcp --http ──child process──▶ gchat --format json <command>
                                          (authentication)
```

- [`mcp_tools.py`](../src/gchat_cli/mcp_tools.py) (`REMOTE`) says what may pass to the commands: anything not listed is dropped.
- [`mcp_http.py`](../src/gchat_cli/mcp_http.py) adds FastMCP's HTTP transport and authentication; the way tools run is that of [the local mode](mcp.md#how-it-works).
- Sessions are stateless: clients do not need to reconnect after a restart.
- With a public URL set, requests for other host names, or from other web origins, are refused.
- At most eight commands run at the same time.

## Troubleshooting

| Problem | What to do |
|---|---|
| `unsafeOrInvalidSetup` at start | The message says which variable is missing or wrong. |
| `missingDependency` | Install the `remote` extra, not only `mcp`. |
| `401` | You are not signed in, your address is not in `GCHAT_MCP_ALLOWED_USERS`, or you did not accept all the permissions on Google's page. |
| `421 Misdirected Request` | The `Host` header is not the one of `GCHAT_MCP_PUBLIC_URL`. Fix the variable, or make the proxy pass the original host. |
| `redirect_uri` error from Google or GitHub | The callback in their settings must be exactly your public URL followed by `/auth/callback`. |
| `credentialsRequired`, or `exitCode: 2` | Connect again and sign in with Google. |
| Long calls are cut off | Raise the read timeout of the proxy, and `--timeout`. |

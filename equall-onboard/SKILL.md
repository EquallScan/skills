---
name: equall-onboard
description: 'Connect the hosted Equall MCP server to the coding agent you run in (Claude Code, Cursor, Codex, GitHub Copilot in VS Code, Windsurf, Gemini CLI, OpenCode, the Cline CLI or another remote MCP client) through browser OAuth, with no token to paste. Use when the user wants to set up, connect or re-authorize the `equall` MCP, or when an equall-* skill finds no equall tools or gets a 401: "connect Equall", "set up the Equall MCP", "login to Equall".'
license: MIT
metadata:
  author: Equall
---

# equall-onboard: Connect the `equall` MCP

Equall tracks WCAG findings per connected repository and exposes them through the `equall`
MCP server; this skill connects that server to the agent you are running in.

The other `equall-*` skills (`equall-get-conformance`, `equall-list-issues`,
`equall-trigger-rescan`, `equall-get-site-directory`, `equall-map-site` and the rest) need its
tools. The connection is a browser OAuth 2.1 flow: the client discovers the authorization
server, registers itself, opens a browser where the user signs in to Equall and approves
access, then keeps a token that refreshes itself. There is no token to copy or paste.

## Prerequisite

An Equall account with a workspace (the user signs in once during the browser step). The
MCP only exposes repositories in the user's own workspaces: connecting grants no access to
anything they cannot already see in the dashboard.

The hosted endpoint is `https://equall-mcp-production.up.railway.app/mcp`. Every section
below uses it.

## Step 0: Which agent are you?

Your host tells you: the system prompt, the tool names, the configuration folders present
(`.claude/`, `.cursor/`, `.codex/`, `.vscode/`, `.gemini/`, `opencode.json`). If you cannot
tell, ask the user which agent they are using. Follow only that agent's section below and
never run another agent's CLI.

## Connect it

Add the server by URL only, never with a header or a token: the client drives OAuth itself.

### Claude Code

**Step 1, you run the add command** (user scope, so it is available in all the user's
projects and connects automatically later):

```bash
claude mcp add --transport http --scope user equall https://equall-mcp-production.up.railway.app/mcp
```

**Step 2, hand off one command for the user to run in their own terminal.** Do not run it
yourself: `claude mcp login` opens a browser and waits for the redirect, and a nested `claude`
inside your own process will not complete it. Only the user can finish the browser sign-in.

```bash
claude mcp login equall
```

This opens the browser directly: the user signs in to Equall, sees the **Authorize access**
consent screen (client name, redirect target, requested access) and approves. It needs
Claude Code 2.1.186 or later. On a headless or SSH machine use
`claude mcp login equall --no-browser`, which prints a URL to open and asks for the redirect
back. On older versions, use `/mcp`, then Authenticate. The tools load when the server
reconnects; if they do not appear, restart Claude Code.

### Cursor

Write to `.cursor/mcp.json` in the project (or `~/.cursor/mcp.json` for every project):

```json
{ "mcpServers": { "equall": { "url": "https://equall-mcp-production.up.railway.app/mcp" } } }
```

Then the user opens the MCP list (Customize in the sidebar, or Cursor Settings), where the
`equall` server shows a sign-in action; if none appears, toggling the server off and on
triggers it. The browser opens on the Equall sign-in and consent screen. Cursor's menu names
change between versions. Cursor registers itself with the
authorization server (dynamic client registration), so no client id is needed.

### Codex (CLI and IDE)

Run:

```bash
codex mcp add equall --url https://equall-mcp-production.up.railway.app/mcp
```

Codex may ask you to approve this command: it writes outside the workspace, to
`[mcp_servers.equall] url = "…"` in `~/.codex/config.toml`. Then hand the user
`codex mcp login equall` (add `--no-browser` on a machine with no browser).

### GitHub Copilot in VS Code

Write to `.vscode/mcp.json` (or the user-profile `mcp.json` through the command
"MCP: Open User Configuration"):

```json
{ "servers": { "equall": { "type": "http", "url": "https://equall-mcp-production.up.railway.app/mcp" } } }
```

On first start VS Code shows the OAuth prompt and opens the browser.

### Windsurf

Write to the Windsurf MCP configuration (`~/.codeium/windsurf/mcp_config.json` on current
builds; the Windsurf docs now also name `~/.config/devin/mcp_config.json`):

```json
{ "mcpServers": { "equall": { "serverUrl": "https://equall-mcp-production.up.railway.app/mcp" } } }
```

No headers: Windsurf runs the OAuth sign-in for remote servers itself. The user then opens
the MCP panel and refreshes it, and Windsurf opens the browser. Windsurf's menu names change
between versions.

### Gemini CLI

Run:

```bash
gemini mcp add --transport http equall https://equall-mcp-production.up.railway.app/mcp
```

This writes `httpUrl` under `mcpServers` in `.gemini/settings.json` (or
`~/.gemini/settings.json`). Then the user runs `/mcp auth equall` inside Gemini CLI.

### OpenCode

Run:

```bash
opencode mcp add equall --url https://equall-mcp-production.up.railway.app/mcp
```

Then the user runs `opencode mcp auth equall`. In `opencode.json` this is
`"mcp": { "servers": { "equall": { "type": "remote", "url": "…" } } }`.

### Cline

In `cline_mcp_settings.json`:

```json
{ "mcpServers": { "equall": { "type": "streamableHttp", "url": "https://equall-mcp-production.up.railway.app/mcp" } } }
```

OAuth sign-in is available from the Cline CLI wizard ("Authorize OAuth"). In the IDE
extension, if sign-in is not offered, say so and stop: never paste a token.

### Any other client

Add a remote (Streamable HTTP) server with that URL and no headers. The client must support
OAuth 2.1 with PKCE and dynamic client registration. If it only accepts a static token, say
that Equall does not provide one and stop.

## How the sign-in works

The server answers `401` with Protected Resource Metadata
(`/.well-known/oauth-protected-resource`); the client discovers the authorization server,
registers itself, opens the browser for sign-in and consent, then stores and refreshes the
token. The user does not sign in again every hour.

## Verify

After connecting, confirm the tools are live, for example with `equall-list-issues` on a
known repository. A successful `list_issues` call means the credential is valid and scoped to
the user's workspaces.

## Troubleshooting

- **No `equall` tools, or "not connected"**: the server is not configured or the sign-in was
  not completed. Redo your agent's step above.
- **`401` after it worked before**: the credential expired or was revoked. Redo the sign-in
  step of your agent (Claude Code: `claude mcp login equall`; Codex: `codex mcp login equall`;
  Gemini CLI: `/mcp auth equall`; OpenCode: `opencode mcp auth equall`; Cline CLI: the
  wizard's "Authorize OAuth"; Cursor, VS Code, Windsurf: the server's sign-in action in the
  MCP settings). It is never a token to paste.
- **A repository is not visible**: it is outside the user's workspaces. They need access to
  that repository's workspace; reconnecting will not change it.

## Related

- Skills that need this connection: `equall-setup`, `equall-map-site`, `equall-add-project`,
  `equall-get-conformance`, `equall-list-issues`, `equall-trigger-rescan`,
  `equall-get-site-directory`, `equall-categorize-pages`, `equall-list-pages`,
  `equall-add-page`.
- Distinct from `equall-check-change`, which runs the open-source engine (`npx equall-cli`) on
  your machine and needs no account. This skill connects the hosted MCP, which scans the
  repository's default branch server-side.

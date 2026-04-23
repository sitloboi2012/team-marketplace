# MCP setup

This plugin wires four MCP servers. Three are remote HTTP (click-through OAuth in Claude Code). One — Google Workspace — runs locally on your machine and needs a 5-minute one-time setup.

## TL;DR checklist

- [ ] Notion: OAuth on first use, then share your top-level Notion page with the integration
- [ ] Slack: workspace admin approves the app, then OAuth on first use
- [ ] Fathom: OAuth on first use
- [ ] Google Workspace: install `uv`, create a Google Cloud Desktop OAuth client, set two env vars

Run `/mcp` inside Claude Code any time to see which servers are connected.

---

## Notion

Transport: remote HTTP (`https://mcp.notion.com/mcp`). No install needed.

**First-use flow:**

1. Use any tool that touches Notion (e.g. ask Claude "find my /Team page in Notion"). Claude Code will prompt you to authorize.
2. Authorize in the browser that opens.
3. **Important:** Go to the top-level Notion page you want Claude to see → click `•••` → `Add connections` → select the MCP integration. Without this, API calls return "object not found" even with a valid token.

## Slack

Transport: remote HTTP (`https://mcp.slack.com/mcp`). No install needed.

**Prerequisite:** Your Slack workspace admin must have an approved Slack app that allows MCP access (either directory-published or an internal app). Unlisted apps are blocked from MCP.

**First-use flow:**

1. Use any Slack-touching tool. Claude Code prompts you to OAuth.
2. Sign in with your workspace account. The app must be one your admin has approved.
3. You're in.

Limitations: the Slack MCP does not support SSE (HTTP streaming only) and does not support Dynamic Client Registration.

## Fathom

Transport: remote HTTP (`https://api.fathom.ai/mcp`). No install needed.

**First-use flow:** OAuth on first invocation. Done.

Fathom's MCP is new (April 2026). Expect tool surface to evolve.

---

## Google Workspace

Covers Gmail, Calendar, Drive, Docs, Sheets, Slides, Tasks, Contacts — all in one MCP. Runs locally via `uvx`, so no infra to host. One-time setup: ~5 minutes.

### Step 1: Install `uv`

`uv` is a fast Python runtime. It auto-fetches the MCP server on first run.

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify: `uvx --version`

### Step 2: Create a Google Cloud OAuth Desktop client

This gives you a private OAuth client that auths against your own Google account. It's free. It does **not** require Google verification because "Desktop app" clients are exempt.

1. Go to [console.cloud.google.com](https://console.cloud.google.com/) and sign in with your work Google account.
2. Create a new project (top bar → project picker → "New Project"). Name it something like `claude-workspace-mcp`.
3. **Enable APIs.** Menu → `APIs & Services` → `Enabled APIs & services` → `+ ENABLE APIS AND SERVICES`. Enable each of:
   - Gmail API
   - Google Calendar API
   - Google Drive API
   - Google Docs API
   - Google Sheets API
   - Google Slides API
   - Google Tasks API
   - People API (for Contacts)
4. **Configure OAuth consent screen.** Menu → `APIs & Services` → `OAuth consent screen`. Pick `External` (or `Internal` if you have Workspace). Fill in app name (`Claude Workspace MCP`) and your email. Save. You can stay in "Testing" mode — add your own email as a test user.
5. **Create OAuth credentials.** Menu → `APIs & Services` → `Credentials` → `+ CREATE CREDENTIALS` → `OAuth client ID` → Application type: **Desktop app** → name it `claude-code`. Save.
6. Copy the **Client ID** and **Client secret** from the dialog.

### Step 3: Put the credentials where Claude Code can read them

Add the two env vars to your shell profile (`~/.zshrc`, `~/.bashrc`, or equivalent):

```bash
export GOOGLE_OAUTH_CLIENT_ID="123...apps.googleusercontent.com"
export GOOGLE_OAUTH_CLIENT_SECRET="GOCSPX-..."
```

Reload your shell: `source ~/.zshrc` (or restart your terminal).

### Step 4: Verify

Start Claude Code, then ask "list my next 3 calendar events". On first run, a browser window opens for Google consent. Approve. Done.

You can also run `uvx workspace-mcp --help` directly in your terminal to confirm `uvx` can fetch the package.

### Troubleshooting

- **`uvx: command not found`** — shell didn't pick up the `uv` install. Open a new terminal, or add `~/.local/bin` to `PATH`.
- **"Access blocked: This app's request is invalid"** — the OAuth consent screen isn't configured, or your email isn't added as a test user. Revisit Step 2.4.
- **"Connection closed" on Windows** — `npx`/`uvx` on native Windows needs a `cmd /c` wrapper. Use WSL instead — it's the supported path.
- **MCP not appearing in `/mcp`** — try `/reload-plugins` or restart Claude Code. Check `claude mcp list` from the shell.

### Security notes

- Your Client ID + Secret live on your machine only. They're not committed to this repo.
- OAuth tokens are cached locally by the MCP server. Revoke access any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- The MCP has whatever Gmail/Calendar/Drive scopes you consent to on first use — nothing broader.

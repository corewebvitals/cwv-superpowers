---
name: setting-up-coredash
description: Use when setting up the CoreDash MCP server for Core Web Vitals diagnosis — "how do I connect CoreDash", "set up CoreDash", "add CoreDash to Claude", "connect CoreDash with OAuth / browser login", "get a CoreDash API key", "CoreDash isn't connected", or when the cwv-superpower orchestrator has no CoreDash connection and the user wants to connect. Walks through client detection, sign-in or sign-up, browser sign-in (OAuth) or API-key authentication, per-client MCP configuration, and adding a first site.
version: 2.3.1
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Setting Up CoreDash

## Invocation

Called by the `cwv-superpower` orchestrator when CoreDash is unavailable and the user wants to connect, or invoked directly when the user asks how to set up CoreDash MCP.

Do not skip steps. Walk the user through each step and wait for confirmation before moving to the next.

The server: `https://app.coredash.app/api/mcp` (Streamable HTTP). It accepts a browser sign-in (OAuth 2.1 with PKCE and dynamic client registration, so no key and no client id) or a CoreDash API key.

---

## Step 1: Detect the MCP client

Ask the user which tool they are working in:

> "Which AI tool are you using?"
> - Claude (claude.ai, the Claude desktop app or the mobile app)
> - Claude Code (terminal)
> - Cursor
> - Windsurf
> - Gemini CLI
> - Other

Store the answer for Step 4.

---

## Step 2: CoreDash account

A browser sign-in needs no account beforehand: the CoreDash sign-in page that opens during the connection also creates one (Google, GitHub or email).

An API key needs an account first. If the user has none, say the following and wait:

> "Create a CoreDash account at https://app.coredash.app/signup first. Come back here when you're in."

Without a site in CoreDash, the connection already works for any address: `check_site` reads Google's CrUX data and `run_lighthouse` runs a lab test. Measuring real users needs a site: the first site of an account starts a 10-day trial, no card needed.

---

## Step 3: Choose a connection method

| Method | Best for | API key needed? |
|---|---|---|
| **Browser sign-in (OAuth)** | Claude, Claude Code, Gemini CLI and other clients that support OAuth | No |
| **API key (`cdk_master_…`)** | Cursor and Windsurf, scripts and CI, and any client without OAuth | Yes |

Both connect to the same hosted server and read the same sites: every site the user can open in CoreDash, their own and the ones where they are a guest.

- Claude, Claude Code, Gemini CLI → **Option A (browser sign-in)** in Step 4.
- Cursor, Windsurf, headless or CI use → **Option B (API key)** in Step 4. CoreDash's sign-in does not accept Cursor's `cursor://` redirect, so Cursor uses a key.

---

## Step 4: Connect

### Option A — Browser sign-in (OAuth)

#### Claude (claude.ai, desktop and mobile)

The desktop and mobile apps use the connectors of the claude.ai account, so one setup covers all three.

> 1. Open the CoreDash listing in the Claude directory: https://claude.ai/directory/connectors/coredash and connect it.
>    Or, on claude.ai: **Customize** → **Connectors** → **Add custom connector**, name it `CoreDash` and paste `https://app.coredash.app/api/mcp`.
> 2. Sign in to CoreDash (or create an account) and click **Connect** on the consent page. It lists the sites the connection will read.

On a Team or Enterprise plan an owner adds the connector first, under **Organization settings** → **Connectors**. Members then connect it from **Customize** → **Connectors**.

#### Claude Code (terminal)

Add the server with no header:

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp
```

Then sign in from inside an interactive Claude Code session:

> 1. Run `/mcp`
> 2. Select **coredash**
> 3. Choose **Authenticate**
> 4. Your browser opens the CoreDash sign-in and consent page: sign in, check the sites listed, and click **Connect**.

Claude Code keeps an OAuth token that refreshes itself (1-hour access token, 30-day refresh token). The user can revoke it in CoreDash at any time.

> **Note:** OAuth starts from `/mcp → Authenticate`, not from `claude mcp list`. `claude mcp list` is only a health check: it reports the server as failing until you sign in. That's expected; complete the `/mcp` flow above and it connects.

#### Gemini CLI

Add to `~/.gemini/settings.json` (or `.gemini/settings.json` in a project):

```json
{
  "mcpServers": {
    "coredash": {
      "httpUrl": "https://app.coredash.app/api/mcp"
    }
  }
}
```

Gemini CLI discovers CoreDash's OAuth by itself. Run `/mcp auth coredash` in Gemini CLI and sign in when the browser opens.

Once signed in, skip to Step 5 to verify.

---

### Option B — API key

First, create the key. Tell the user:

> "Let's create an API key. In the CoreDash app:
> 1. Open **Account** → **API keys** (https://app.coredash.app/account/api-keys)
> 2. Create a key. **Read** covers every read, `check_site` and `run_lighthouse`, and starting traces and Lighthouse runs on sites you own (not on a site where you are a guest). To let the AI add a site with `add_site`, pick **Read and write**.
> 3. Copy the key: it starts with `cdk_master_`. Keep it out of shared files and repositories."

Ask: "Do you have your API key copied?" Wait for confirmation, then provide the exact config for the tool the user chose in Step 1. Replace `cdk_master_your_key` with their key in every snippet.

#### Claude Code (terminal)

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp \
  --header "Authorization: Bearer cdk_master_your_key"
```

> Tip: for interactive Claude Code use, Option A (browser sign-in) is simpler and needs no key. Use this command for headless or scripted setups.

#### Cursor

Add this to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "coredash": {
      "url": "https://app.coredash.app/api/mcp",
      "headers": {
        "Authorization": "Bearer cdk_master_your_key"
      }
    }
  }
}
```

#### Windsurf

Add this to `~/.codeium/windsurf/mcp_config.json` (Windows: `%USERPROFILE%\.codeium\windsurf\mcp_config.json`), then refresh the MCP servers in Windsurf:

```json
{
  "mcpServers": {
    "coredash": {
      "serverUrl": "https://app.coredash.app/api/mcp",
      "headers": {
        "Authorization": "Bearer cdk_master_your_key"
      }
    }
  }
}
```

#### Gemini CLI with a key

Use the Option A entry with a header:

```json
{
  "mcpServers": {
    "coredash": {
      "httpUrl": "https://app.coredash.app/api/mcp",
      "headers": {
        "Authorization": "Bearer cdk_master_your_key"
      }
    }
  }
}
```

#### Other MCP clients

Tell the user:

> "Any client that speaks MCP over HTTP needs the server URL `https://app.coredash.app/api/mcp`. If it supports OAuth, it asks you to sign in to CoreDash and needs nothing else. Without OAuth, it sends the header `Authorization: Bearer cdk_master_your_key`.
>
> Check your client's documentation for how to add a remote (HTTP) MCP server."

---

## Step 5: Verify the connection

Once the user confirms they've connected — signed in (Option A) or saved the config and restarted their client (Option B) — silently call `list_projects`. Do not announce the test beforehand.

- **If it lists sites:** say

> "Connected. CoreDash is live: I can see your real-user Core Web Vitals."

With more than one site, ask which one to work on and pass its `id` as `project_id` from now on. Then tell the user which skill they were trying to run originally and offer to continue with it.

- **If the list is empty:** the connection works, there is just no site yet. Say so, offer `check_site` for their address (CrUX, free), and offer to add the site. Ask before calling `add_site` with the site's address. A browser sign-in may add sites; with an API key, `add_site` needs a **Read and write** key (a Read key gets 403). It returns the install steps (the snippet for the `<head>`, the WordPress plugin and a prompt for an AI coding tool). If it answers with `payUrl`, nothing was added: show the link, the user picks a plan there. After the install, call `install_status`; real-user tools have enough data from 50 page views (`ready`).

- **If it answers 401 or the user hasn't signed in yet:**
  - **Option A (OAuth):** say
    > "You still need to sign in. In Claude Code run `/mcp`, select **coredash** and choose **Authenticate**; your browser opens the CoreDash sign-in. Note that `claude mcp list` shows the server as failing until you do this; that health check doesn't start the sign-in."
    In Claude, open **Customize** → **Connectors** and connect CoreDash again.
  - **Option B (API key):** say
    > "The API key looks wrong. Check that it starts with `cdk_master_`, has no extra spaces, and that `Bearer ` comes before it. If the key was lost, create a new one under Account → API keys."

- **If a read answers 402:** the site's trial or plan has ended. Give the user `billingUrl` from the answer.

- **If the tool is not found or unavailable**: say

> "The MCP server isn't loading yet. Fully quit and restart your AI client (not just reload). On Claude Code, run `claude mcp list` to confirm the server appears, then, for OAuth, run `/mcp → Authenticate` to sign in."

---

## Notes (share only if the user asks)

- **What a connection reads:** every site the user can open in CoreDash, their own and the ones where they are a guest. It never reads another person's sites.
- **What it can change:** four tools write. `add_site` adds a site to the user's account (ask first; with a key it needs Read and write, a browser sign-in may add sites). `run_lighthouse` tests any page. `start_trace` and `start_lighthouse_run` start a test on a site the user owns; a guest gets 403. Nothing changes or deletes the user's website or their CoreDash data.
- **OAuth:** the token refreshes itself (1-hour access token, 30-day refresh token). Re-run `/mcp → Authenticate` after revoking.
- **API keys:** a key is personal and reads the sites of the person who made it. Older keys that start with `cdk_` (without `master_`) still work and read the one site they were made for.
- Don't set any environment variable for either method — it isn't part of the connection flow.
- **To revoke access:** for OAuth, **Account** → **Connected apps** (https://app.coredash.app/account/apps); for a key, **Account** → **API keys**.
- **Limits:**

| What | Limit |
|---|---|
| Requests per key or token | Per minute, by plan: 60 (Starter and trials), 120 (Standard), 240 (Studio), 480 (Growth), 960 (Scale and Enterprise) |
| `start_trace`, `start_lighthouse_run` | 20 each per site per UTC day |
| `run_lighthouse` | 3 per account per UTC day |
| `check_site` | 100 addresses per account per UTC day |

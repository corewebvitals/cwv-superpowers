# CWV Superpowers

Skills that let an AI coding agent diagnose and fix Core Web Vitals with real user data from [CoreDash](https://www.coredash.app).

**What it does:** your agent reads LCP, INP and CLS from your own visitors in CoreDash. It finds the pages that fail, names the element and the slowest sub-phase, traces that one page in Chrome, and then fixes the code, writes an HTML report, or both. You stay in one conversation.

## What You Get

| Capability | What it does |
|---|---|
| **Discovery** | Finds the pages and metrics that fail at p75, poor before needs improvement, mobile before desktop |
| **Sub-phases** | Reads the p75 of TTFB, Load Delay, Load Time and Render Delay for LCP (each its own p75) and names the bottleneck |
| **INP attribution** | Names the slow interaction element, the script behind it (Long Animation Frames) and the load state |
| **CLS causes** | Matches the shift to one of five causes: images without dimensions, font swaps, injected content, late resources, animations |
| **Chrome tracing** | Traces the page CoreDash picked on a throttled mobile profile and looks only at the bottleneck |
| **Code fixes** | Makes the smallest change that fixes it and names the file, the line and the element |
| **HTML reports** | Writes a report with filmstrip, waterfall, sub-phase charts and the root cause |

## Requirements

- **[CoreDash](https://coredash.app) account** with real user data flowing (the first site starts a 10-day trial, no card needed). Without a site, the CoreDash MCP still checks any address in CrUX and runs Lighthouse tests.
- **A way to sign in:** a browser sign-in (OAuth, no key; the sign-in page also creates an account), or a **CoreDash API key** (`cdk_master_…`, made under Account, API keys) for CI and clients without OAuth.
- **[Claude Code](https://code.claude.com/docs/en/setup)**, or another agent listed below.
- **A browser for traces (optional):** the [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) is preferred, because it throttles CPU and network. `claude --chrome` with the Claude in Chrome extension also works, without throttling. Without either, the skills read the load trace CoreDash keeps for a URL (structure and waterfall only, no interaction).

## Installation

### Claude Code

```bash
# Add the marketplace
/plugin marketplace add corewebvitals/cwv-superpowers

# Install the plugin
/plugin install cwv-superpowers@cwv-superpowers
```

Then connect the CoreDash MCP if you haven't already. Two ways to sign in:

**Browser sign-in (OAuth), no API key:**

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp
```

Then run `/mcp`, select **coredash** and choose **Authenticate**. Your browser opens the CoreDash sign-in; check the sites listed and click **Connect**. The connection reads every site you can open in CoreDash. Claude Code keeps a token that renews itself (1-hour access, 30-day refresh); revoke it in CoreDash under Account, Connected apps. Until you sign in through `/mcp`, `claude mcp list` shows the server as failing.

Already connected CoreDash on claude.ai? It shows in `/mcp` when you sign in to Claude Code with the same Claude account.

**API key, for CI and scripts:**

```bash
claude mcp add --transport http coredash https://app.coredash.app/api/mcp \
  --header "Authorization: Bearer cdk_master_your_key"
```

Replace `cdk_master_your_key` with a key from CoreDash, Account, API keys (https://app.coredash.app/account/api-keys). In CI, read it from a secret.

**Chrome DevTools MCP, for traces with throttling:**

```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

Start a new Claude Code session after installing, so the SessionStart hook loads the orchestrator skill.

### Cursor (now Grok Build)

The repo has a Cursor plugin manifest at `.cursor-plugin/plugin.json` pointing at the same skill set. Install via Cursor's plugin UI from the GitHub repo URL.

### Gemini CLI

The repo has a Gemini extension at `gemini-extension.json` with `GEMINI.md` auto-loading the orchestrator skill. Install via:

```bash
gemini extensions install https://github.com/corewebvitals/cwv-superpowers
```

### Other MCP-compatible clients

The CoreDash MCP server works with any client that supports HTTP MCP servers:

| Setting | Value |
|---|---|
| Endpoint | `https://app.coredash.app/api/mcp` |
| Auth (clients with OAuth) | Browser sign-in (OAuth), no key |
| Auth (clients without OAuth, CI) | Header `Authorization: Bearer cdk_master_your_key` |

In Claude (claude.ai, desktop and mobile), add CoreDash from the directory: https://claude.ai/directory/connectors/coredash.

Ask the agent to "set up CoreDash": the `setting-up-coredash` skill has the steps per client (Claude, Claude Code, Cursor, Gemini CLI and others). Pages per assistant: https://www.coredash.app/ai-agent

### Verify installation

Ask your agent: **"What are my Core Web Vitals?"**

If CoreDash is connected, it returns LCP, INP, CLS, FCP and TTFB from your visitors. With no site in CoreDash yet, it offers a CrUX check of your address and to add the site.

### Permission prompts

The orchestrator skill is inlined into the session by a `SessionStart` hook, so the agent doesn't need to `Read` it (which would prompt). Peer skills are loaded internally via the `Skill` tool, also without a prompt. CoreDash MCP calls, `Write`/`Edit`/`Bash` for code fixes and the Chrome tools still ask for permission. Approve them once and Claude Code remembers it for the session.

## Usage

Start Claude Code with `claude` (the Chrome DevTools MCP is picked up by itself; `claude --chrome` is the alternative) and ask:

- **"Find my biggest CWV issue and fix it"**: discovery, diagnosis and the fix
- **"My product pages are slow"**: diagnosis of one group of pages
- **"LCP on /product/shoes-42 is bad"**: one URL
- **"Generate a report"**: an HTML report with all findings

The skill checks what is connected and works with:

| Chrome | CoreDash | What you get |
|---|---|---|
| Yes | Yes | Full analysis: CoreDash finds the issue, the trace explains it, then the fix and the report |
| No | Yes | Diagnosis from CoreDash: element, bottleneck sub-phase, trend, fix. Traces come from the load trace CoreDash keeps |
| Yes | No | Lab audit: a Chrome trace without data from your visitors (offers the CoreDash setup; without a site it can still check CrUX) |
| No | No | Setup: walks you through connecting both |

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│  1. Discovery                                               │
│     CoreDash → worst pages, worst metrics, distributions    │
├─────────────────────────────────────────────────────────────┤
│  2. Diagnosis                                               │
│     LCP: TTFB / LOADDELAY / LOADTIME / RENDERDELAY         │
│     INP: INPUTDELAY / PROCESSING / PRESENTATION             │
│     CLS: 5 cause patterns (images, fonts, injected, ...)   │
├─────────────────────────────────────────────────────────────┤
│  3. Chrome Trace                                            │
│     Mobile profile (Fast 3G, 4x CPU slowdown)              │
│     Looks only at the bottleneck sub-phase from step 2     │
├─────────────────────────────────────────────────────────────┤
│  4. Root Cause                                              │
│     Names the element, the cause, both evidence sources     │
├─────────────────────────────────────────────────────────────┤
│  5. Output                                                  │
│     Code fix  /  HTML report  /  Both                       │
└─────────────────────────────────────────────────────────────┘
```

## Skill Structure

Six peer skills: one orchestrator and five specialist skills. The orchestrator runs the full multi-step flow; the specialists can also be invoked directly.

```
cwv-superpowers/                        ← Repo root (git repo)
├── .claude-plugin/marketplace.json     ← Claude Code marketplace listing
├── .cursor-plugin/plugin.json          ← Cursor manifest
├── gemini-extension.json               ← Gemini CLI extension manifest
├── GEMINI.md                           ← Gemini auto-loaded context
├── .version-bump.json                  ← Single source of truth for version
├── scripts/bump-version.sh             ← Keeps all 10 version fields in sync
└── plugins/cwv-superpowers/
    ├── .claude-plugin/plugin.json      ← Claude Code plugin metadata
    ├── hooks/
    │   ├── hooks.json                  ← SessionStart hook config
    │   ├── hooks-cursor.json           ← Cursor hook config
    │   └── session-start               ← Inlines orchestrator SKILL.md into context
    └── skills/
        ├── cwv-superpower/             ← Orchestrator (Steps 0 to 5)  
        │   ├── SKILL.md
        │   └── templates/
        │       ├── report-rum.html     ← RUM-only report template
        │       └── report-full.html    ← Full report (filmstrip, waterfall)
        ├── diagnosing-lcp/SKILL.md     ← LCP diagnosis (phases + attribution)
        ├── diagnosing-inp/SKILL.md     ← INP diagnosis (phases + LOAF scripts)
        ├── diagnosing-cls/SKILL.md     ← CLS diagnosis (cause pattern matching)
        ├── tracing-with-chrome/SKILL.md ← Chrome tracing (per-phase investigation)
        └── setting-up-coredash/SKILL.md ← CoreDash MCP installation guide
```

**When each skill activates:**

- `cwv-superpower`: "find my biggest CWV issue", "audit this site", multi-metric analysis.
- `diagnosing-lcp` / `diagnosing-inp` / `diagnosing-cls`: the user names one specific metric.
- `tracing-with-chrome`: the user has a URL, a metric + suspected cause and wants a lab trace.
- `setting-up-coredash`: connecting CoreDash MCP from scratch.

## Example Output

**Root cause statement:**

> **Root cause:** The LCP image `div.hero-banner > img.product-main` on `/product/running-shoes-42` starts loading late: it has no preload hint and no `fetchpriority="high"`, so it waits behind scripts and stylesheets.
>
> **Evidence from real users (CoreDash):** LCP is 3,820 ms (poor) on mobile, p75. Load Delay is the bottleneck: its p75 is 1,980 ms, the highest of the four sub-phases. The image is not preloaded (`lcpprio`). LCP got 340 ms worse over 7 days.
>
> **Evidence from the lab trace (Chrome):** The waterfall shows 1,940 ms between the first byte of the HTML and the request for the hero image, which starts at low priority after the render-blocking scripts. There is no `<link rel="preload">` in `<head>`.

**Code fix:**

```html
<!-- Add to <head> -->
<link rel="preload" href="/images/hero.jpg" as="image" fetchpriority="high">

<!-- Change the img element -->
<img src="/images/hero.jpg" alt="Hero" fetchpriority="high">
```

## Updating

```bash
/plugin marketplace update cwv-superpowers
/plugin install cwv-superpowers@cwv-superpowers
```

Start a new Claude Code session after updating.

## Contributing

Issues and PRs welcome at [github.com/corewebvitals/cwv-superpowers](https://github.com/corewebvitals/cwv-superpowers).

### For maintainers

Versions across all 10 manifests (Claude Code, Cursor, Gemini CLI, plugin.json, and all 6 SKILL.md files) are kept in sync via one script:

```bash
./scripts/bump-version.sh --check      # show current versions + detect drift
./scripts/bump-version.sh --audit      # check + scan repo for stray version strings
./scripts/bump-version.sh 2.1.0        # bump every declared file to 2.1.0
```

The declared file list lives in `.version-bump.json`. To add a new version-bearing file, add its path + JSON field (or `"format": "yaml-frontmatter"` for SKILL.md frontmatter).

## License

MIT

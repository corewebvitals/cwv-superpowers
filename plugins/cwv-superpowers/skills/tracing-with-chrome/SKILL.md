---
name: tracing-with-chrome
description: Use when running a Chrome lab trace for a specific CWV bottleneck — investigating LCP/INP/CLS with browser tools after RUM has identified the target phase, element, and cause. Typically called by the cwv-superpower orchestrator at Step 3. Uses chrome-devtools-mcp (preferred) or claude-in-chrome (fallback), or the Chrome trace CoreDash keeps when neither is connected.
version: 2.3.1
allowed-tools: Read, Write, Edit, Glob, Grep
---

# Tracing with Chrome

## Invocation

Called by the `cwv-superpower` orchestrator at Step 3, or invoked directly when the user has a specific URL, metric, and suspected bottleneck to investigate.

**Inputs:**
- **Target URL** — the page to trace.
- **Metric** — LCP, INP, or CLS.
- **Bottleneck phase or cause pattern** — from the diagnosis skill (e.g., "LOADDELAY", "INPUTDELAY", "font swap on new visitors"). Drives what to look for.
- **Element selector** — from CoreDash attribution (if available).

Chrome investigates the specific bottleneck phase identified by RUM. Not all phases — just the one that matters. The trace also collects visual evidence for the report: network waterfall, page filmstrip, INP interaction timeline.

---

## Prerequisites

This skill needs a Chrome browser MCP. Two are supported:

- **chrome-devtools-mcp** (preferred — native trace primitives plus CPU/network throttling):
  ```
  claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
  ```
- **claude-in-chrome** (fallback — uses `claude --chrome`; JS-based timing, no native throttling).

If neither is available but CoreDash is connected, use **Path C** below. Without any of the three, the orchestrator skips this skill and reports RUM-only findings.

---

## Tool Routing

Pick ONE path at the start of the trace based on which Chrome MCP is connected. Do not switch mid-trace. Do not free-choose tools — use the named tool list for the chosen path.

- **Path A — chrome-devtools-mcp (preferred).** Probe: `performance_start_trace` exists. Native phase breakdowns, no PerformanceObserver scripts.
- **Path B — claude-in-chrome (fallback).** Probe: `javascript_tool` and `navigate` exist on MCP server `claude-in-chrome`. Same evidence shape; timing captured via PerformanceObserver scripts injected through `javascript_tool`. Print this warning at the start of the trace:

  ```
  ⚠️ Using claude-in-chrome fallback. For native phase breakdowns and CPU/network throttling, install chrome-devtools-mcp:
     claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
  ```

- **Path C — CoreDash's own Chrome trace.** No browser MCP, but CoreDash is connected: read the trace CoreDash keeps (see Path C under Evidence Capture). Structure and waterfall only: no filmstrip, no interaction.
- **None available.** Return early with `lab_unavailable: true`. The orchestrator handles the RUM-only fallback.

---

## Core Rules
Three non-negotiable rules:

1. **RUM found the issue — it IS there.** If Chrome shows fast timing on the dev machine, that's expected. The dev machine is faster than a median mobile user on a mid-range Android on a 3G connection. The trace shows the SEQUENCE and STRUCTURE of the problem, not the user's timing. Never conclude "the issue doesn't exist" based on lab results.

2. **Never say "I couldn't reproduce the issue."** The issue is confirmed by hundreds or thousands of real user sessions. Chrome is here to show WHY it happens, not IF it happens.

3. **Fuzzy element matching — two steps:**
   - Step 1: Try the exact CSS selector from CoreDash in the DOM.
   - Step 2: If not found, find the most likely element that matches what the selector describes — by position, role, and type. A selector like `section.hero > img.css-x7k2m3` means "the image inside the hero section." Find that image regardless of class names. Class names may be generated, minified, or changed between builds.

## Progress

Print these `↳` sub-status lines as you execute each action:
```
   ↳ Navigating to page...
   ↳ Capturing performance trace...
   ↳ Analyzing [waterfall/flamechart/filmstrip]...
```

## Trace Setup
- **Mobile analysis (default):** Device emulation (mobile viewport, e.g. Moto G Power), Network: Fast 3G throttling, CPU: 4x slowdown. These approximate a mid-range mobile device on a typical mobile network.
- **Desktop analysis:** No throttling, no CPU slowdown, standard viewport.
- **Recording:** Start recording before navigation. Navigate to target URL. For LCP/CLS: wait for page load to complete (load event + 2 seconds for late shifts). For INP: after page load, trigger the specific interaction identified by `inpel` attribution.

## LCP Trace Investigation

Guided by the bottleneck phase from the diagnosis module. Focus on the bottleneck — don't investigate all phases.

### If bottleneck is TTFB
1. In the Network panel, find the initial HTML document request
2. Measure time from navigation start to first byte received (the "Waiting for server response" bar)
3. Check for redirect entries in the timing breakdown — each 301/302 hop adds a full round trip
4. Note the server response time from the request timing waterfall
5. Compare: is the delay in DNS, connection, TLS, or server processing?

### If bottleneck is LOADDELAY
1. Find the LCP resource (image, font, or video) in the Network waterfall
2. Measure the gap between HTML first byte arrival and when the LCP resource request starts — this gap IS the load delay
3. Look at what fills that gap:
   - Are there render-blocking `<script>` tags in `<head>` delaying HTML parsing?
   - Is the resource referenced in CSS or loaded via JavaScript instead of directly in HTML `<img>` tags?
   - Are other lower-priority resources being fetched first?
4. Check the HTML source: is there a `<link rel="preload">` for this resource?
5. Check the LCP element: does it have `fetchpriority="high"`? Does it have `loading="lazy"` (harmful)?
6. If the resource is a CSS `background-image`, the preload scanner cannot discover it — this is the root cause

### If bottleneck is LOADTIME
1. Find the LCP resource in the Network panel — click it to see the timing breakdown
2. Note the download duration (Content Download time), not just total time
3. Check response headers:
   - File size (`Content-Length`) and transferred size (with compression)
   - Format (`Content-Type` — JPEG/PNG vs WebP/AVIF?)
   - CDN cache status (`x-cache`, `cf-cache-status`, `x-vercel-cache`, `age`)
   - Compression (`Content-Encoding: br` or `gzip`)
4. Look for network contention: are many other resources downloading simultaneously, competing for bandwidth?
5. Check the Protocol column — is the connection using HTTP/2 or HTTP/3?

### If bottleneck is RENDERDELAY
1. In the Performance panel, find the LCP paint event (marked in the Timings row)
2. Find when the LCP resource finished downloading in the Network section
3. Measure the gap between resource complete and LCP paint — this gap IS the render delay
4. In the flamechart, look for long tasks (yellow blocks > 50ms) between resource completion and paint:
   - Script evaluation of large JS bundles?
   - Style recalculation from large CSS files?
   - JavaScript toggling element visibility (`display`, `opacity`)?
5. Check if render-blocking stylesheets or scripts are still loading after the LCP resource finishes
6. For text LCP: check if font loading is causing the delay (FOIT)

## INP Trace Investigation

1. Wait for page to fully load (load event fires)
2. Start recording in the Performance panel (or mark the timeline)
3. Trigger the exact interaction identified by `inpel` — click the button, type in the input, tap the link
4. Stop recording after the visual update completes

Then investigate based on the bottleneck phase:

### If bottleneck is INPUTDELAY
1. In the flamechart, find the interaction event marker (the click/keypress event)
2. Look at main thread activity IMMEDIATELY BEFORE the event handler starts executing
3. Identify the long task(s) blocking the thread:
   - Which script is running? Match the filename against the `lurl` from CoreDash
   - Is it a timer callback (`setTimeout`/`setInterval`)? Script evaluation? Framework hydration?
4. Measure the time from the interaction marker to when the event handler actually starts
5. If the diagnosis module reported load state `loading`/`dom-interactive`, look specifically for script evaluation tasks (the page was still booting up when the user interacted)

### If bottleneck is PROCESSING
1. Find the event handler function(s) in the flamechart — they run immediately after the interaction event
2. Measure total handler execution time
3. Look inside the handler for:
   - Purple "Layout" bars = forced reflow / layout thrashing (DOM read after DOM write)
   - Long JavaScript execution blocks (heavy computation, large array operations)
   - Synchronous API calls or large `localStorage` operations
   - Framework re-render cycles (React reconciliation, Vue patching) — note how many components re-rendered
4. Identify the single function call that takes the most time within the handler

### If bottleneck is PRESENTATION
1. Look at rendering activity AFTER the event handler completes
2. Find "Recalculate Style", "Layout", and "Paint" blocks — measure their combined duration
3. Check DOM size: run `document.querySelectorAll('*').length` in the Console — values >1,500 are a concern
4. Look for non-composited animations triggered by the interaction (check Animations panel)
5. Check if `content-visibility: auto` on off-screen sections could reduce the layout scope

## CLS Trace Investigation

In the Performance panel, look for red "Layout Shift" markers in the Experience row. Click each to see which element moved and the shift score. Then investigate based on the cause pattern from the diagnosis module:

### For image/video without dimensions
1. Find the element in the DOM (Elements panel)
2. Confirm it has no `width` and `height` HTML attributes
3. Check for CSS `aspect-ratio` on the element or its container
4. Screenshot before the resource loads (space collapsed) and after (space expanded)

### For font swap (FOUT)
1. Find the web font file(s) in the Network waterfall
2. Note when the font finishes loading relative to First Contentful Paint
3. Watch for the text reflow moment — screenshot before (fallback font) and after (web font)
4. Compare the visual difference to gauge the metric mismatch between fonts

### For injected content
1. In the Performance timeline, find the DOM insertion event that causes the shift
2. Identify which script injected the content (trace the call stack)
3. Note the timing: how long after initial paint does the injection happen?
4. Screenshot before and after the injection to confirm what shifted

### For late-loading resource
1. Find the late-loading resource in the Network waterfall
2. Note its completion time relative to First Contentful Paint
3. Trace the cascade: when it loads, which elements shift and by how much?
4. Note whether the shift happens above or below the fold

### For CSS animation
1. Open the Animations panel and look for non-composited animations
2. In the Performance panel, look for repeated "Layout" recalculations during animation frames
3. Identify which CSS properties are being animated (look for `top`, `left`, `width`, `height`, `margin`, `padding`)

## Evidence Capture

Both paths feed the same downstream artifacts: a `waterfallData` array, filmstrip frames, INP timeline JSON. Report templates do not change between paths.

### Path A — chrome-devtools-mcp (preferred)

Tools used (verbatim, all from MCP server `chrome-devtools`): `new_page`, `navigate_page`, `emulate`, `performance_start_trace`, `performance_stop_trace`, `performance_analyze_insight`, `list_network_requests`, `get_network_request`, `take_snapshot`, `take_screenshot`, `click`, `fill`, `evaluate_script`, `wait_for`. `new_page` opens the page and gives its `pageId` (`list_pages` lists open pages); pass that `pageId` to the other calls (for `evaluate_script` it is optional). `click`, `fill` and an element `take_screenshot` take an element `uid` from the latest `take_snapshot`.

**Throttling (mobile):** Before tracing, call `emulate` with `cpuThrottlingRate: 4`, `networkConditions: "Fast 3G"` and a mobile `viewport` such as `"412x915x2.625,mobile,touch"`. For desktop, call `emulate` without throttling (omit both, or a rate of 1).

**Trace + phase breakdown:**
1. Call `navigate_page` with `type: "url"` and the target URL first: `performance_start_trace` does not navigate.
2. Call `performance_start_trace` with `{ reload: true, autoStop: true, ignoreCache: true }`. It reloads the page with throttling applied, records the trace and stops by itself. The response lists the trace's insights and the "Available insight sets" with their ids.
3. For drill-downs, call `performance_analyze_insight` with `insightSetId` (only an id from that list) and `insightName` (`LCPBreakdown`, `RenderBlocking`, `CLSCulprits`, `DocumentLatency`, etc.) — returns the phase share and contributing resources without manual math.

**Network waterfall (for SVG waterfall in report):**
1. Call `list_network_requests` to list the resources: one line per request, `reqid`, method, URL and status (`pageSize` and `pageIdx` page through a long list).
2. For a resource of interest, call `get_network_request` with its `reqid`: URL, status, request and response headers (`Content-Type`, `Content-Length`, `Content-Encoding`, cache headers), bodies and the redirect chain. These tools carry no timing.
3. For timing, call `evaluate_script` with the Resource Timing and Navigation Timing functions from Path B steps 3 and 4 (for example `function: "() => performance.getEntriesByType('resource').map(e => ({ ... }))"`). They give `{ name, start, dns, connect, tls, ttfb, download, size, isLcp }` per resource, the report's `waterfallData` shape. Identify the LCP resource from the trace insights and set `isLcp: true`. Keep only the top 15-20 by start time.

**Filmstrip:**
1. Call `take_screenshot` at four moments: immediately after navigation, at FCP, at LCP, and at load+2s. Use the trace's timing markers to know when, or `wait_for` (text on the page) between screenshots. Load the page for the filmstrip with `navigate_page`, separate from the trace run.
2. Encode each screenshot as a base64 data URI for the report template's filmstrip frames.

**INP interaction timeline:**
1. After page load, call `take_snapshot` and find the `uid` of the element the `inpel` selector describes. Then call `performance_start_trace` with `{ reload: false, autoStop: false }`. Both default to true: left out, the page reloads and the trace stops after about 5 seconds, before the interaction.
2. Trigger the interaction: `click` with that `uid`, or `fill` for input events. If the snapshot has no matching element, call `evaluate_script` with `function: "() => document.querySelector('SELECTOR').click()"`.
3. Call `performance_stop_trace`.
4. Call `performance_analyze_insight` with the relevant interaction insight to get input delay / processing / presentation breakdown. No manual `PerformanceObserver` needed.

**Element screenshot:** Call `take_screenshot` with the problem element's `uid`.

### Path B — claude-in-chrome (fallback)

Print the degradation warning at the start of the trace:
```
⚠️ Using claude-in-chrome fallback. For native phase breakdowns and CPU/network throttling, install chrome-devtools-mcp:
   claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
```

Tools used (verbatim, all from MCP server `claude-in-chrome`): `tabs_context_mcp`, `tabs_create_mcp`, `tabs_close_mcp`, `navigate`, `javascript_tool`, `computer`, `read_network_requests`, `read_console_messages`, `find`, `resize_window`.

**Step 0 — a tab of your own:** call `tabs_context_mcp` with `createIfEmpty: true` (or `tabs_create_mcp` for a new tab) and keep its `tabId`. Pass that `tabId` to every call below: `javascript_tool`, `computer`, `find`, `read_network_requests`, `read_console_messages`, `resize_window` and `navigate`. `javascript_tool` also takes `action: "javascript_exec"` and the code in `text`. When the trace is done, close the tab with `tabs_close_mcp`.

**Throttling note:** claude-in-chrome cannot throttle CPU or network. Only viewport sizing is available via `resize_window`. Lab timing on this path will be optimistic vs real users — interpret the trace for STRUCTURE (which resources, in which order, blocking what), not timing. RUM remains the source of truth for timing.

**Network waterfall (for SVG waterfall in report):**
1. Call `navigate` with the target URL.
2. Call `read_network_requests` to list the HTTP requests the page made.
3. Call `javascript_tool` with this script to get per-resource timing breakdown:
   ```js
   JSON.stringify(performance.getEntriesByType('resource').map(e => ({
     name: e.name.split('/').pop().split('?')[0] || e.name,
     start: Math.round(e.startTime),
     dns: Math.round(e.domainLookupEnd - e.domainLookupStart),
     connect: Math.round(e.connectEnd - e.connectStart),
     tls: Math.round(e.secureConnectionStart > 0 ? e.connectEnd - e.secureConnectionStart : 0),
     ttfb: Math.round(e.responseStart - e.requestStart),
     download: Math.round(e.responseEnd - e.responseStart),
     size: e.transferSize,
     isLcp: false
   })))
   ```
4. Also call `javascript_tool` for the document's navigation timing:
   ```js
   JSON.stringify((function(n) { return {
     name: 'document', start: 0,
     dns: Math.round(n.domainLookupEnd - n.domainLookupStart),
     connect: Math.round(n.connectEnd - n.connectStart),
     tls: Math.round(n.secureConnectionStart > 0 ? n.connectEnd - n.secureConnectionStart : 0),
     ttfb: Math.round(n.responseStart - n.requestStart),
     download: Math.round(n.responseEnd - n.responseStart),
     size: 0, isLcp: false
   }; })(performance.getEntriesByType('navigation')[0]))
   ```
5. Call `javascript_tool` for the LCP time and resource URL:
   ```js
   JSON.stringify(await new Promise(r => new PerformanceObserver(l => {
     var entries = l.getEntries(); var last = entries[entries.length - 1];
     r({ time: Math.round(last.startTime), url: last.url || '', element: last.element?.tagName });
   }).observe({ type: 'largest-contentful-paint', buffered: true })))
   ```
6. Set `isLcp: true` on the entry matching the LCP resource URL. Keep top 15-20 by start time.

**Filmstrip:**
1. Call `navigate` to the target URL.
2. Call `computer` with action `screenshot` immediately — captures the blank/loading state. Label "0.0s".
3. Call `javascript_tool` to wait for FCP and return its time:
   ```js
   await new Promise(r => new PerformanceObserver(l => r()).observe({ type: 'paint', buffered: true }));
   Math.round(performance.getEntriesByType('paint').find(e => e.name === 'first-contentful-paint')?.startTime || 0)
   ```
   Then call `computer` screenshot. Label with the FCP time.
4. Call `javascript_tool` to wait for LCP:
   ```js
   await new Promise(r => setTimeout(r, 3000));
   Math.round((await new Promise(r => new PerformanceObserver(l => {
     var e = l.getEntries(); r(e[e.length-1].startTime);
   }).observe({ type: 'largest-contentful-paint', buffered: true }))))
   ```
   Then `computer` screenshot. Label with the LCP time.
5. Wait 2 more seconds, take a final `computer` screenshot. Label "Loaded".
6. Encode each screenshot as a base64 data URI for the report template.

If timed screenshots are not possible (page loads too fast), capture at minimum ONE fully-loaded screenshot.

**INP interaction timeline:**
1. Before triggering, call `javascript_tool` to set up observers:
   ```js
   window.__cwvEvents = []; window.__cwvTasks = [];
   new PerformanceObserver(l => l.getEntries().forEach(e => window.__cwvEvents.push({
     name: e.name, start: Math.round(e.startTime),
     inputDelay: Math.round(e.processingStart - e.startTime),
     processing: Math.round(e.processingEnd - e.processingStart),
     presentation: Math.round(e.startTime + e.duration - e.processingEnd),
     duration: Math.round(e.duration)
   }))).observe({ type: 'event', buffered: true, durationThreshold: 16 });
   new PerformanceObserver(l => l.getEntries().forEach(e => window.__cwvTasks.push({
     start: Math.round(e.startTime), duration: Math.round(e.duration)
   }))).observe({ type: 'longtask', buffered: true });
   ```
2. Trigger the interaction. Use `find` with the `inpel` selector or descriptive text: it returns element references (`ref_1`, `ref_2`, ...), not coordinates. Click with `computer`, action `left_click` and that `ref`, or trigger it directly with `javascript_tool`: `document.querySelector('SELECTOR').click()`.
3. Wait 1 second, then call `javascript_tool` to collect:
   ```js
   JSON.stringify({ events: window.__cwvEvents, longTasks: window.__cwvTasks })
   ```
4. Use this data in the report's INP timeline section.

**Console messages:** Call `read_console_messages` to surface any web-vitals.js debug output, framework warnings, or errors during the trace.

**Element screenshot:** Scroll the element into view with `computer` action `scroll_to` and its `ref` from `find`, then take a `computer` action `screenshot`.

### Path C — CoreDash's Chrome trace (no browser MCP)

Tools used (verbatim, from the CoreDash MCP): `get_trace`, `start_trace`.

1. Call `get_trace` with `url` and `device` (`mobile` or `desktop`). It returns the Chrome trace CoreDash keeps for that URL: a real Chrome load with its metrics and waterfall. `run` is null when no trace is kept.
2. When none is kept, or the user wants a fresh one, ask first. `start_trace` with `url` and `device` (and `refresh: true` to replace a kept trace) counts against a daily maximum of 20 per site per UTC day; `left` in the answer says how many remain. Then read it with `get_trace`.
3. Map its waterfall onto the report's `waterfallData` shape (`{ name, start, dns, connect, tls, ttfb, download, size, isLcp }`). There is no filmstrip and no interaction timeline on this path: say so in the report.

## Output format

After completing the trace, print `✅ Confirmed: [one-sentence key finding from trace]`

```
Chrome trace findings:
- Path: [chrome-devtools-mcp / claude-in-chrome (fallback) / CoreDash trace]
- URL visited: [URL]
- Emulation: [mobile Fast 3G 4x CPU / desktop no throttling / fallback: viewport only / CoreDash trace: mobile or desktop]
- Bottleneck phase confirmed: [PHASE] — [what Chrome showed]
- Root cause evidence: [2-3 sentences describing what was seen]
- Key measurement: [specific timing or gap that proves the bottleneck]
- Evidence captured: [filmstrip screenshots: N frames, waterfall data: N resources, element screenshot]
```

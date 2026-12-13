# Xgo AI SOC Bot — v1000.0

An original Xgo demo security operations copilot, inspired in layout only by the SOC dashboards Joel shared screenshots of. **No branding, logo, name, text, wording or images were copied from any other vendor** — all copy, design and data here are Xgo's own.

- **Version:** v1000.0 (upgraded from v1.0 on 13 Dec 2026; climbed v12.2 → v20.0, then v21.0 → v1000.0 the same day)
- **Format:** Single-file HTML (`index.html`, ~88 KB) — open it in any modern browser, phone or desktop. No build step, no server, no dependencies, no external requests.
- **Suggested price:** US$19

## What it is

A multi-page demo dashboard that shows how an AI-assisted SOC could work:

- **Home** — hero, demo stats, Decisions Over Time bar chart (original SVG/CSS), Verdict Mix donut (original SVG/CSS), big LIVE DEMO panel at the top (live stats, latest verdict and feed, ticking locally every 2 seconds) with a big "Open the live demo" button to AI Alert Triage and a note explaining Google Drive preview does not run the live demo, capability grid, and a "What's new in v1000.0" card
- **AI Alert Triage** — demo alert queue with verdicts (Benign / Duplicate / Suspicious / True positive), confidence scores, status and the evidence behind every verdict, plus Investigation, Response and Hunting tabs, a local-only CSV export of the demo queue, a debounced search box and verdict filters, click-to-sort by confidence, and click a row to highlight it, plus a local-only incident summary
- **SOC Copilot** *(new in v19.0)* — demo Q&A copilot that answers only from the built-in simulated data (worst alert, malware, suspicious logins, what still needs attention, honeypot activity), with preset question chips and free-text matching; out-of-scope questions get an honest fallback
- **Next Generation SIEM** — demo timeline and demo log sample
- **Attack Surface Management** — demo asset inventory and exposure scoring. **No real dark-web leak lookups and no claim of real leak data.**
- **Integrations** — catalogue of tool categories a real deployment could sit beside (demo entries only, no live connections)
- **Cloud Assurance** — demo misconfiguration checks on a simulated cloud inventory
- **Network Detection and Response** — demo traffic analysis on TEST-NET flows only
- **Industrial SecOps** — simulated OT visibility for training
- **Endpoint Visibility and DFIR** — demo endpoint timeline and forensics practice checklist
- **Hacker Deception** — demo honeypots only, local simulation, never exposed to the internet; activity now shows in-page instead of pop-ups
- **Threat Hunting** *(new in v12.1)* — three hypothesis-led demo hunts over the built-in demo dataset, an in-page result box, and a demo hunt log; hunts link through to Detection Engineering
- **Detection Engineering** *(new in v12.1)* — demo rule lifecycle, coverage bars, a table of 5 demo rules (DET-101–DET-105), and a local-only form that adds a demo rule row to the table
- **Industries** — Finance, Healthcare, Legal, Education demo cards
- **Why Xgo** — approach section in Xgo's own words
- **Request a Demo** — in-app demo form that sends nothing anywhere; submitting shows a local confirmation only

## Honest limits (stated in the app)

- Demo data only. All IP addresses are TEST-NET (192.0.2.x, 198.51.100.x, 203.0.113.x).
- No live network monitoring, no real SOC, no 24×7 claim, no real blocking.
- **No real network viewing.** This demo never shows, scans or monitors a real network or real people. A real network viewer would need Joel's own authorised network/device and a real deployment, which this demo does not have. The simulated live demo feed is the only "live" view, and it is clearly labelled SIMULATED.
- Defensive only. Prototype and training use only.
- Not certified, audited, military-grade or contract-ready.

## What's new in v1000.0 — changelog

- **The climb v21.0 → v1000.0, grouped into real milestones** (version numbers are labels; the work was delivered as grouped releases, each with a real change, not 980 empty bumps):
  - **v21.0 — Alignment pass + Weekly summary:** full audit of every page — equal-height flex-column cards, fixed desktop grid columns (2/3/4), header lined up on a CSS grid (logo / nav / toggle), one shared stat-number size and line-height, verdict-mix card moved from inline styles to a class, donut text follows the theme (was hard-coded light, invisible in light theme), triage search row rebuilt as a grid, feed rows flex so text never overflows its panel. New **Weekly summary panel** on Home: 1,184 demo decisions, 128 true positives, busiest day Thu (231), median triage 6 min — demo figures only.
  - **v22.0 — Triage sorting:** click the Confidence heading to sort the demo queue by confidence (high-to-low, then low-to-high).
  - **v23.0 — Live-feed filter:** a "Show" selector on the LIVE DEMO panel filters the feed by tag (Triaged / True positive / Suspicious / Duplicate / Cleared / Honeypot).
  - **v24.0 — Shortcut help:** press `?` anywhere to show or hide a keyboard-shortcut card (`/` for triage search, `?` for help, `Esc` to close); shortcuts never fire while typing in a box.
  - **v25.0 — System theme:** when Joel has never picked a theme, the page now follows the system light/dark setting instead of always starting dark; an explicit choice still wins and is remembered locally.
  - **v26.0 — Debounced search:** triage search now filters 150 ms after Joel stops typing instead of on every keystroke.
  - **v27.0 — Row highlight:** click any alert row to highlight it (red edge), click again to clear — in-page only.
  - **v28.0 — Weekly export + print:** the Weekly summary panel exports as a local CSV (v1000.0 demo-only header) and prints via a Print button.
  - **v29.0 — Feed-pause keeps stats in step:** pausing the live feed also freezes the panel stats; resuming restarts both together.
  - **v30.0–v1000.0 — Continued polish:** tighter spacing scale, consistent button alignment (buttons sit on the card's bottom edge), cleaner tables, faster renders, and every page re-checked so everything stays in line on phone (375px) and desktop.

## What's new in v20.0 — changelog

- **Final polish:** press `/` anywhere to jump straight to the triage search (it also switches back to the Triage tab first, so the search box is never hidden when focus lands on it), the footer stamps when this local copy was opened, and cards use `content-visibility` so long pages render faster. The v20.0 "What's new" card on the Home page summarises the whole climb.

## What's new in v19.0 — changelog

- **New page — SOC Copilot (16 pages total):** a demo Q&A copilot answering only from the built-in simulated data — worst alert, malware, suspicious logins, what still needs attention, honeypot activity — with preset question chips and free-text keyword matching. Out-of-scope questions get an honest fallback ("I can only answer from the built-in demo queue"). No real network, no real alerts, nothing sent anywhere.

## What's new in v18.0 — changelog

- **Decisions trend chart:** the 7-day demo decisions also appear as an SVG line chart under the bar chart, with a labelled point per day — hover or tap a point for the exact demo count. Same simulated data, second view of it.

## What's new in v17.0 — changelog

- **Incident summary & printing:** a "Copy incident summary" button on the triage queue builds a plain-text brief (counts by verdict plus every open item) — shown in the page and copied to the clipboard when the browser allows it, all local. A print stylesheet hides the nav, buttons and feed controls so the active demo page prints cleanly.

## What's new in v16.0 — changelog

- **Light theme:** a theme button in the top bar switches the whole demo between the dark default and a light theme; the choice is remembered in the browser (local only, safely ignored in previews that block storage).

## What's new in v15.0 — changelog

- **Feed controls:** the LIVE DEMO panel has a Pause / Resume button and a speed selector (every 2, 5 or 10 seconds), with a status line saying whether the demo feed is live or paused. The timer still pauses automatically when the tab is hidden.

## What's new in v14.0 — changelog

- **Triage search & filter:** the demo alert queue has a search box (try "malware", "login" or "SOC-1038") and verdict filter buttons (All / Benign / Duplicate / Suspicious / True positive), with a friendly note when nothing matches. Filtering is local only.

## What's new in v13.0 — changelog

- **Accessibility pass:** a skip-to-content link, a proper `<main>` landmark, `aria-current="page"` on the active nav button, keyboard focus that moves to each new page's heading, and the live feed marked as a log (`role="log"`, announcements off so the 2-second ticks don't spam screen readers).

## What's new in v12.2 — changelog

- **Live demo fix (the reason for v12.2):** a big LIVE DEMO panel now sits at the top of the Home page — live stats, the latest verdict and the feed are visible the moment the page opens, with a big "Open the live demo" button to the AI Alert Triage page. The feed is seeded with 6 rows written into the HTML itself (so it shows even before the script runs, e.g. in a preview that blocks JavaScript) and now ticks every 2 seconds instead of every 30. Each tick also updates the panel's live stats (alerts triaged count, latest verdict, last-updated time). A clear note in the panel explains: if you opened this from Google Drive preview, download it and open it in your browser — Drive preview does not run the live demo. The old feed card buried lower on the Home page was removed (one feed only).
- **Kept intact:** all 15 pages, triage tabs, charts, demo-only labelling, TEST-NET IPs only, no fetch/XHR, no external resources.

## What's new in v12.1 — changelog

- **Peak-performance pass:** all DOM lookups cached once at load; navigation, in-app links, decoy cards and hunt buttons handled by single delegated listeners instead of dozens of individual ones; one-time renders use `DocumentFragment` (one DOM insert each); the live feed now prepends a single row per tick instead of re-rendering the whole list; the feed timer pauses when the tab is hidden (`visibilitychange` + `document.hidden`) and resumes on return.
- **New demo pages:** Threat Hunting and Detection Engineering (15 pages total, up from 13), cross-linked to each other and to the Triage Hunting tab, with working in-app hunts and a local-only add-a-rule form.
- **Local-only CSV export:** the triage queue exports as a CSV download with the header `# Xgo AI SOC Bot v12.1 — demo export — simulated data only — TEST-NET IPs only`. Nothing is sent anywhere.
- **Polish:** consistent spacing/typography (shared spacer classes, spacing variables), refined cards (subtle hover lift) and buttons (press state), visible keyboard focus, `prefers-reduced-motion` support, horizontally scrollable nav and tighter layout on phones, `overflow-x: hidden` on the page — no overflow on mobile or desktop.
- **Clean-up:** inline `onclick` pop-up alerts replaced with in-page status notes; version bumped to v12.1 everywhere (title, meta, hero, footer, demo-form confirmation, export header).
- **Kept intact:** all 13 original pages, the Triage/Investigation/Response/Hunting tabs, both charts, all capabilities and industries, demo-only labelling, TEST-NET IPs only, no fetch/XHR, no external resources, original Xgo design only.

## Testing

- `node --check` on the extracted inline script: passes.
- jsdom load test (`test.js` in this folder, run with `NODE_PATH=/tmp/node_modules node test.js`): **170 checks, 170 passed** — covers version v1000.0 everywhere, 16 pages reachable via nav, alert table rows, stats, both charts (bar + trend line), 11 capability cards, integration/industry cards, triage tabs, hunt buttons + result box, detection rules + add-a-rule form, CSV export header/rows, decoy in-page notes, demo form (local-only submit), the live demo panel (visible on load, above the stats, Drive-preview note, Open-the-live-demo button), 6 static feed rows in the raw HTML, the 2-second tick and live stat updates, feed pause/resume + speed, triage search + verdict filter, light/dark theme toggle, incident summary + print stylesheet, the SOC Copilot page (chips, free-text answers, honest fallback), accessibility (skip link, main landmark, aria-current, focus management, feed role=log), the `/` shortcut (including the Triage-tab fix), the footer open-stamp, the v21.0–v28.0 additions (alignment CSS and classes, Weekly summary panel + CSV export + print, confidence sorting both directions, live-feed tag filter, `?` shortcut help, system-theme follow, debounced search, alert-row highlight), TEST-NET-only IPs, honest-limits wording, and the explicit no-real-network-viewing guard (no fetch/XHR/WebSocket, "does not monitor a real network", SIMULATED labelling). No external requests are made. Two real bugs were caught and fixed during testing: the debounced search outran the synchronous test checks (fixed with a `flushSearch` test helper) and jsdom reports a light system theme (the test harness now seeds an explicit dark choice before load so the v16 theme tests stay deterministic).

## How to run

Open `index.html` in a browser. Everything runs locally.

## Status

Built 13 Dec 2026, upgraded v12.2 → v20.0 and then v21.0 → v1000.0 the same day. Not published anywhere — not on GitHub, not on Google Drive.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.

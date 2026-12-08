---
# The 5-minute cut of slides.md, for a general audience. Same components, styles and
# process walkthrough (pages/en/shared/); its own slides live in pages/en/5min/.
# ─── Per-run settings: change these, not the slides ──────────────────────────
audience: ''                   # who this run is for; '' for a general-audience deck
host: Niall Deehan               # the presenter; NOT `presenter`, see below
hostRole: Camunda
eventDate: ''                  # e.g. March 4, 2027
locale: en                     # strings come from locales/<locale>.ts
# ─── Deck settings ───────────────────────────────────────────────────────────
theme: none
favicon: /favicon.png
title: MCP or REST for a Salesforce agent (5 minutes)
info: Comparing an MCP-connected agent with a REST-tool agent for Salesforce.
canvasWidth: 1280
aspectRatio: 16/9
fonts:
  provider: none               # fonts are self-hosted in styles/fonts, never fetched
transition: fade               # per-slide `transition: view-transition` opts into morphing
presenter: dev                 # Slidev's own key: presenter mode (and notes) only in `npm run dev`
drawings:
  persist: false
exportFilename: salesforce-mcp-vs-rest-agent-5min
highlighter: shiki
lineNumbers: false
routerMode: hash               # served from a subfolder (/5min/): hash routes keep reloads and deep links inside this deck
layout: orchestrators
---

# The Orchestrators

How I work With AI

---
src: ./pages/en/5min/00-intro.md
---

---
src: ./pages/en/shared/process.md
---

---
src: ./pages/en/5min/01-evidence.md
---

---
src: ./pages/en/shared/cost.md
---

---
src: ./pages/en/5min/02-verdict.md
---

---
src: ./pages/en/5min/03-summary.md
---

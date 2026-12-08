---
# ─── Per-run settings: change these, not the slides ──────────────────────────
audience: ''                   # who this run is for; '' for a general-audience deck
host: Niall Deehan               # the presenter; NOT `presenter`, see below
hostRole: Camunda
eventDate: ''                  # e.g. March 4, 2027
locale: en                     # strings come from locales/<locale>.ts
# ─── Deck settings ───────────────────────────────────────────────────────────
theme: none
favicon: /favicon.png
title: MCP or REST for a Salesforce agent
info: Comparing an MCP-connected agent with a REST-tool agent for Salesforce.
canvasWidth: 1280
aspectRatio: 16/9
fonts:
  provider: none               # fonts are self-hosted in styles/fonts, never fetched
transition: fade               # per-slide `transition: view-transition` opts into morphing
presenter: dev                 # Slidev's own key: presenter mode (and notes) only in `npm run dev`
drawings:
  persist: false
exportFilename: salesforce-mcp-vs-rest-agent
highlighter: shiki
lineNumbers: false
layout: cover
---

# MCP or REST?

Two ways to connect an AI agent to Salesforce, compared on design, go-live and maintenance.

---
src: ./pages/en/15min/00-intro.md
---

---
src: ./pages/en/shared/process.md
---

---
src: ./pages/en/15min/01-evidence.md
---

---
src: ./pages/en/15min/02-criteria.md
---

---
src: ./pages/en/shared/cost.md
---

---
src: ./pages/en/15min/03-conclusion.md
---

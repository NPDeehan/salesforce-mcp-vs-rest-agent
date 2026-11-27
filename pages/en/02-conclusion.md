---
eyebrow: Scorecard
---

# Neither approach wins every round

<div class="grid-2" style="margin-top:20px; gap:14px 28px">
  <div v-click class="row"><span class="crit">Design time</span><span class="win">MCP</span></div>
  <div v-click class="row"><span class="crit">Time to prototype</span><span class="win">MCP</span></div>
  <div v-click class="row"><span class="crit">Time to production</span><span class="win both">Close</span></div>
  <div v-click class="row"><span class="crit">Maintenance effort</span><span class="win">MCP</span></div>
  <div v-click class="row"><span class="crit">Control and predictability</span><span class="win rest">REST</span></div>
  <div v-click class="row"><span class="crit">Least-privilege scoping</span><span class="win rest">REST</span></div>
  <div v-click class="row full"><span class="crit">Control over what the model reads</span><span class="win rest">REST</span></div>
</div>

<p v-click class="subtitle" style="margin-top:34px">
MCP wins on effort. REST wins on control. The real choice is which one your
agent’s riskiest actions can afford.
</p>

<style>
.row { display:flex; justify-content:space-between; align-items:baseline; background:var(--c-sand); padding:14px 20px; border-left:4px solid var(--c-purple); }
.crit { font-size:20px; }
.win { font-weight:600; font-size:20px; color:var(--c-purple); }
.win.rest { color:var(--c-orange); }
.win.both { color:var(--text-muted); }
.row:has(.rest) { border-left-color:var(--c-orange); }
.row:has(.both) { border-left-color:var(--c-warm-light-gray); }
/* the row the cost slide just argued: full width so it reads as the closing line, not a stray cell */
.row.full { grid-column: 1 / -1; }
</style>

<!--
This scorecard is a judgement from one model and general experience, not a
benchmark. Say so. The last two rows are the ones that matter for write access.
-->

---
layout: statement
eyebrow: Recommendation
---

# <TextReveal text="Start with MCP. Harden with REST where it matters." emphasis="Harden with REST" />

<p class="lead" style="margin-top:26px">
Use MCP to get a working agent quickly. Move the actions you cannot afford to get wrong onto explicit REST tools.
</p>

---
eyebrow: Recommendation
---

# A hybrid path, in four stages

<div style="margin-top:30px">
  <StepRow :steps="[
    { title: 'Prototype on MCP', text: 'One connection, broad coverage, a working agent fast', icon: 'first-agent' },
    { title: 'Watch real use', text: 'See which tools the agent actually calls, and where it stumbles', icon: 'observability-visibility' },
    { title: 'Promote the critical paths', text: 'Rebuild writes and high-volume calls as REST tools you control', icon: 'guardrails-policy-enforcement' },
    { title: 'Keep MCP for the long tail', text: 'Reads and rare queries stay cheap to own', icon: 'mcp-model-context-protocol' },
  ]" />
</div>

<!--
The agent boundary in BPMN makes this easy: both kinds of tool live inside the
same ad-hoc sub-process, so promoting a tool is a change to the model, not a
rewrite.
-->

---
layout: end
---

# Thank you

MCP or REST: use the first to learn, and the second to control.

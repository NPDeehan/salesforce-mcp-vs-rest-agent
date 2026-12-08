---
layout: section
number: 1
eyebrow: The comparison
icon: scale
---

# Design, go-live, maintenance

Three questions that decide which approach pays off.

---
eyebrow: Design time
---

# MCP designs less. REST designs exactly.

<Compare
  :left="{ name: 'MCP', tag: 'Server-defined tools', pros: [
    'One connector replaces a tool per endpoint',
    'Tools and schema are discovered, not authored',
    'Broad coverage from the first run',
  ], cons: [
    'Tool descriptions are the vendor’s, not tuned to your case',
    'A long tool list costs context and tool-choice accuracy',
  ] }"
  :right="{ name: 'REST', tag: 'Tool per endpoint', pros: [
    'Each tool fits the job: narrow inputs, tuned descriptions',
    'You decide what the agent can see and do',
    'Responses can be shaped before the model reads them',
  ], cons: [
    'Every endpoint needs auth, mapping, errors and a description',
    'Even schema discovery becomes a tool you build',
  ] }"
  verdict="Edge: MCP"
  verdictText="Far less to design, as long as the vendor’s tools are close enough to your use case."
  evidence="six REST write tools were designed, mapped and tested. One was never called at all; the other five were used seven times between them." />

<!--
Use the model: eleven tool tasks on one side, one client on the other. REST wins
on fit and precision; MCP wins on how much you have to decide up front.
-->

---
eyebrow: Time to go live
---

# MCP demos sooner. Production evens out.

<Compare
  :left="{ name: 'MCP', tag: 'Connect and point', pros: [
    'A first working agent is a connection, not a build',
    'Fast to prototype, and easy to widen the scope later',
  ], cons: [
    'Security must approve a newer surface and its tool list',
    'Tool selection across a wide surface needs more testing',
    'Hosted server availability and maturity vary by vendor',
  ] }"
  :right="{ name: 'REST', tag: 'Build and test', pros: [
    'Mature APIs, familiar auth, a well-trodden approval path',
    'Each tool is testable on its own before the agent sees it',
  ], cons: [
    'Slower start: the tools exist only once you have built them',
    'Every new use case waits for a new tool',
  ] }"
  verdict="Edge: MCP to a prototype"
  verdictText="REST narrows the gap in production, where approval and testing dominate the schedule."
  evidence="seven of day one’s nine runs hit an incident — OAuth, a missing secret, an MCP client that would not start. None of them was the model." />

<!--
Be careful here: speed to demo and speed to production are different races.
MCP wins the first clearly. In regulated environments, security review can
erase that lead, so it depends on how your organisation treats MCP servers.
-->

---
eyebrow: Maintenance
---

# MCP is lighter. REST is more controllable.

<Compare
  :left="{ name: 'MCP', tag: 'Vendor evolves it', pros: [
    'Vendor changes flow through without editing your model',
    'A small model: three elements, not fifteen',
  ], cons: [
    'The tool surface can shift without a deploy of yours',
    'Pinning and versioning are less explicit',
    'Failures are harder to trace through an opaque server',
  ] }"
  :right="{ name: 'REST', tag: 'You evolve it', pros: [
    'Everything is explicit, reviewable and versioned in the model',
    'A failure points at one named tool',
  ], cons: [
    'API upgrades, new fields and new objects are your work',
    'The model grows with every capability',
  ] }"
  verdict="It depends"
  verdictText="MCP wins on effort; REST wins on predictability and change control."
  evidence="the MCP client failed three times, all at start-up, all on day one. Connector calls returned Bad Request in six separate versions, spread across all six days." />

<!--
This is the honest "it depends". Ask the room which kind of maintenance cost
hurts more: effort, or a surprise.
-->

---
eyebrow: What broke
---

# Fourteen incidents, none from the model

<div class="grid-3 stagger" style="margin-top:26px">
  <div v-click class="card">
    <div class="stat" style="font-size:52px">7</div>
    <h3>Connector calls</h3>
    <p>An OAuth response with no token, a Not Found, and Bad Request five times over.</p>
  </div>
  <div v-click class="card">
    <div class="stat" style="font-size:52px">3</div>
    <h3>MCP client start-up</h3>
    <p>Twice it could not list the server’s tools. Once a secret was missing.</p>
  </div>
  <div v-click class="card">
    <div class="stat" style="font-size:52px">4</div>
    <h3>The orchestration</h3>
    <p>An expression, a missing form, a gateway with no path — and one guardrail.</p>
  </div>
</div>

<div v-click class="anecdote">
  <BrandIcon name="guardrails-policy-enforcement" :size="34" />
  <p>
    <strong>“Which opportunities are assigned to me?”</strong> — eighteen tool calls and
    946k input tokens later, the agent hit the ten-model-call limit and stopped.
    That incident is the guardrail doing exactly its job.
  </p>
</div>

<style>
.anecdote { display:flex; gap:16px; align-items:flex-start; margin-top:26px; padding:14px 20px; border-left:4px solid var(--c-orange); background:var(--c-sand); }
.anecdote p { font-size:19px; line-height:1.4; margin:0; }
</style>

<!--
The point that lands for an architect audience: every one of these was visible
and resolvable in Operate, not a silent agent failure. The failure mode that
should scare you is the one you cannot see, and neither approach produced one.
-->

---
eyebrow: What it costs
---

# The better it got, the more it read

<p class="small muted" style="margin-top:-4px">Tool calls in the average run, by day — MCP and REST runs combined</p>

<GrowthBars :rows="[
  { date: 'Fri 13 Nov', ask: 'Tell me about the Big Thing opportunity', value: 1.2 },
  { date: 'Mon 16 Nov', ask: 'Find Big Thing — I need to update the stage', value: 4.5 },
  { date: 'Tue 17 Nov', ask: 'Tell me all you can about my opportunities', value: 7.9 },
  { date: 'Wed 18 Nov', ask: 'Run a hygiene check on everything closing in Q4', value: 13.6 },
  { date: 'Thu 19 Nov', ask: 'What should I do to improve this deal?', value: 17.0 },
]" />

<p class="subtitle" v-click style="margin-top:18px">
Every tool call returns a result that joins the context — and is re-read on every
model call after it. One Q4 run read 1.32M input tokens.
</p>

<p class="xs muted" v-click style="margin-top:12px">
Both agents, blended — the export does not record which path a run took, and day five
is a single run. The cost curve is shared. What differs is who holds the lever when it
gets steep: with REST you wrote the mapping, so you can trim what comes back.
</p>

<!--
Walk the bars with the quotes, not the numbers: the agent did not get more
expensive because it got worse, it got more expensive because we kept asking it
for more. Day one was one lookup. Day four was a portfolio audit.

Then the mechanism, which is the bit people miss: an agent run is a loop, and
every model call re-sends the whole conversation so far — system prompt, tool
definitions, and every tool result returned up to that point. So tool calls do not
just cost a round trip each, they permanently inflate every call after them.
Across the week: 7.54M input tokens against 105.8k out, 71 read for every 1
written.

This is the slide that earns REST its place in the conclusion. "Responses can be
shaped before the model reads them" sounded like a nicety two slides ago; here it
is a cost control.

EXPECT THIS QUESTION: "are those MCP or REST tool calls?" Answer: both, blended.
The export has no branch variable per run, so nothing in this data separates them
— the only split that exists anywhere is the week's total, 124 MCP calls against
roughly 103 REST ones. Do not let anyone leave thinking this slide measured MCP
as the more expensive path. It did not, and it cannot.

What the slide does show is that the curve is real and steep, and it applies
whichever path you pick. The MCP/REST consequence is architectural, not measured:
with REST we wrote the response mapping, so we choose which Salesforce fields
reach the model; with MCP the server returns what it returns. That is a genuine
difference in who controls payload size — but these runs do not prove MCP's
payloads were bigger, only that the decision is not ours.

If pressed for the per-path numbers, say they would need a fresh run of the
experiment with the branch recorded per instance — an honest "we did not capture
that", not a number you reach for on stage.
-->

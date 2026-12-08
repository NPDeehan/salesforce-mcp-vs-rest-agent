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

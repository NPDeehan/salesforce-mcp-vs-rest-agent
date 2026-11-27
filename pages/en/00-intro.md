---
layout: statement
eyebrow: The question
---

# <TextReveal text="One agent, one goal. Two ways to hand it Salesforce." emphasis="Two ways" />

<p class="lead" style="margin-top:26px">
Give the agent an MCP server, or give it a REST tool for every endpoint it needs?
</p>

<!--
Frame the question: both approaches work. The decision is about design effort,
time to production and who carries the maintenance afterwards.
-->

---
eyebrow: What we built
---

# We built the same agent both ways

<DiagramTour diagram="sf-opp-agent" height="400px" :steps="[
  { title: 'One request, two agents', text: 'A Salesforce opportunity assistant, built twice over. The same question goes to an MCP agent or a REST agent.' },
  { view: ['StartEvent_1', 'Activity_1fejsts', 'Gateway_1cv2i9q'], focus: ['Gateway_1cv2i9q'], tone: 'orange', icon: 'dynamic-rerouting', title: 'One gateway decides', text: 'Identify the user, then pick a tool belt. Same model, same instructions, same prompt either way.' },
  { view: ['Activity_0ejnlwk'], focus: ['Activity_1y12ety'], badges: { Activity_1y12ety: 'One client, every tool' }, icon: 'mcp-model-context-protocol', title: 'MCP: one connection', text: 'A single remote client. The server decides which tools exist and the agent discovers them at start-up.' },
  { view: ['Activity_1xph0ai', 'Activity_1dg54cw', 'Activity_1lsd4ra', 'Activity_05076zr', 'Activity_1eakmhg'], focus: ['Activity_1xph0ai', 'Activity_1dg54cw', 'Activity_1lsd4ra'], tone: 'orange', icon: 'systems-applications', title: 'REST: three ways to search', text: 'Find by owner, find by stage — and a whole tool whose only job is to read the object’s own field list.' },
  { view: ['Activity_1j214dj', 'Activity_1jxrhvz', 'Activity_166up0j', 'Activity_1qqvti7', 'Activity_1yg936j', 'Activity_05cuqlv'], focus: ['Activity_1j214dj', 'Activity_1jxrhvz', 'Activity_166up0j', 'Activity_1qqvti7', 'Activity_1yg936j', 'Activity_05cuqlv'], tone: 'orange', icon: 'guardrails-policy-enforcement', title: 'REST: six ways to write', text: 'Update the opportunity, log a call or an email, add a task, a note or a meeting. Six tools, each designed by hand.' },
  { view: ['Activity_1d06af0', 'Activity_0m5c2rm'], focus: ['Activity_1d06af0', 'Activity_0m5c2rm'], tone: 'orange', icon: 'audit-trail', title: 'The two that did the work', text: 'Tasks, events and meetings for an opportunity. 52 of the 103 REST calls in six days went through these two.' },
  { view: ['Activity_0aj6og4', 'Activity_1moysth', 'Activity_1y12ety', 'Activity_1r0mxs9'], focus: ['Activity_0aj6og4', 'Activity_1moysth'], tone: 'green', icon: 'process-bpmn', title: 'Shared: the date and the rules', text: 'Both agents open with the same two scripts. Here they are inside the MCP agent.' },
  { view: ['Activity_05076zr', 'Activity_1eakmhg', 'Activity_1ry0qk0'], focus: ['Activity_05076zr', 'Activity_1eakmhg'], tone: 'green', icon: 'process-bpmn', title: 'And the same two in REST', text: 'Identical scripts, identical hygiene rules. All that differs between the agents is how Salesforce is reached.' },
]" />

<!--
The model is the evidence for everything that follows. Click through slowly:
the MCP agent has three elements, the REST agent has fifteen.
-->

---
eyebrow: The evidence
---

# This is not a thought experiment

<div class="grid-3" style="margin-top:40px">
  <div>
    <Counter :to="36" label="runs against a Salesforce sandbox, 13–19 November" />
  </div>
  <div>
    <Counter :to="33" label="versions deployed in six days, 29 of them with a real run" :at="1" />
  </div>
  <div>
    <Counter :to="17" label="tool calls in the average run by day five, up from 1.2 on day one" :at="2" />
  </div>
</div>

<p class="subtitle" v-click style="margin-top:34px">
It went from “tell me about this opportunity” to a Q4 data-hygiene audit in a week.
</p>

<p class="small muted" v-click style="margin-top:14px">
Both sides were genuinely exercised: 124 calls to the MCP client against 103 to the
REST tools. That is what makes the rest of this a fair comparison.
</p>

<!--
Ground the whole comparison here. 245 tool calls, 134 model calls, 7.5M input
tokens. The agent's ambition grew 14x in tool calls per run across five days,
and that growth is what makes the MCP-vs-REST trade-off bite.
-->

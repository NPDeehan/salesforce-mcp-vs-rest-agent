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

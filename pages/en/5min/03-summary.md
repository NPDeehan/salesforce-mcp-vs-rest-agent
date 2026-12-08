---
eyebrow: In summary
---

# <TextReveal text="Start with MCP. Harden with REST where it matters." emphasis="Harden with REST" />

<div style="margin-top:34px">
  <StepRow :steps="[
    { title: 'Prototype on MCP', text: 'One connection, broad coverage, a working agent fast', icon: 'first-agent' },
    { title: 'Watch real use', text: 'See which tools the agent actually calls, and where it stumbles', icon: 'observability-visibility' },
    { title: 'Promote the critical paths', text: 'Rebuild writes and high-volume calls as REST tools you control', icon: 'guardrails-policy-enforcement' },
    { title: 'Keep MCP for the long tail', text: 'Reads and rare queries stay cheap to own', icon: 'mcp-model-context-protocol' },
  ]" />
</div>

<p v-click="4" class="lead" style="margin-top:30px; max-width:none">
MCP or REST: use the first to learn, and the second to control.
</p>

<!--
Forty-five seconds, then questions. Both kinds of tool sit inside the same agent
step in the process, so moving a tool from MCP to REST is a change to the model,
not a rewrite.
-->

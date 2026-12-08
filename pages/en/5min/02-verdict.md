---
eyebrow: Winners and losers
---

# MCP wins on effort. REST wins on control.

<div class="verdict-cols">
  <div v-click class="vcol mcp">
    <div class="vhead"><span class="vname">MCP wins</span><span class="vtag">Less to build and own</span></div>
    <div class="vrow">
      <div class="vcrit">Design effort</div>
      <div class="vwhy">One connection instead of 11 hand-built tools.</div>
      <div class="vproof">One of the six write tools we built was never called.</div>
    </div>
    <div class="vrow">
      <div class="vcrit">First working demo</div>
      <div class="vwhy">A working agent is a connection, not a build.</div>
    </div>
    <div class="vrow">
      <div class="vcrit">Upkeep</div>
      <div class="vwhy">Vendor updates arrive without changing your process.</div>
      <div class="vproof">3 elements in the process, against 15 for REST.</div>
    </div>
  </div>
  <div v-click class="vcol rest">
    <div class="vhead"><span class="vname">REST wins</span><span class="vtag">You decide what happens</span></div>
    <div class="vrow">
      <div class="vcrit">Predictability</div>
      <div class="vwhy">Every tool is explicit, versioned and tested on its own.</div>
      <div class="vproof">When something fails, it points at one named tool.</div>
    </div>
    <div class="vrow">
      <div class="vcrit">Least privilege</div>
      <div class="vwhy">The agent can do what you built, and nothing more.</div>
    </div>
    <div class="vrow">
      <div class="vcrit">What the model reads</div>
      <div class="vwhy">You trim each response, which keeps cost in check.</div>
      <div class="vproof">One Q4 audit run read 1.32M input tokens.</div>
    </div>
  </div>
</div>

<div v-click class="vfoot">
  <div><span class="vlabel">Even</span> Time to production: approval and testing take about as long either way.</div>
  <div><span class="vlabel">And</span> 14 incidents in the week, none of them caused by the model.</div>
</div>

<style>
.verdict-cols { display:grid; grid-template-columns:1fr 1fr; gap:28px; margin-top:6px; }
.vcol { background:var(--c-sand); padding:14px 22px 6px; border-top:4px solid var(--c-purple); }
.vcol.rest { border-top-color:var(--c-orange); }
.vhead { display:flex; align-items:baseline; gap:12px; margin-bottom:6px; }
.vname { font-family:var(--font-display); font-size:30px; line-height:1.1; }
.vtag { font-size:14px; letter-spacing:.06em; text-transform:uppercase; color:var(--text-muted); font-weight:500; }
.vrow { padding:9px 0; border-top:1px solid var(--c-warm-light-gray); }
.vcrit { font-weight:600; font-size:17px; color:var(--c-purple-700); }
.vcol.rest .vcrit { color:var(--c-orange-700); }
.vwhy { font-size:17px; line-height:1.3; }
.vproof { font-size:15px; line-height:1.3; color:var(--text-muted); margin-top:2px; }
.vproof::before { content:'In our runs: '; font-weight:500; color:var(--c-orange); }
.vfoot { margin-top:14px; padding:8px 18px; border-left:4px solid var(--c-black); display:flex; flex-direction:column; gap:4px; font-size:17px; }
.vlabel { font-weight:600; display:inline-block; min-width:52px; }
</style>

<!--
Ninety seconds. This replaces the three pro/con slides and the scorecard from the
15-minute version.

Click 1, MCP: less to design (one client against eleven REST tool tasks), fastest
to a demo, and the vendor carries the upkeep.

Click 2, REST: control. You know exactly what the agent can do, a failure points at
one tool, and you decide what comes back to the model. That last one is a cost
lever: tool calls per run grew from 1.2 to 17 across the week, and every result is
re-read on every model call after it.

If asked "was MCP the expensive one?": the cost data blends both agents (the export
did not record which path a run took). The point is who controls the payload, not
that MCP measured higher.

Click 3: time to production is close, because security approval and testing
dominate. And the fourteen incidents were connectors, start-up and orchestration
mistakes, all visible in the process; none was the model.
-->

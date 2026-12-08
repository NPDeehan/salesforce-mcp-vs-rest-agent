---
layout: cover
---

# MCP or REST?

One AI agent, one goal: two ways to connect it to Salesforce.

<!--
Ten seconds. Both approaches work; the question is what each one costs you to
design, run and keep running.
-->

---
eyebrow: The basics
---

# Two ways to give an agent its tools

<p class="subtitle">An AI agent can only act on Salesforce through tools: the calls it is allowed to make.</p>

<div class="basics">
  <div v-click class="side rest">
    <div class="top">
      <BrandIcon name="systems-applications" :size="44" />
      <div>
        <div class="name">REST</div>
        <div class="tag">A tool for every job</div>
      </div>
    </div>
    <p>Salesforce’s standard web API. You choose each action the agent needs (find a deal, log a call, move a stage) and build a tool for it: the connection, the inputs, the errors and a description the model reads.</p>
    <div class="who">You build it. You control it.</div>
  </div>
  <div v-click class="side mcp">
    <div class="top">
      <BrandIcon name="mcp-model-context-protocol" :size="44" />
      <div>
        <div class="name">MCP</div>
        <div class="tag">One plug, many tools</div>
      </div>
    </div>
    <p>The Model Context Protocol, an open standard for connecting AI to other systems. Salesforce provides an MCP server: the agent connects once, asks what it can do and gets the vendor’s list of tools.</p>
    <div class="who">The vendor builds it. You plug it in.</div>
  </div>
</div>

<p v-click class="analogy">REST is a set of keys you cut yourself. MCP is a master key someone else maintains.</p>

<style>
.basics { display:grid; grid-template-columns:1fr 1fr; gap:28px; margin-top:4px; }
.basics .side { background:var(--c-sand); padding:20px 24px 18px; border-top:4px solid var(--c-orange); display:flex; flex-direction:column; }
.basics .side.mcp { border-top-color:var(--c-purple); }
.basics .top { display:flex; gap:14px; align-items:center; margin-bottom:12px; }
.basics .name { font-family:var(--font-display); font-size:32px; line-height:1.05; }
.basics .tag { font-size:14px; letter-spacing:.06em; text-transform:uppercase; color:var(--text-muted); font-weight:500; }
.basics p { font-size:18px; line-height:1.4; margin:0 0 14px; flex:1; }
.basics .who { font-weight:500; font-size:18px; }
.analogy { margin-top:22px; font-size:22px; border-left:4px solid var(--c-black); padding:6px 18px; max-width:none; }
</style>

<!--
This is the slide the general audience needs. Keep it to 45 seconds.

REST: the classic way systems talk to each other. Each tool is something we
design: what it asks for, what it returns, what the model is told about it.

MCP: newer, built for AI. The vendor runs the server and decides what tools
exist; the agent discovers them when it starts.

The key analogy sets up the verdict: cutting your own keys is work, but you know
exactly which doors they open.
-->

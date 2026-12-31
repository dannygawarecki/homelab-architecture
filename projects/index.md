---
title: Projects
eyebrow: Side Projects
description: Three accessibility tools for one reader, an operator written by hand, and a multi-month arc of AI work converging on a single question — what does it take to build an AI collaborator you can actually trust?
permalink: /projects/
---

The homelab is the substrate. What runs on it falls into three groups.

**[big-ads](big-ads/)**, **[big-recipes](big-recipes/)** and **[big-weather](big-weather/)** are a family: three accessibility tools for the same person, sharing one style and one set of keys, with no AI in any of them. That was the right call all three times.

**[kubeslo-operator](kubeslo-operator/)** is the newest, and the earliest: a Kubernetes operator, written by hand in Go, that judges every change against its SLO. The groundwork is running; the operator is next.

The rest are chapters of one story. I kept building AI tools to scratch specific itches — a way to give an assistant *current* knowledge, a way to give it *safe* access to my systems, a way to make it a genuine *collaborator* — before I understood they were three faces of a single problem: **what does it take to build an AI collaborator you can actually trust?** Cortexa is where that question finally has a name, and it's the successor the earlier attempts folded into. **[Worth Keeping](worth-keeping/)** is a second route to the same answer, from the opposite end, and like Cortexa it's unfinished.

<div class="proj-group" markdown="0">
  <div class="proj-group-head">
    <p class="eyebrow">The big- family</p>
    <span class="proj-group-meta">3 tools · one reader · one house style</span>
  </div>
  <div class="cards">
    <a class="card proj-card" href="big-ads/">
      <div class="proj-top"><span class="card-tag">Accessibility</span><span class="status status-live">Shipped · in daily use</span></div>
      <h3>big-ads</h3>
      <p>A grocery flyer viewer for a user with severe visual impairment. Four stores' flyers collected in the cluster, published as a static site to Cloudflare R2 — so nothing public reaches the lab.</p>
      <div class="proj-facts">
        <span><b>4</b>stores</span><span><b>150+</b>CI-driven releases</span><span><b>60px</b>min button height</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>The scrapers aren't tested against the live sites — the safety net is per-store isolation, capture validation, and a staleness alert.</div>
    </a>
    <a class="card proj-card" href="big-recipes/">
      <div class="proj-top"><span class="card-tag">Accessibility</span><span class="status status-live">Deployed</span></div>
      <h3>big-recipes</h3>
      <p>The sibling: a Chrome/Edge extension that turns a recipe into large type, read-aloud, cook mode, and print. It started as a search engine — and the search engine was the part that had to go.</p>
      <div class="proj-facts">
        <span><b>0</b>databases</span><span><b>1</b> simple chrome extension</span><span><b>no</b> search dependency</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>Public requests still come through the tunnel into the lab, and it hasn't earned "in weekly use" yet.</div>
    </a>
    <a class="card proj-card" href="big-weather/">
      <div class="proj-top"><span class="card-tag">Accessibility</span><span class="status status-live">Deployed · November 2026</span></div>
      <h3>big-weather</h3>
      <p>Eight weather sources compared and stated plainly: "Rain likely", "Sources differ", a named disagreement when it matters. Built like big-ads and served publicly as static files on R2.</p>
      <div class="proj-facts">
        <span><b>8</b>sources compared</span><span><b>0</b>servers listening</span><span><b>~4 mi</b>most precise it publishes</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>Seven weeks old, and the measured weather is still mostly radar estimates.</div>
    </a>
  </div>
</div>

<div class="proj-group" markdown="0">
  <div class="proj-group-head">
    <p class="eyebrow">Reliability</p>
    <span class="proj-group-meta">1 project · Go, written by hand</span>
  </div>
  <div class="cards">
    <a class="card proj-card" href="kubeslo-operator/">
      <div class="proj-top"><span class="card-tag">Kubernetes · Go</span><span class="status status-wip">Early · groundwork done</span></div>
      <h3>kubeslo-operator</h3>
      <p>An operator that records every rollout as a <code>ChangeRecord</code> and judges it against the workload's SLO. First came the metrics, the SLOs, and <code>flaky</code> — a service built to be broken by a Git commit, and caught by a burn-rate alert 12 minutes later.</p>
      <div class="proj-facts">
        <span><b>2</b>phases done of 5</span><span><b>2</b>SLOs on the test subject</span><span><b>~930</b>lines of Go in flaky</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>The operator repository holds a scaffold. The groundwork is real; the controller isn't written yet.</div>
    </a>
  </div>
</div>

<div class="proj-group" markdown="0">
  <div class="proj-group-head">
    <p class="eyebrow">The AI arc</p>
    <span class="proj-group-meta">2 first-generation builds · 1 synthesis · 1 second path</span>
  </div>
  <div class="cards proj-gen1">
    <a class="card proj-card" href="context-engine/">
      <div class="proj-top"><span class="card-tag">Knowledge · First-generation</span><span class="status">Retrieval core now in Cortexa</span></div>
      <h3>Context Engine</h3>
      <p>Local-first RAG over files, sites, and git repos — embeddings on my own GPU, vectors in Postgres. Built and CI-tested as a standalone service; its retrieval core now lives inside Cortexa as the knowledge layer.</p>
      <div class="proj-facts">
        <span><b>~91</b>commits</span><span><b>4</b>upstream doc sets indexed</span><span><b>0</b>tokens leave the network</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">What carried over</span>The retrieval core, adapted into Cortexa. Its hand-tuned answerability rules — plausible, never measured — were deliberately left behind.</div>
    </a>
    <a class="card proj-card" href="policyclaw/">
      <div class="proj-top"><span class="card-tag">Governance · First-generation</span><span class="status">Archived</span></div>
      <h3>Policyclaw</h3>
      <p>A policy gateway that put every mutating AI action behind a human confirmation gate — Go, an OPA sidecar, per-backend risk tiers. A working prototype whose real product was the lesson, now a design input to Cortexa.</p>
      <div class="proj-facts">
        <span><b>Go</b>gateway</span><span><b>OPA</b>policy sidecar</span><span><b>2</b>risk tiers</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Why it was shelved</span>Opt-in governance: it protected you only as long as every client remembered to route through it.</div>
    </a>
  </div>

  <div class="proj-converge" aria-hidden="true"><span>Converged into Cortexa · harvested and ported, not called as services</span></div>

  <a class="card proj-card proj-hero" href="cortexa/">
    <div class="proj-hero-main">
      <div class="proj-top"><span class="card-tag">AI Systems · The synthesis</span><span class="status status-wip">Deployed · single user, in development</span></div>
      <h3>Cortexa</h3>
      <p>An AI collaborator running in the cluster behind Open WebUI. It began as a state machine that owned collaboration in code; honest measurement — including retracting a published win — turned it into "code decides, the model writes." Scored against the same model on its own: 97.8 vs 56.6 of 111, won on documents, the live cluster and the web.</p>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>Single user and built around this lab's hosts, and on long conversations it doesn't beat the bare model yet.</div>
    </div>
    <dl class="proj-spec">
      <dt>Code</dt><dd>~17,000 lines · 82 files</dd>
      <dt>Tests</dt><dd>445, plus a 33-scenario harness</dd>
      <dt>Decisions</dt><dd>34 ADRs</dd>
      <dt>First word</dt><dd>1.4–2.3 s</dd>
      <dt>Runs on</dt><dd>vLLM · pgvector · MCP</dd>
    </dl>
  </a>

  <div class="proj-converge" aria-hidden="true"><span>A second path to the same question · from the opposite end</span></div>

  <div class="cards">
    <a class="card proj-card" href="worth-keeping/">
      <div class="proj-top"><span class="card-tag">AI Systems · The other path</span><span class="status status-wip">Deployed · unfinished</span></div>
      <h3>Worth Keeping</h3>
      <p>Keeps the things that matter in a life in mind, so nothing important quietly rots. Where Cortexa started from the conversation, this starts from a deterministic model of a person's responsibilities, with AI allowed only to <em>hear</em>: on the local GPU, and kept away from outside models by the type system.</p>
      <div class="proj-facts">
        <span><b>0</b>AI in the core model</span><span><b>34</b>design decisions</span><span><b>500+</b>tests, incl. adversarial</span>
      </div>
      <div class="proj-flaw"><span class="proj-flaw-label">Honest caveat</span>It was built to say only true things, and its first user, me, stopped adding to it because it asked too much. The fix ranks ease first, and isn't proven yet.</div>
    </a>
  </div>
</div>

---

## The through-line

Four efforts, one question. Each solved a piece of "a collaborator you can trust," as a standalone thing, before I saw they were the same problem:

<div class="axioms" markdown="1">

- **Knowledge — [Context Engine](context-engine/).** An assistant is only as good as what it can actually see. Local-first retrieval answers from *current* documents instead of a model's stale recollection. Its retrieval core is now Cortexa's knowledge layer.
- **Agency — [the platform's MCP layer](../architecture/decisions/013-mcp-ai-operations/).** Twelve scoped, credential-contained servers give an assistant structured access to the real systems, through a gateway that decides which tools each caller may use. These are Cortexa's hands — and unlike the other two, they stay live as platform infrastructure regardless.
- **Governance — [Policyclaw](policyclaw/).** Agency without a leash is a liability. Policyclaw made every mutating action pass a human confirmation gate. The tell that convinced me these were one project: Cortexa kept arriving at *the same idea* — approval enforced by code, not model goodwill — and its tool policy is now a direct port of Policyclaw's rules.
- **The mind — [Cortexa](cortexa/).** The frame that holds all three: something that knows, can act, and is governed — and whose value is *measured* rather than asserted.

</div>

**And a second path — [Worth Keeping](worth-keeping/).** Cortexa started from the conversation and measured its way down to "code decides, the model writes". Worth Keeping started from the other end: a deterministic model of what a person is responsible for, with no AI in its core, and AI added only at the edges to hear what they tell it. They're separate projects on purpose. If the same rule holds in a conversation *and* in a model of someone's life, I trust it more than if it only held in one.

Two honesty notes, because the point of this site is that I don't skip them. **The convergence is code now, but not services**: Cortexa adapted Context Engine's retrieval core and ported Policyclaw's policy rules rather than calling either one, and it reads the cluster through the MCP layer only, read-only. And "successor" doesn't mean the predecessors were wasted: each was a working first-generation build whose real output was the lesson. Building them separately is *how I learned* they belonged together.

And then there are **big-ads**, **big-recipes** and **big-weather** — no AI, no research question, just things someone needed that now work. They're here to keep the rest honest: I converge on hard problems *and* I finish and ship.

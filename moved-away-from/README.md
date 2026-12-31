---
title: What I Moved Away From
eyebrow: Practice
description: The software I tried on this platform and took out again, grouped by why it went. Most of it worked. It just wasn't the right thing here, or stopped being.
permalink: /moved-away-from/
---

The [decision records](../architecture/decisions/) explain what I chose. This page is about the rest: around twenty tools that ran here, some for a year and one for a day, and don't any more.

I don't think of them as mistakes. Trying things is what a home lab is for, and it's cheap when adding an app is one commit and removing it is another. My rule is that software earns its place by being useful. If I'm not using it *yet*, there has to be an actual plan to. The rule is simple, and I've been slow to apply it more than once.

Two things to know before reading. **"Wrong for this lab" isn't "bad software"**: nearly everything below did what it says it does. And the dates come from Git, which is good at *when* and, in the early months, terrible at *why*. The commit that removed two observability platforms says, in full, "archive apps".

---

## Too much for the question

These could do far more than I was asking.

- **[SigNoz](https://signoz.io/) and [Pixie](https://px.dev/)** · *Nov 2025 – Jan 2026.* I wanted observability, so I installed all of it: traces, metrics and logs in one, on ClickHouse, with Pixie beside it. It was one of the heaviest things on the platform, and at 11pm my questions were much smaller: is it up, what's eating the memory, why can't these two pods talk. [ADR 016](../architecture/decisions/016-observability-approach/) has the full argument.
- **NVIDIA GPU Operator** · *three days in Dec 2025.* It manages the drivers, container runtime and device plugin on every GPU node. Talos already had what I needed for the first two, so all that was left was the device plugin, and I run that on its own. It didn't fight with anything. It was just overkill.
- **[Novu](https://novu.co/)** · *one day in Apr 2026.* A complete notification platform, with its own database. I got it running, but I didn't love it, and what I needed was a message on my phone. ntfy fit my setup better, replaced it the next day, and still carries every alert.

---

## Something else already did the job

The most common reason, and the one I'm slowest to act on, because nothing is broken. Each of these worked on the day I removed it.

- **Netdata** · *Mar – Nov 2026.* Replaced by Prometheus, but only after running both side by side with one rule: anything Netdata caught and Prometheus didn't was a gap to close first. It caught three out-of-memory kills Prometheus had no rule for. Now it has one.
- **Uptime Kuma** · *Mar – Dec 2026.* Prometheus's own probes were checking the same services. Every check the two shared had agreed, which is a good reason to need only one.
- **Dozzle** · *Jan – Dec 2026.* A lovely way to watch a container's logs live. VictoriaLogs shows the same logs, and still has them after the container is gone.
- **paperless-ai** · *Dec 2025 – Oct 2026.* It tagged my scanned documents until Paperless learned to do that itself. Looking back, it had processed its last document in **January**. It ran for nine more months and nothing told me, because nothing had failed.
- **Dependency-Track** · *26 days in Dec 2026.* I liked the idea of one place that knows every image and its vulnerabilities. Then I moved to hardened base images it couldn't see inside. A Grafana dashboard fed by a scanner that can does what I wanted from it.

---

## It reported, and nobody acted

- **Kubescape** · *two days in Jan 2026.* I was trying out scanners to see what each could tell me. This one overlapped with the others and didn't tell me anything new.
- **Polaris and Checkov** · *Jan – Dec 2026.* Both looked at the configuration of everything, after it was merged, and wrote long lists of what could be better. The lists were accurate. I didn't act on them. Trivy now checks each pull request instead and fails it for serious problems *that change* adds, which is a moment when I can do something about it ([ADR 022](../architecture/decisions/022-ephemeral-ci-and-identity/)).

---

## I stopped opening it, or never started

- **pgAdmin** · *Dec 2025 – Dec 2026.* I used it to look into databases by hand. Once an assistant could answer the same questions, I stopped opening it.
- **n8n and Activepieces** · *Dec 2025 – Dec 2026, between them.* Two workflow automation tools, and I never really used either. They sounded handy. I even brought n8n back once after setting it aside, and still didn't build anything on it. Maybe in the future, when I have something to automate first.
- **OmniTools** · *Nov 2025 – Jul 2026.* A box of small utilities that sat unused.
- **SearXNG** · *May – Dec 2026.* A private search engine for [Cortexa](../projects/cortexa/) and, for a while, the heart of the first [big-recipes](../projects/big-recipes/). big-recipes stopped searching, and Cortexa barely did. Several of the engines behind it were refusing its requests by the end. Cortexa uses a search API now, which means those queries leave the house. That's a real loss, and I took it.

---

## Too early, or part of the next thing

- **Openclaw** · *Apr – Jul 2026.* An agent runtime I tried and wasn't happy with. It was early in its life, I was early in running models at home, and the combination turned me off. It might be fine now. I'd judge it again from scratch.
- **[Policyclaw](../projects/policyclaw/)** · *Apr – Jul 2026.* My own answer to what an agent should be *allowed* to do, and the wrong shape: a gateway that protects you only if everything remembers to use it. Its rules live on in Cortexa. The idea came back in December as a gateway [nothing can go around](../architecture/decisions/013-mcp-ai-operations/).
- **[Context Engine](../projects/context-engine/)** · *May – Jul 2026.* Retrieval as its own service. The core of it is now Cortexa's knowledge layer, and the service is gone.

---

## The ones I went back to

If you only read one section, I'd pick this one.

- **Prometheus and Grafana.** In August I wrote a [decision record](../architecture/decisions/016-observability-approach/) explaining why this platform deliberately had neither. In October I installed both. The record wasn't wrong. I had no question that needed history, and then I did: *is this service meeting its objective?* ([ADR 019](../architecture/decisions/019-metrics-and-slos/)).
- **Hermes.** An agent runtime I added in May, barely used, and shelved in July while it was crash-looping. It came back in December with an actual job: look into each alert, read what it needs, and say what to check first. The software hadn't become the right choice. I'd finally worked out what I wanted it for.

---

## Before the apps

The foundations changed too, and those stories are told elsewhere: **k0s on bare metal**, given up for [Talos on virtual machines](../architecture/decisions/006-proxmox-vms/) after a GPU fight I lost completely; **Flannel**, which worked fine and couldn't do [network policy](../architecture/decisions/008-cilium-cni/); and **talhelper**, which did its job until it was [archived upstream](../architecture/decisions/007-talos-linux/). **Traefik** handled everything coming in before the [Istio](../architecture/decisions/009-istio-ambient-mode/) gateway did. I really liked it, and I'd gladly bring it back for the right use. Istio covers what I need today, and one way in is enough.

---

## What the list tells me

- **Installing "to have it" doesn't last.** The tools that stayed each had a question attached on the day they arrived. The ones that went were mostly answers looking for one.
- **Nothing tells you a tool is unused.** I get an alert when something breaks, and nothing at all when something hasn't been needed since January. I found most of these by going to look.
- **Run both before you switch.** The weeks I ran Netdata beside Prometheus found a gap I'd have learned about the hard way.
- **Going back is allowed.** Because the reasons were written down, changing my mind meant checking whether they still held, not starting the argument again.

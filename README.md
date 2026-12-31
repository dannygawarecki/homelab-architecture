# Home Lab Platform Engineering

### 📖 **[Read this as a site → lab.gawarecki.us](https://lab.gawarecki.us/)**

*A 7-node Talos Kubernetes cluster on Proxmox with full GitOps delivery, zero-trust networking, and local GPU inference — plus the applications running on top of it.*

<sub>Working on the site itself? See [DEVELOPMENT.md](./DEVELOPMENT.md) — preview and link-check it with Docker, no Ruby required.</sub>

---

This started in 2024 with a desire to play with Home Assistant and ESP32s and learn a little about Linux. It stayed a modest set of containers on a NAS for about eighteen months. Then, in July 2025, it got serious — and a year later I have the homelab equivalent of a mid-sized enterprise.

I didn't set out to build a platform. I set out to learn, and the learning has kept pulling me deeper. I've rebuilt my Kubernetes cluster from scratch three times. I've lost data once. I've won some hard fights with GPU passthrough, zero-trust networking and full GitOps. I lost a few small ones and one that I really wanted, GPU passthrough into k0s containers. I self-host not because there aren't better alternatives, but because you don't really understand a system until you've built it, broken it, and fixed it yourself.

This lab is by no means perfect or complete. I get about 80% of the way through each mini-project before something new and interesting pulls me sideways. There is still so much I want to do: more local LLM & AI agent work and more automation, starting with Hermes, the agent runtime I shelved once and have brought back. The goalposts move every time I find something new. That's the point.

This repo is the **narrative and architecture layer**. Actual configs live in the repos below.

| Repo | Purpose |
|---|---|
| home-lab-talos | Talos Linux machine configs and cluster bootstrap |
| home-lab-terraform | Proxmox VMs, Vault, Authentik, Gitea, MinIO, Cloudflare, UniFi, UptimeRobot |
| home-lab-argocd | All Kubernetes workloads via GitOps |
| home-lab-credentials | Nightly, scoped rotation of database passwords and service tokens |
| home-lab-nas | The few things that run on the Synology itself, Plex mainly |

*The infrastructure repos are hosted on my self-managed Gitea instance — the same one the cluster's CI runs on. Happy to walk through any of them.*

---

## The Stack

### Compute
- **4-node Proxmox cluster** (pve-1 through pve-4) with ZFS storage
- **7-node Talos Kubernetes cluster** with 3 control plane nodes, 4 workers (1 dedicated to AI)
- **GPU passthrough** on the AI worker (NVIDIA) for local LLM inference

### Networking

![Network Layout](./images/network-layout-v4.png)

- **VLAN segmentation** across management, workload, and IoT traffic
- **Cilium** as the Kubernetes CNI featuring eBPF-based networking, network policies, and egress control
- **Istio ambient mode** for zero-trust mTLS service mesh without sidecars
- **MetalLB** for bare-metal load balancing

### Platform Capabilities
The high-level capabilities of the platform. The [site](https://lab.gawarecki.us/architecture/diagrams/#platform-capability-map) links each one to the decision record behind it; see [`/infrastructure`](./infrastructure/) for deeper technical detail.

| Area | Components |
|---|---|
| **GitOps & delivery** | Argo CD, Gitea, Gitea Runner, Renovate, Zot |
| **Networking & segmentation** | Cilium, Istio Ambient, MetalLB, Cloudflare Tunnel |
| **Data persistence** | CloudNativePG, Synology CSI, MinIO, Velero |
| **Observability** | Prometheus, Alertmanager, Pyrra, Grafana, seven exporters, VictoriaLogs, Hubble, Kiali, Ntfy, iTop, metrics-server, Goldilocks |
| **Security & compliance** | Authentik (and its outpost), Vault, External Secrets, Kyverno, Tetragon, cert-manager, Falco, Trivy, Grype, Gitleaks, kube-bench |
| **Local AI platform** | vLLM, Ollama, NVIDIA device plugin, 12 MCP servers, agentgateway, Open WebUI, Hermes |
| **User apps** | Cortexa, Worth Keeping, big-ads, big-recipes, big-weather, Paperless, Karakeep, Outline, Homepage, Wallos |

Beside the cluster, for recovery and on purpose: Tailscale, Proxmox Backup Server, transit-vault, an offsite copy on Backblaze B2, and two checks from outside the house: UptimeRobot for the public sites, and Healthchecks.io for the alerting itself. And the foundations it grew from: UniFi, the Synology NAS, and Home Assistant.

---

## The Journey

The foundation was already there: UniFi networking and a Synology NAS gave me a solid base to build on. From there:

- **Started with Docker containers on the NAS** — The simplest solution to running containers from my starting point
- **Moved containers to bare-metal k0s** — server treated as a pet, workloads managed as GitOps
- **Built out the initial platform layer** — SSO, secrets management, GitOps, certificate management
- **Added a dedicated AI workstation** with GPU passthrough for local LLM inference — a stack that took real work to get right
- **Graduated to Proxmox VMs** treated as disposable — the only real loss that can happen now is data, and even that is backed up
- **Migrated from k0s to Talos Linux** — declarative, immutable, no SSH, purpose-built for Kubernetes
- **Further iteration on the platform layer** — Added observability, alerting and many security capabilities
- **Day two: operating it, not just building it** — an offsite copy, credentials that rotate on a clock, signed images and kernel-level exec allow-lists, SLOs, and a fourth host
- **Reviewed end to end** — ten reviews in December 2026, restore drills from the offsite copy, and CI rebuilt around throwaway pods and short-lived identities

Along the way: a good amount of service selection (and reselection), many learning opportunities with basic IT services such as networking and storage, and a lot of learned intuition about when to trust AI tools and when to trust your gut.

---

## What Makes This Interesting

This isn't a homelab running a few Docker containers. It's a platform, and the engineering decisions reflect that:

- **Everything is GitOps.** Changes go through Git → ArgoCD, as pull requests. The one exception is Argo CD itself: its own setup lives in the same repo, but I apply it by hand.
- **Secrets are zero-trust.** Vault is the single source of truth. ESO syncs them into Kubernetes at runtime. Nothing is hardcoded.
- **The service mesh runs in ambient mode.** Istio without sidecars — lower overhead, same mTLS guarantees. This is still relatively new and the operational experience is genuinely different from sidecar mode.
- **Networking has teeth.** Cilium enforces egress policies per-namespace. Getting a new service to talk to the internet, or to anything else in the house, requires an intentional change to Git.
- **The AI worker is first-class.** GPU passthrough through Proxmox → Talos → NVIDIA device plugin → vLLM is a non-trivial stack and it works.

---

## Projects Running on the Platform

The platform exists to run things. Three are accessibility tools for the same person, one is a reliability operator just getting started, and the rest are chapters of a single arc of AI work converging on one question — *what does it take to build an AI collaborator you can actually trust?* Full write-ups are on the [site](https://lab.gawarecki.us/projects/).

| Project | What it is | Status |
|---|---|---|
| **[big-ads](https://lab.gawarecki.us/projects/big-ads/)** | A grocery flyer viewer built for a user with severe visual impairment. Four hostile retailer sites scraped on a schedule in the cluster and published as a static site to Cloudflare R2, so nothing public reaches the lab. Every design decision forced by an accessibility constraint. | Shipped, in weekly use |
| **[big-recipes](https://lab.gawarecki.us/projects/big-recipes/)** | The sibling to big-ads: a Chrome/Edge extension that turns a recipe already found into large type, read-aloud, cook mode, and print. It started as a search engine; the search was the part that had to go. | Deployed |
| **[big-weather](https://lab.gawarecki.us/projects/big-weather/)** | The third tool for the same reader: eight weather sources compared and stated plainly, built like big-ads as static files on R2. Public, with no login, and never more precise than a general area. | Deployed, new |
| **[kubeslo-operator](https://lab.gawarecki.us/projects/kubeslo-operator/)** | A Kubernetes operator, written by hand in Go, that records every rollout as a `ChangeRecord` and judges it against the workload's SLO. The metrics, SLOs, and a purpose-built test service are running; the controller is next. | Early, groundwork done |
| **[Context Engine](https://lab.gawarecki.us/projects/context-engine/)** | The *knowledge* piece: local-first RAG over files, sites, and git repos. Embeddings on the GPU worker, vectors in Postgres + pgvector. | First-gen; retrieval core now in Cortexa |
| **[Policyclaw](https://lab.gawarecki.us/projects/policyclaw/)** | The *governance* piece: a Go + OPA gateway putting every mutating AI action behind a human confirmation gate. | Archived; its policy rules ported into Cortexa |
| **[Cortexa](https://lab.gawarecki.us/projects/cortexa/)** | The synthesis: an AI collaborator running in the cluster behind Open WebUI, where code decides what the model sees and the model writes the answer. Measured against the same model alone — and corrected, retraction included, when the instrument was wrong. | Deployed, single user |
| **[Worth Keeping](https://lab.gawarecki.us/projects/worth-keeping/)** | The second path to the same question: a deterministic model of what a person is responsible for, with AI allowed only to *hear*, on the local GPU. | Deployed, unfinished |

big-ads is delivered to the cluster through the platform's GitOps pipeline; Cortexa runs in the cluster on the platform's vLLM, Postgres, and MCP layer, and is the successor the other two folded into — see the [through-line](https://lab.gawarecki.us/projects/).

---

## Architecture

See [`/architecture`](./architecture/) for:
- [Network and cluster diagrams](./architecture/diagrams/)
- [Architecture Decision Records](./architecture/)

---

## Lessons Learned

See [`/lessons-learned`](./lessons-learned/) for honest write-ups on what broke, what I would do differently, and what surprised me.

---

## Writing

See [`/writing`](./writing/) for longer pieces that are an argument rather than a decision record — starting with [Everything Was Green](./writing/everything-was-green.md), on why moving fast leaves you with things that work and report healthy, rather than things that are visibly broken.

---

## AI-Assisted Engineering

See [`/copilot-experiments`](./copilot-experiments/) for how AI tooling changed the way this platform gets built in 2026: how I work with agents now, what still holds from the early lessons, what expired, and the one project where AI teaches instead of writes. The original early-2026 notes on GitHub Copilot are kept there, as written.

---
title: Infrastructure
eyebrow: Platform
description: Five repositories, five scopes — machine configs, cloud-style provisioning, every workload delivered by GitOps, a small one that rotates credentials while nobody watches, and a smaller one for the NAS.
permalink: /infrastructure/
---

The infrastructure is split across five repos, each with a distinct scope. They're hosted on my self-managed Gitea instance — the same one the cluster's CI runs on — rather than GitHub; I'm happy to walk through any of them.

---

## home-lab-talos

Talos Linux machine configurations for all cluster nodes.

- Control plane and worker node configs generated with [topf](https://postfinance.github.io/topf/) (migrated from talhelper, which was archived upstream)
- Node-specific patches (VIP, kubelet CA, per-node settings)
- Common patches (Cilium CNI config, installer extensions)
- Custom Talos image spec (NVIDIA extensions, bare-metal extras)
- Talos workload isolation on every node: containerd, the kubelet and pods run apart from the Talos system services
- Renovate queues Talos and Kubernetes updates for a human, and an in-cluster alarm pages when the nodes drift from this repo
- Secrets managed separately and never committed

**Cluster layout:**

![Physical Architecture](../images/physical-architecture-v2.png)

| Node | Role | Host | Hardware |
|---|---|---|---|
| kube-ctl-1 | Control Plane | pve-1 | HP ProDesk 600 |
| kube-ctl-2 | Control Plane | pve-2 | HP Z440 (RTX 3060 x2) |
| kube-ctl-3 | Control Plane | pve-3 | HP EliteDesk 800 |
| kube-worker-1 | Worker | pve-1 | HP ProDesk 600 |
| kube-worker-2 | Worker | pve-4 | Dell OptiPlex 5060 |
| kube-worker-ai | Worker (GPU) | pve-2 | HP Z440 (RTX 3060 x2) |
| kube-worker-3 | Worker | pve-3 | HP EliteDesk 800 |

Storage is provided by a **Synology DS1817+** over iSCSI. The ProDesk 600 also runs the **Proxmox Backup Server (PBS)** VM, and the EliteDesk 800 runs **Home Assistant**.

The fourth host, **pve-4**, joined in November 2026: a Dell OptiPlex 5060 with half the memory of the others (32GB) and no second SSD, so it carries one deliberately smaller worker and no control plane.

---

## home-lab-terraform

Terraform managing the Proxmox layer and supporting services. It's split into parts with separate state, by how much harm a mistake could do. CI applies the harmless parts on merge, shows me a plan for the riskier ones, and never touches the core: Vault, identity, Gitea, storage and Proxmox stay on a hand-run apply ([ADR 022](../architecture/decisions/022-ephemeral-ci-and-identity/)).

- **Proxmox:** VM definitions for all cluster nodes, PBS backup VM, Proxmox ACME certificates (Let's Encrypt via Cloudflare), host entries, APT repositories, OpenID realm (Authentik SSO)
- **Vault:** Policies, auth backends (Kubernetes, OIDC, and short-lived identities for CI jobs), KV mounts
- **Authentik:** Users, groups, OAuth2 providers and applications for all SSO-integrated services
- **Gitea:** Orgs (including a public `ci` org for the shared pipeline), users, repositories, teams
- **MinIO:** Six buckets (backups for Velero, Postgres and Vault, Terraform state, security scans, and an archive), IAM users, policies, service accounts
- **Cloudflare:** the tunnel, DNS, the R2 buckets that serve big-ads and big-weather, and their narrowly scoped tokens
- **UniFi:** networks, Wi-Fi, firewall rules, local DNS names and address reservations. It had a repo of its own until December 2026
- **Backblaze B2:** the offsite bucket and its two prefix-scoped keys ([ADR 018](../architecture/decisions/018-offsite-backup/))
- **Proxmox Backup Server:** API tokens, including a read-only one for its metrics exporter
- **UptimeRobot and Healthchecks.io:** the two checks that live outside the house. UptimeRobot watches the four public sites, and Healthchecks.io notices when the cluster's own alerting goes quiet
- **Rotation clocks:** 19 `time_rotating` clocks (60–180 days) for provider tokens, OIDC client secrets, signing keys and service accounts. These rotate on the next hand-run apply after each clock passes, because minting them needs credentials that must never reach an unattended job ([ADR 021](../architecture/decisions/021-credential-rotation/))

---

## home-lab-credentials

The smallest repo, and deliberately separate: a nightly, **unattended** Terraform run that rotates what a scoped credential can mint, and nothing else.

- 24 credentials: 7 Postgres passwords, the Paperless Redis password, 11 Gitea service tokens, 2 Authentik tokens and 3 MinIO keys
- No stored login. Gitea vouches for the job, and Vault accepts that one workflow for 15 minutes, for exactly the paths it rewrites. Its policy lives in home-lab-terraform, so it can't widen its own permissions
- Runs at 03:17, an hour clear of the certificate rotations, and notifies loudly on every rotation and urgently on any failure
- Refuses any plan that contains something other than a rotation
- Proven unattended on 4 and 5 December 2026, when every database password and Gitea token changed overnight
- The reasoning, and why the rest of the rotation stays on a human apply, is in [ADR 021](../architecture/decisions/021-credential-rotation/)

---

## home-lab-argocd

All Kubernetes workloads, delivered via GitOps.

- App of Apps pattern — one root Application bootstraps everything
- Platform: Cilium for eBPF networking and policy enforcement, Istio in ambient mode for zero-trust mTLS, cert-manager for TLS automation, MetalLB for bare-metal load balancing, External Secrets Operator + Vault to keep secrets out of Git, CloudNative PG with WAL archiving to MinIO, and Velero for cluster backup and restore
- Security and compliance: Kyverno refusing unsigned in-house images at admission, along with images that have no version or come from an unknown registry, Tetragon enforcing per-workload exec allow-lists in the kernel ([ADR 020](../architecture/decisions/020-signed-images-runtime-enforcement/)), Falco for runtime detection, Trivy and Grype for known vulnerabilities, Trivy also checking each pull request for unsafe configuration, Gitleaks for secrets in Git, kube-bench for the CIS benchmark
- Observability: kube-prometheus-stack and Pyrra for metrics, SLOs and burn-rate alerts ([ADR 019](../architecture/decisions/019-metrics-and-slos/)), Hubble and Kiali for network and mesh, VictoriaLogs for container and node logs, with alerts on them, blackbox probes for whether each service is up, UptimeRobot for the public sites from outside, and a notification gateway in front of Ntfy. Alerts also open tickets in iTop
- AI platform: vLLM serving generation tensor-parallel across both GPUs on the dedicated worker, Ollama for embeddings, Open WebUI for interactive chat (through Cortexa), and 12 MCP servers exposing platform APIs to AI tooling, behind a gateway that decides which tools each caller may use ([ADR 013](../architecture/decisions/013-mcp-ai-operations/)). Hermes, an agent runtime I had shelved, came back in December 2026 to look into alerts, with read-only tools. A small service beside it is learning, in practice mode, when running a failed job again would have been the right call. Two other experiments, Openclaw and Policyclaw (a custom OPA-based MCP gateway), stay shelved deliberately, their capabilities headed for a permanent home inside [Cortexa](../projects/cortexa/) rather than as standalone cluster services. The writeup is in the ADR.
- Core applications: Authentik, Gitea, Vault, MinIO and others
- User applications: Paperless, Grocy, Wallos, KaraKeep, Outline, Homepage and others
- MCP servers (12): Kubernetes, ArgoCD, Gitea, Vault, CloudNativePG, Talos, Authentik, Synology, UniFi, Paperless, Karakeep, and iTop — ten behind an Authentik login (ArgoCD and Paperless check their own tokens), each with scoped credentials delivered from Vault, in a namespace with no internet egress

---

## home-lab-nas

The newest and smallest. The Synology isn't only storage: Plex runs on it, next to the media, and so does the collector that sends its logs to the cluster.

- Container definitions and the Plex settings that Git decides
- A script on the NAS that makes it match the repo every night, and copies the Plex database aside before a version change
- Nothing here merges by itself, because a merge changes the NAS

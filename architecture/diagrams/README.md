---
title: Architecture Diagrams
eyebrow: Architecture
description: Physical layout, network trust zones, the platform capability map, and how change and inference actually flow through the system.
permalink: /architecture/diagrams/
class: figures
---

Diagrams are created in [Excalidraw](https://excalidraw.com).

---

## Physical Architecture

[![Physical Architecture](../../images/physical-architecture-v2.png)](../../images/physical-architecture-v2.png)

Four small workstations form a Proxmox cluster. The three HP machines each run one Talos control-plane VM and one worker, so no single box takes out quorum. The HP Z440's worker is the GPU node (`kube-worker-ai`), with dual RTX 3060s passed through for local LLM inference. The Dell OptiPlex 5060 (pve-4) joined in November 2026 with half the memory of the others. It carries one deliberately smaller worker and no control plane.

A few things run beside the cluster rather than in it, on purpose:

- **transit-vault**, an LXC on the ProDesk, holds the key that auto-unseals the cluster's Vault. A Vault can't unseal itself.
- **Proxmox Backup Server**, a VM on the ProDesk.
- **tailscale**, an LXC on the EliteDesk, which is the remote-access path that still works when the cluster doesn't ([ADR 015](../decisions/015-tailscale-remote-access/)).
- **Home Assistant**, a VM on the EliteDesk, with its own native backups.

Every node uses a Synology DS1817+ over iSCSI for primary storage, and the NAS also receives the PBS and Home Assistant backups. What can't be rebuilt goes one step further, to Backblaze B2 ([ADR 018](../decisions/018-offsite-backup/)).

---

## Network Layout

[![Network Layout](../../images/network-layout-v4.png)](../../images/network-layout-v4.png)

The network is segmented into six trust zones across five VLANs. VLANs are enforced at the firewall, and the DMZ is a policy boundary inside the Home Lab VLAN. Wired and wireless share a zone wherever they share a trust level:

| Zone | VLAN | Trust Level | Notes |
|---|---|---|---|
| Internal (wired and WiFi) | 20 | <span class="trust trust-trusted">Trusted</span> | Primary LAN; unrestricted access to Home Lab |
| Home Lab | 10 | <span class="trust trust-separated">Separated</span> | Kubernetes cluster traffic; the Tailscale subnet router lives here |
| IoT (wired and WiFi) | 100 | <span class="trust trust-untrusted">Untrusted</span> | Isolated; Internal can reach into it, while it can barely reach back |
| DMZ | within 10 | <span class="trust trust-untrusted">Untrusted</span> | Public services only; `cloudflared` holds the tunnel, and its path into the Home Lab is very restricted |
| Cluster Management | 11 | <span class="trust trust-separated">Separated</span> | Proxmox cluster traffic (corosync); unrouted |
| Storage | 12 | <span class="trust trust-separated">Separated</span> | iSCSI to the Synology; unrouted |

The two unrouted VLANs never touch the firewall at all. Instead, the machines that need them are **multi-homed**, bridged on rather than routed to. Proxmox hosts carry VLAN 11 for corosync, and each Talos node has a second NIC on VLAN 12 for iSCSI. Cluster heartbeats and storage traffic have no path to or from anywhere else.

**Two ingress paths, two jobs.** A **Cloudflare Tunnel** fronts the handful of deliberately public hostnames, terminating at `cloudflared` in the DMZ. A **Tailscale subnet router** advertises the home-lab vLAN into a private tailnet, which is how I administer the platform remotely — no open inbound ports, and admin interfaces never reach the public internet at all. Neither path is a fallback for the other; the reasoning is in [ADR 015](../decisions/015-tailscale-remote-access/).

---

## Platform Capability Map

What runs on the platform, in seven areas. This one isn't a drawing because it isn't a picture of relationships; it's an inventory. Every highlighted component links to the decision record that explains why it's there, and the numbers say which one. Plain components are in use without a record of their own.

<!-- platform-map -->

<div class="gh-only" markdown="1">

| Area | Components |
|---|---|
| **GitOps & delivery** | Argo CD, Gitea, Gitea Runner, Renovate, Zot |
| **Networking & segmentation** | Cilium, Istio Ambient, MetalLB, Cloudflare Tunnel |
| **Data persistence** | CloudNativePG, Synology CSI, MinIO, Velero |
| **Observability** | Prometheus, Alertmanager, Pyrra, Grafana, seven exporters, VictoriaLogs, Hubble, Kiali, Ntfy, iTop, metrics-server, Goldilocks |
| **Security & compliance** | Authentik (and its outpost), Vault, External Secrets, Kyverno, Tetragon, cert-manager, Falco, Trivy, Grype, Gitleaks, kube-bench |
| **Local AI platform** | vLLM, Ollama, NVIDIA device plugin, 12 MCP servers, agentgateway, Open WebUI, Hermes |
| **User apps** | Cortexa, Worth Keeping, big-ads, big-recipes, big-weather, Paperless, Karakeep, Outline, Homepage, Wallos |

</div>

The two tiles beside the frame matter as much as the grid. **Foundations** is what the lab grew from and still stands on: the UniFi network, the Synology, and Home Assistant, where all of this started. **Recovery** is beside the cluster on purpose. Tailscale, the backup server, transit-vault and the offsite copy are each something you need when the cluster is the thing that's broken. Tailscale gets you in ([ADR 015](../decisions/015-tailscale-remote-access/)), PBS and Backblaze get the data back ([ADR 012](../decisions/012-layered-backup-strategy/), [ADR 018](../decisions/018-offsite-backup/)), and transit-vault unseals the cluster's Vault, which can't unseal itself. UptimeRobot checks the public sites from outside the house, because nothing inside it can report that the whole house is offline, and Healthchecks.io raises the alarm when the cluster's own alerting stops checking in.

---

## GitOps Delivery Flow

[![GitOps Delivery Flow](../../images/gitops-delivery-flow-v3.png)](../../images/gitops-delivery-flow-v3.png)

How a change actually reaches production. The distinctive part is the **two-repository handoff**: CI doesn't deploy anything. It builds an image, signs it and pushes it to the in-cluster registry, and that's where its permissions end. **Renovate notices the new version and opens a pull request** that changes the image tag in the GitOps repo; it merges once the checks pass, and ArgoCD reconciles. Nothing is ever applied directly to the cluster.

Until 22 December 2026 the pipeline patched the tag itself. It lost that permission because it meant any build could change what the cluster runs ([ADR 022](../decisions/022-ephemeral-ci-and-identity/)).

Every app repo runs the same pipeline, pulled from one shared **ci-actions** repo rather than copied into each, and every job runs in a pod of its own that is deleted afterwards. The green boxes are where something can say no:

- **Gitleaks** stops a commit with a secret in it.
- **Health check** starts the new image, for the apps that define one, and stops the release if it doesn't answer.
- **Trivy** scans the image before it's pushed. A failed scan means no push.
- **Sign & SBOM** signs every in-house image with that image's own key and attaches its bill of materials.
- **Vault** holds those keys. It signs only for a job that proves which repository, branch and workflow it is, with a login that lasts minutes.
- **PR checks** render and validate the change to the GitOps repo, and nothing merges until they pass.
- **Kyverno** checks that signature at admission and refuses any private image that lacks it ([ADR 020](../decisions/020-signed-images-runtime-enforcement/)).

So a local image that didn't come through this pipeline can't run, even if someone gets it into the registry.

Note where the boundary sits: the Git server, the runner, and the container registry all live **inside the cluster they deploy to**. That circularity is deliberate and its recovery implications are covered in [ADR 002](../decisions/002-self-hosted-gitea-ci/). Renovate feeds the same loop from three directions: dependency bumps to app repos, workflow bumps to ci-actions, and image bumps straight to the GitOps repo. A base-image bump travels the identical path as a hand-written commit.

[big-ads](../../projects/big-ads/) has shipped more than 150 releases through this pipeline with no manual steps.

---

## GPU Inference Stack

[![GPU Inference Stack](../../images/gpu-inference-stack-v3.png)](../../images/gpu-inference-stack-v3.png)

The layered chain behind local inference, and the reason it took real work to get right: **every boundary in this diagram is a layer that can fail silently and look like the next layer's problem.** PCIe passthrough with correct IOMMU grouping at the Proxmox layer, NVIDIA kernel extensions baked into a custom Talos image, the device plugin advertising `nvidia.com/gpu` to the scheduler, and finally CUDA inside the container. The `dedicated=ai:NoSchedule` taint keeps the node for work that explicitly asks for it. Besides inference, that's the image scanner and one replica of Vault, which uses the node as a spare place to run.

Both RTX 3060s are driven as one pool: vLLM runs **tensor-parallel across the pair** and claims both GPUs, which is what makes a quantized 35B mixture-of-experts model fit at all. Ollama stays on the node but runs on CPU, serving only embeddings. The two runtimes divide the work rather than share the silicon ([ADR 014](../decisions/014-vllm-inference/)).

Nothing a person talks to runs on the GPU node. Open WebUI and [Cortexa](../../projects/cortexa/) sit on the general workers. Chat goes from Open WebUI to Cortexa, which calls vLLM's OpenAI-compatible API for generation and Ollama for embeddings. Hermes, Paperless, Karakeep and Worth Keeping call vLLM directly, and Paperless and Karakeep use Ollama for embeddings too.

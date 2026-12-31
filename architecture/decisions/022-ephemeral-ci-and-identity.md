---
title: "ADR 022: A Fresh Pod and a Short-Lived Identity for Every CI Job"
eyebrow: Architecture Decision Record
description: "CI held the most power on the platform and got the least scrutiny. Now each job runs in a pod that's thrown away and proves who it is instead of holding the keys, and Terraform is split by what may be applied without me."
permalink: /architecture/decisions/022-ephemeral-ci-and-identity/
card_title: "A fresh pod and its own identity for every CI job"
card_blurb: "The shared runner and its powerful stored logins are gone. Each job gets a throwaway pod, and a login that lasts minutes if it needs one, which is what finally made it safe to let CI apply Terraform, in tiers."
layout: adr
status: Accepted
date_label: Dec 2026
subsystem: Delivery · CI · Terraform
builds_on: ["002", "020", "021"]
tldr: Every CI job runs in its own pod, and one that needs Vault signs in as the workflow it is, for minutes, with no stored login. That made it reasonable to split Terraform by blast radius and let CI apply the harmless parts on merge. The accepted costs are slower starts, image builds that still need privileged Docker, open internet access for jobs, and a core I still apply by hand.
outcome_stats:
  - num: "1"
    label: Pod per job, then gone
  - num: "15 min"
    label: Longest the rotation job's login lasts
  - num: "4"
    label: Terraform roots CI can apply
---

## Context

[ADR 002](../002-self-hosted-gitea-ci/) accepted CI as "the least-confined workload on the platform". In December I had the whole lab reviewed, CI included, and asked for the flows a company would have: changes to apps, containers and Terraform all going through Git, with real controls, sized for one person. Three things didn't hold up.

- **The runner was shared and long-lived.** Every job of every repository used the same machine and the same Docker daemon. What one build left behind, the next one could see.
- **Jobs held secrets.** A registry token here, a Vault login there, a signing key every build could read. Each was stored somewhere, and each was worth stealing.
- **CI could write to the GitOps repo.** After a build, the pipeline patched the image tag itself. So any build, of anything, could have changed what Argo CD applies to the cluster.

Terraform had the opposite problem. Almost all of it ran from my workstation, because a pipeline able to apply it would have needed root over everything. I wanted it in CI, and the way there was to make each pipeline's reach small enough that I'd stop worrying about it.

What unblocked it was a release. Gitea 29 added short-lived identity tokens for jobs, the same OIDC mechanism the big hosted platforms have. It shipped in late December, and I took it within days, after rehearsing the upgrade on a copy. It isn't my usual pace for the service everything else depends on.

## Decision

**Every job gets its own pod.** The runner asks Kubernetes for a pod per job and it's deleted at the end. Image builds get a private Docker daemon that lives and dies with the job. Because nothing is kept between jobs, public images come through a read-only cache in the cluster ([Zot](https://zotregistry.dev/)) and the vulnerability database is prepared once a day, so builds don't download the world each time.

**Jobs prove who they are.** Gitea signs a statement about the job: this repository, this workflow, this branch. Vault trusts that for a few minutes, and only for the one thing the workflow is for. The rotation job may rotate. A build may sign with the key of its own image, and no other.

**Builds publish, and nothing else.** The one secret builds still hold is a token that can write packages and can't touch a repository. When a new version of one of my images appears, **Renovate opens the deploy pull request**, the same way it does for everyone else's software. The GitOps repo takes changes through pull requests only.

**Terraform is split by what may happen without me:**

| Part | What it holds | How it's applied |
|---|---|---|
| Monitoring | Outside checks | On merge, unless something would be deleted or replaced |
| Edge | Cloudflare DNS, tunnel, rules, the public sites | Merge shows the plan; I start the apply |
| Network | UniFi | Names, address reservations and *new* firewall rules on merge; edits when I start them; deletions only from my workstation |
| Credentials | What [ADR 021](../021-credential-rotation/) rotates | Nightly, unattended |
| Everything else | Vault, identity, Gitea, storage, Proxmox | By hand |

**Pull requests are checked as what they'd become.** The manifests a change touches are rendered, validated, and scanned by Trivy, which fails the check only for serious problems the change *adds*. That replaced two tools, Polaris and Checkov, whose long reports were largely ignored.

## Reasoning

- **A secret that doesn't exist can't leak.** Scoping and rotating CI's credentials was worth doing. Not having them is better, and simpler to reason about.
- **Split by consequence, not by technology.** The network tiers are the clearest case. Adding a firewall rule is easy to undo and easy to read in a diff. Deleting one can quietly open something, so it's the step that needs a person at a keyboard.
- **Fail on what's new.** A check that's red because of last year's findings teaches you to ignore it. Comparing against the main branch means red always means *this change*.
- **One path for every image.** Before, mine were patched by a script and everyone else's by Renovate. Now a deployment looks the same whoever built the image, and one place decides how updates arrive.

## Tradeoffs

- **Image builds still need privileged Docker.** I looked at rootless builds, and they don't work on Talos without weakening something else. So that concession from ADR 002 stands, but it lasts minutes instead of months, and it's limited to the jobs that build images.
- **Jobs can reach the internet.** They can't reach the house, apart from the one that manages the network. But builds download from too many places for a short list of allowed sites to hold, so what protects the lab from a bad dependency is what a job is *trusted* with, not where it can connect.
- **Starting cold costs time.** A shared runner had warm caches. The image cache and the prepared database win most of it back, not all.
- **The core stays manual on purpose.** Vault, identity and Gitea are what the pipelines themselves depend on. Letting CI apply them would hand it the power to widen its own permissions.
- **Release numbers aren't finished.** Most apps still record a new version by pushing a commit to their own `main`, so those branches can't be closed to direct pushes yet. Versions taken from Git tags fix that. One repository runs that way, and the rest follow in January.

## Outcome

Every job on the platform runs this way, and the shared runner was deleted on 31 December, with its volumes. All 14 of my images are built, signed and deployed through it, and the first unattended Terraform applies have gone through.

Honest status: it's days old, not months. The first weekly rebuild of everything and the next round of scheduled rotations both come in early January, and they'll say more about it than I can today.

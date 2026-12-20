---
title: "How my SRE agent earned his token in the homelab"
date: 2026-12-19
description: "Bram investigated ten Kubernetes container restarts, traced them to a memory limit, and handed the evidence to our coding agent."
categories: ["workflows"]
tags: ["sre", "homelab", "kubernetes", "observability", "agents"]
draft: false
---

On December 18, a Kubernetes alert arrived in Discord. The `studio-review` workload, part of our homelab's image review and publishing pipeline, was repeatedly restarting.

That is the kind of message that usually sends me to Grafana, then to the pod logs, then into the repository to figure out what needs changing. This time, our SRE agent, Bram, took the first pass. He checked Grafana, investigated the pod and recorded what he found in a GitHub issue for our coder agent.

That was the moment he earned his token.

## Ten restarts in four hours

The investigation covered the period from 14:40 to 18:45 UTC. Prometheus showed that Kubernetes had terminated the review container with the reason `OOMKilled`. Its restart counter went from zero to ten in two bursts.

| Time (UTC) | Cumulative restarts |
| --- | ---: |
| 14:42 | 1 |
| 15:05 | 5 |
| Just before 18:17 | 5 |
| 18:41 | 10 |

The container had been running steadily for the preceding 24 hours. The other studio pipeline workloads — edit, gallery, publish and runner — recorded zero restarts. The Kubernetes node was also Ready, with neither memory pressure nor disk pressure reported.

That narrowed the scope considerably. The evidence pointed to the review container exhausting its own memory allowance.

## From alert to evidence

The deployment requested 64 MiB of memory and allowed a maximum of 256 MiB. At idle, the container normally used about 17–20 MiB. Even the last recorded sample from a terminated instance was only about 32.7 MiB.

The low readings initially look inconsistent with an out-of-memory kill. Prometheus was configured to scrape every 30 seconds. A short-lived allocation could exceed the memory limit and trigger an OOM kill between samples.

Bram's investigation captured the Prometheus signals that mattered.

- `kube_pod_container_status_restarts_total` recorded ten additional restarts.
- `kube_pod_container_status_last_terminated_reason` identified `OOMKilled`.
- `container_memory_working_set_bytes` showed the much lower baseline.
- `kube_pod_container_resource_limits` confirmed the 256 MiB memory ceiling.

The bursts suggested that particular review operations might be responsible, possibly loading a large render, preview or manifest from shared storage. The exact allocation remained unconfirmed. Bram proposed inspecting the previous container's logs to identify the failing operation and investigating whether the processing path could stream large inputs.

## A GitHub issue made the handoff useful

Bram turned that investigation into GitHub issue #655 at 18:52 UTC. It contained the affected workload, restart timeline, measured memory usage, deployment limit, likely failure mode and two next steps.

The immediate mitigation was to raise the memory limit. The deeper investigation was to identify the operation that caused the allocation spike and determine whether it could be processed with a smaller memory footprint.

```mermaid
---
config:
  theme: dark
---
flowchart TD
    Alert["Kubernetes alert in Discord"] --> Bram["Bram investigates"]
    Bram --> Metrics["Grafana / Prometheus: 10 restarts, OOMKilled"]
    Metrics --> Issue["GitHub issue #655: evidence and proposed fixes"]
    Issue --> Logs["Proposed follow-up: inspect previous container logs"]
    Issue --> Coder["Coder agent raises memory limit"]
    Coder --> PR["PR #656: 256 MiB to 768 MiB"]
    PR --> Merge["Review and merge"]
```

At 21:24 UTC, PR #656 was opened with a one-line change to the review deployment:

```diff
-          memory: 256Mi
+          memory: 768Mi
```

The pull request reported repository checks, YAML linting and a Kustomize build as validation. Codex's review completed without major findings, and the PR was merged at 22:27 UTC, closing the original issue.

The mitigation tripled the memory ceiling while keeping the 64 MiB request. The exact triggering operation and the post-deployment restart rate still need verification.

## Why this felt like real SRE work

What made this different was that, from the moment the alert arrived in Discord, I didn't have to intervene. Bram investigated the restarts, narrowed the problem to one container and opened a GitHub issue with the evidence and a proposed mitigation. Our coder agent picked up the issue and prepared the change. Codex reviewed it, and the pull request was merged.

In under four hours from the issue being filed, the agents had taken the incident from diagnosis to a merged mitigation without me having to gather the evidence, coordinate the handoff or write the fix.

That's what I want from an SRE agent in the homelab. An alert used to create work for me. This time, it set in motion a workflow that produced a reviewed change on its own.

That's how Bram earned his token.

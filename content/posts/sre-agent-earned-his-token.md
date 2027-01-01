---
title: "How my SRE agent earned his token in the homelab"
date: 2026-12-19
description: "Bram investigated ten Kubernetes container restarts, traced them to a memory limit, and handed the evidence to our coding agent."
categories: ["workflows"]
tags: ["sre", "homelab", "kubernetes", "observability", "agents"]
draft: false
---

On December 18 we got an alert in Discord about `studio-review`. It's the part of our homelab that handles image review before we publish. Kubernetes kept restarting it.

Usually when I get one of these alerts, I pull up Grafana, check the pod logs and go into the repository to see what I need to change. This time Bram, our SRE agent, checked Grafana, looked into the pod and opened a GitHub issue for our coder.

## Ten restarts in four hours

Bram looked at the period from 14:40 to 18:45 UTC. The restart counter went from zero to ten in two bursts. Prometheus had `OOMKilled` as the reason Kubernetes stopped the review container.

| Time (UTC) | Cumulative restarts |
| --- | ---: |
| 14:42 | 1 |
| 15:05 | 5 |
| Just before 18:17 | 5 |
| 18:41 | 10 |

The container had been running steadily for the previous 24 hours. The other workloads in the studio pipeline, edit, gallery, publish and runner, had zero restarts. The node was Ready and reported no memory or disk pressure.

That left us with one container running out of memory.

## The last sample was only 32.7 MiB

We had asked Kubernetes for 64 MiB and set the limit at 256 MiB. With nothing going on, the review container usually sat around 17–20 MiB. The last sample we had from one of the containers Kubernetes killed was about 32.7 MiB.

Prometheus checks every 30 seconds. If the container loads a file, goes over 256 MiB and gets killed before the next sample, the last thing we see on the graph is whatever it was using before it opened that file.

Bram included the four metrics he used in the investigation.

- `kube_pod_container_status_restarts_total` recorded ten additional restarts.
- `kube_pod_container_status_last_terminated_reason` identified `OOMKilled`.
- `container_memory_working_set_bytes` showed the much lower baseline.
- `kube_pod_container_resource_limits` confirmed the 256 MiB memory ceiling.

One possibility was that the review process had loaded a large render, preview or manifest from shared storage. We still don't know which operation triggered it. Bram suggested checking the previous container's logs and seeing if we could stream the input instead of loading the whole file at once.

## What the coder got from Bram

At 18:52 UTC Bram opened GitHub issue #655. The coder had the name of the workload, the two bursts of restarts, what we had seen in Prometheus and the memory limit from the deployment.

There were two pieces of work here. We could give the container more memory right away. We'd still have to find out what it was loading when it went over the limit.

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

The PR listed the repository checks, YAML linting and a Kustomize build under validation. Codex reviewed it and found no major issues. At 22:27 UTC the PR merged and closed #655.

We went from 256 MiB to 768 MiB and kept the request at 64 MiB. We still need to check the restart count after deployment and track down the operation that used the memory.

Bram put enough in that issue for our coder to pick it up without me having to walk through the alert again. Less than four hours after he filed it we had a reviewed change merged. I didn't have to step in anywhere along the way.

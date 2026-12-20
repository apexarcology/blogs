---
title: "How my SRE agent earned his token in the homelab"
date: 2026-12-19
description: "A Discord alert sent our SRE agent to Grafana and pod logs, then into GitHub to hand a useful investigation to the coding agent."
categories: ["workflows"]
tags: ["sre", "homelab", "kubernetes", "observability", "agents"]
draft: false
---

The alert arrived in Discord: a pod in the cluster had a problem.

That is the kind of message that can turn into a familiar loop: open a dashboard, tail some logs, guess at a cause, and hope the right person is around to pick it up. This time, our SRE agent took the first pass. He checked Grafana to understand what the cluster was doing, then looked at the pod's logs for details the alert could not provide.

That was the moment he earned his token.

## From alert to evidence

The alert was a starting point, not an explanation. Grafana helped put the incident in context: what was happening around the pod, and whether the problem looked isolated or part of a wider change. The logs added the details needed to investigate the pod itself.

Those two views answer different questions. A dashboard can show when a workload started behaving differently; a log can show what the process was reporting at the time. Together, they let the agent move from “something is wrong” toward an account another agent could act on.

```mermaid
---
config:
  theme: dark
---
flowchart LR
    Alert["Pod alert in Discord"] --> SRE["SRE agent investigates"]
    SRE --> Grafana["Grafana context"]
    SRE --> Logs["Pod logs"]
    Grafana --> Issue["GitHub issue with findings"]
    Logs --> Issue
    Issue --> Coder["Coder agent works on a fix"]
```

## A GitHub issue made the handoff useful

After investigating, the SRE agent created a GitHub issue and passed it to our coder agent to fix. That handoff matters. The alert did not stay buried in chat, and the coding agent did not have to begin with only “a pod is unhealthy.” The investigation became a piece of work that could be picked up and followed through.

The agents had different jobs. The SRE agent gathered operational evidence and turned it into an issue. The coder agent received that issue as the input to a fix. We did not need the first agent to make code changes just because it had found the problem.

## Why this felt like real SRE work

The useful part was not that an agent could read a dashboard or run a log query. It was that he connected those steps into a workflow: receive an alert, investigate the live system, record the findings, and route the work to the right agent.

That is what I want from an SRE agent in the homelab. Not an autonomous operator that changes production on a hunch, but a reliable first responder that can turn an alert into a clear, actionable handoff. Grafana and logs gave him evidence; GitHub gave that evidence a home; the coder agent could take it from there.

The token was earned by closing the distance between “we got paged” and “someone can work on this.”

---
title: "One Hermes gateway, a workstation for every agent"
date: 2026-12-19
slug: "hermes-agents-as-workstations"
description: "Why we keep agent profiles in one Hermes gateway and give agents their own Kubernetes workstations, starting with our software delivery agents."
categories: ["workflows"]
tags: ["hermes agent", "kubernetes", "homelab", "ai agents", "security"]
draft: false
---

We have one coder in Hermes. His name is Brooks. In Kubernetes we have five pods that can pick up work for him.

When we want to see what Brooks is working on, we open one Kanban board in Hermes. The SDLC bridge can send each available pod a different card.

That's how we came to think of each pod as a workstation. If we replace a developer's laptop, we still have the same developer and the same work assigned to them. We'd like to be able to replace any of those five pods and still find Brooks in Hermes with his work where he left it.

On December 17 we decided to use the same setup for new agents. Brooks is the one we have running this way today. We still have to move our Planner, Mika, and our SRE agent, Bram.

## What we keep in Hermes

We use one Hermes installation for the homelab. That's where we pick an agent to talk to, go back to a conversation or follow a card on the board. If we ran a copy of Hermes for every role we'd be keeping up with a separate interface, configuration and set of sessions for each one.

We want to be able to give an agent more memory or update its software without having to move its conversation history. We also want to be able to change its instructions without rebuilding a container image.

For example, when Hermes starts we copy these four parts of Mika's profile into `/opt/data/profiles/planner/`.

| File | Purpose |
| --- | --- |
| `profile.yaml` | A description of the agent and its role. |
| `SOUL.md` | Instructions for how it approaches its work and the responsibilities it has. |
| `config.yaml` | Model providers, available tools, platforms, plugins and memory settings. |
| `skills/` | Procedures for recurring work, such as splitting an intake request into implementation cards. |

We put those files in Kubernetes ConfigMaps. An init container copies them to the Hermes data volume on startup and leaves the sessions and run history in place. We can review changes to Mika's instructions in Git and roll them out through Argo CD.

Mina is our personal assistant. Dr. Lyra handles health questions and Lumen works with the photography studio. They share a gateway with Mika, Brooks and Bram. Each one needs a different set of tools.

We also give the same agent different tools depending on where we're talking to it. We ran into an interesting default here. If we leave out the tool list for a platform, the profile can inherit the Hermes defaults. We now spell out what each agent gets in Discord and what it gets when we sign in to the web interface.

## The profiles still shared a filesystem

We could give Bram and Brooks entirely different lists of tools and still have both of them running in one container. If Brooks runs a shell command, which files can it read?

In our earlier setup, a shell command or a tool that read outside its working directory could potentially reach files belonging to another profile, including credentials.

With a pod per workstation we can give Brooks a temporary checkout and enough memory to compile the project. Bram can have read access to monitoring data. We decide what to mount, how much CPU and memory to give each worker and which services it can reach.

This is where we'd like to end up. Hermes sends the job to the worker and can show us whether it's running, finished or waiting. The credentials stay on the worker. We want the details of a private investigation to go directly to the person authorized to see them.

```mermaid
---
config:
  theme: dark
---
flowchart TD
    accTitle: Hermes profiles and isolated worker workstations
    accDescr: Users interact with Hermes. The SDLC bridge routes work to a planner worker or coder pool. Authorized monitoring requests go to the Bram worker. Each worker has separate access to the resources needed for its role.
    User["Web or Discord"] --> Hermes["Shared Hermes<br/>Profiles and status"]
    GitHub["Assigned GitHub issues"] --> Bridge["SDLC bridge"]
    Hermes --> Bridge
    Hermes --> Bram["SRE workstation<br/>Monitoring and diagnosis"]
    Bridge --> Planner["Planner workstation<br/>Repository snapshots and work cards"]
    Bridge --> Coder["Coder workstations<br/>Code, tests and pull requests"]
    Bram --> Monitor["Approved monitoring services"]
    Planner --> Board["Restricted board interface"]
    Coder --> Fork["Publisher → Bot fork"]
```

We use a Kubernetes Deployment to set up each group of workstations.

| Employee workstation | Our agent architecture |
| --- | --- |
| Employee identity and job description | Named Hermes profile and role instructions |
| Company communication and task tracking | Shared Hermes gateway, sessions and Kanban board |
| Standard workstation software | Versioned container image |
| Assigned computer | Dedicated Kubernetes pod, containing the worker and any supporting containers |
| Account permissions and approved network access | Scoped credentials, service accounts and NetworkPolicies |
| Local disk and personal files | Private persistent volumes or disposable task workspaces |

When we need another coder, we can start another copy of the same image. The pod gets its own workspace and resource limits and can pick up a card from the same board.

For each new worker we plan to use a dedicated service account and supply its credentials through External Secrets Operator and Azure Key Vault. We want to start with network policies that deny traffic by default. Tasks that need to keep files across restarts get private storage. For a temporary checkout we can use an `emptyDir` volume. We can also give a worker access to its own bank on the shared memory service.

We plan to leave the shared Hermes data volume out of the worker pods. We still need to verify the mounts, credentials and network rules on each pod and check who can send it work.

## What happens when we assign Brooks a GitHub issue

Mika breaks eligible issues into cards. The SDLC bridge checks who each card belongs to and whether it's waiting on another card. When the work is ready the bridge sends it to an available coder.

Each of the five pods runs two containers from the same image. Only one of them gets the GitHub write token.

```mermaid
---
config:
  theme: dark
---
flowchart TD
    accTitle: Inside the coder workstation
    accDescr: The SDLC bridge sends an authorized task to the publisher. Claude Code edits and tests in a temporary workspace using its model credentials. The publisher checks the result and uses its own token to publish a pull request from a fork.
    Bridge["SDLC bridge"] --> Publisher
    subgraph Pod["One coder pod"]
        Publisher["Publisher"] --> Claude["Claude Code"]
        Publisher <--> Workspace[("Disposable workspace")]
        Claude <--> Workspace
        ModelKey["Model credentials"] --> Claude
        GitKey["Fork-scoped GitHub token"] --> Publisher
    end
    Claude --> Gateway["LiteLLM"]
    Publisher --> Fork["GitHub fork and PR"]
```

The publisher prepares the repository. Claude Code gets its model credential, edits the files and runs checks. The publisher validates the result and uses its GitHub token to push to the bot's fork. Both containers work with the same temporary files. We remove the workspace after each job.

We get a result and a link to the pull request. If the agent runs out of time or hits a model usage limit, the work can go back in the queue. We still review, merge and deploy through GitOps.

All five pods use the same LiteLLM key, so they also share its usage limits. On December 16 we checked the token count from a real coding job against the count LiteLLM recorded. They matched.

## What we'd like Bram to share

If a deployment fails, we'd like another agent to be able to ask Bram to look into it. That agent may only need to know which memory limit to check. There can be quite a bit more in the pod logs than we'd want to send back to whoever asked.

| Hermes role | Agent | What we want them to do | Access |
| --- | --- | --- | --- |
| Planner | Mika | Plan work and verify completed cards. | Approved repository snapshots, GitHub context and a restricted board interface. |
| Coder | Brooks | Implement, test and prepare changes for review. | Temporary checkout, model access and a separate publisher with fork-scoped GitHub access. |
| SRE | Bram | Diagnose infrastructure problems. | Approved read-only monitoring data, with detailed findings delivered privately to the verified owner. |

In the setup we're working toward, Bram could check the monitoring data, tell the requester what kind of problem he found and suggest a next step. The verified owner would get the details privately.

The worker needs to check who's asking, which workload they're asking about and who will get the answer. Anyone can put an agent's name in a message.

## A pod can go away after it opens a pull request

If Brooks opens a pull request and the pod goes away before the board gets updated, the card can still look like it's waiting for a coder. Before we send it out again we need to check whether there's already a pull request or a change to the card.

We want to be able to see Brooks and the pending work in Hermes while Kubernetes replaces the pod. If Hermes ran the job locally in the meantime, it would be using a different set of credentials and network rules. The job needs to wait for a worker with the right access.

We have four things we want to check before we turn on another worker.

- An authorized task runs to completion and returns its result to the correct recipient.
- An unrelated agent cannot submit a task or access the worker's credentials or workspace.
- The worker can reach the services required for its role under its network policy.
- Stopping the worker leaves its work pending until it is available again.

We have five coder pods running. We still need to verify all four checks against the new design for Brooks. Mika and Bram are next on the list to move.

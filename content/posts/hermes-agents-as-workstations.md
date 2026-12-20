---
title: "One Hermes gateway, a workstation for every agent"
date: 2026-12-19
slug: "hermes-agents-as-workstations"
description: "Why we keep agent profiles in one Hermes gateway and give agents their own Kubernetes workstations, starting with our software delivery agents."
categories: ["workflows"]
tags: ["hermes agent", "kubernetes", "homelab", "ai agents", "security"]
draft: false
---

When someone joins a company, they get an identity, a job description and a workstation. Their role determines which applications they need, which systems they can access and what they are responsible for. A developer might get Git and a compiler. An SRE might get access to monitoring systems. Both can use the same company directory and communication tools while working from their own computers.

That is how we have started thinking about AI agents in our homelab. A Hermes profile defines the agent we want to work with, including its name, responsibilities and behavior. A Kubernetes pod gives the agent a workstation where it can execute tasks with its own software, files, resources and access rights.

The distinction matters because those two things have different lifecycles. If we replace a developer's laptop, we still have the same person, job and work history. Similarly, we want to be able to replace or upgrade an agent's pod while keeping its profile and task history in Hermes. When we talk to an agent, we should be able to find it by name regardless of which Kubernetes node is running its workstation.

Our coder already works this way. On December 17, we adopted the same design for every new Hermes agent, with Planner and SRE among the next workers to move. Our SRE agent has the persona Bram.

## Why we keep the profiles in Hermes

We run a shared Hermes installation because we want one place to interact with our agents. It gives us a web interface, conversation sessions, named profiles and a place to follow work on the Kanban board. We can choose a profile based on the work we want done and follow its progress from the same interface. Running a separate Hermes installation for every role would duplicate that interface, its configuration and session management.

Think of Hermes as the place where agents are registered, contacted and assigned work. The profile gives us a stable identity and a job description. Kubernetes can then manage the lifecycle of the machine that carries out the work. A change to an agent's instructions can be reviewed in Git, while an update to its workstation image or resource limits can be deployed independently.

For example, the Planner has a profile seeded into `/opt/data/profiles/planner/` when Hermes starts. There are four parts to its profile.

| File | Purpose |
| --- | --- |
| `profile.yaml` | A description of the agent and its role. |
| `SOUL.md` | Instructions for how it approaches its work and the responsibilities it has. |
| `config.yaml` | Model providers, available tools, platforms, plugins and memory settings. |
| `skills/` | Procedures for recurring work, such as splitting an intake request into implementation cards. |

We store these definitions in Kubernetes ConfigMaps. An init container copies the managed files into the Hermes data volume on startup, preserving sessions and run history. Changes to agent behavior can go through the same Git review and Argo CD deployment process as the rest of the homelab.

This gives us a useful way to define personalities and jobs. Mina is our personal assistant. Dr. Lyra handles health questions. Lumen works with the photography studio. The Planner organizes software delivery and Bram monitors infrastructure. Each needs a different collection of tools.

Hermes lets us configure those collections per platform. For instance, a profile can have more capabilities in an authenticated web session than in Discord. We discovered that an omitted platform tool list can inherit the Hermes defaults, so we explicitly configure the lists for each supported surface.

Our target design keeps the role and routing information in Hermes. The worker receives the task and the instructions it needs to perform it. The credentials and execution environment stay with the worker, and detailed private results stay within their authorized access boundary. Hermes can show that the task is running, finished or waiting for attention.

## Why we give an agent its own pod

Imagine giving every employee an account in the company directory and asking all of them to work on the same computer with one shared filesystem containing everyone's credentials. Each employee has a clearly defined job, but the programs they use may be able to access files belonging to another department.

A profile can limit the tools exposed to a model. If several profiles execute inside one container, however, the files and credentials for those profiles can still share a filesystem. An agent running a shell command, or a vulnerable tool accessing a file outside its intended directory, could potentially reach another profile's data. That is the limitation of our earlier shared-runtime design.

By giving each agent's execution environment its own pod, we can control its filesystem mounts, network access, credentials and resource limits independently. For example, a coder needs a checkout it can edit and enough memory to compile software. Bram needs access to monitoring data. The pod configurations can enforce different access rights even when both workers receive their tasks through the same Hermes gateway.

This is the architecture we are moving toward.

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

A Kubernetes Deployment gives us a repeatable way to provision these workstations. We use familiar infrastructure components to implement the analogy.

| Employee workstation | Our agent architecture |
| --- | --- |
| Employee identity and job description | Named Hermes profile and role instructions |
| Company communication and task tracking | Shared Hermes gateway, sessions and Kanban board |
| Standard workstation software | Versioned container image |
| Assigned computer | Dedicated Kubernetes pod, containing the worker and any supporting containers |
| Account permissions and approved network access | Scoped credentials, service accounts and NetworkPolicies |
| Local disk and personal files | Private persistent volumes or disposable task workspaces |

Two agents with the same job can use the same image, just as two developers can use the same laptop configuration. A role can have multiple replicas, each with its own workspace and CPU and memory limits. We can increase the number of workstations as incoming work grows without multiplying the number of Hermes profiles or interfaces.

For new workers, we plan to use dedicated service accounts, scoped credentials provisioned through External Secrets Operator and Azure Key Vault, and default-deny network policies. Persistent storage is private to the worker where state needs to survive a restart. Temporary work can use an `emptyDir` volume. Access to a shared memory service can be scoped to an agent's own memory bank.

We also keep the shared Hermes data volume out of each worker in the target design. The workstation has its own storage and can only reach the services we allow. Kubernetes pods provide the execution boundary, and carefully scoped mounts, credentials, network policies and authorization at the worker are what make that boundary effective.

## The coder is our first workstation

The coder is the pattern we already have running. An assigned GitHub issue enters our software delivery workflow. The Planner breaks eligible work into cards and the SDLC bridge checks assignments and dependencies before dispatching a card to a coder.

The coder Deployment has five replicas. Each pod runs two containers built from the same image, with different jobs and credential mounts.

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

The Claude Code container edits files and runs checks. The publisher prepares the repository, validates the result and uses its own GitHub credential to publish from the bot's fork. The coding container has its model credential. The publisher holds the GitHub write token. Both containers can work with the task's temporary files, and the workspace is removed after each task.

A completed run returns a result and a pull request link; a timeout or model usage limit can put the work back in the queue. The existing review, merge and GitOps deployment process still applies. On December 16, we verified a real coder run through LiteLLM with matching token totals in the gateway and the coder's own usage record.

Running five workstations gives us room for independent coding tasks without requiring five separate Hermes interfaces. We still have one Coder role in Hermes and one place to follow the cards. The bridge can dispatch work to the available coder pods. They use the same model gateway and image while each pod has its own files and resource limits. The gateway key is currently shared across the coder replicas, so the replicas also share its usage limits.

## Giving each role the right access

The workstation concept becomes more interesting when the jobs differ. We want Bram to investigate problems in the cluster, for example, while the coder needs enough context to change a repository and run its tests.

| Hermes role | Agent Employee | **Workstation responsibilities** | Access |
| --- | --- | --- | --- |
| Planner | Mika | Plan work and verify completed cards. | Approved repository snapshots, GitHub context and a restricted board interface. |
| Coder | Brooks | Implement, test and prepare changes for review. | Temporary checkout, model access and a separate publisher with fork-scoped GitHub access. |
| SRE | Bram | Diagnose infrastructure problems. | Approved read-only monitoring data, with detailed findings delivered privately to the verified owner. |

In the target design, another authorized agent can ask for a bounded diagnosis through the gateway. It might ask why a deployment failed. Bram chooses an appropriate check, and the requester can receive an approved cause category and suggested action, such as reviewing a memory limit. We want to keep detailed logs and private findings within the appropriate access boundary.

This requires authentication and authorization at the worker, including checking the caller, affected workload and intended recipient. An agent's name in a message has no authority on its own.

## What happens when a workstation is offline?

When an employee's workstation goes offline, we can still see their account and the work assigned to them. We want the equivalent experience in Hermes. If an agent's worker crashes or a pod is being replaced, the profile remains available and its pending work remains visible. The worker can pick up the task again when a suitable environment is ready.

Executing the task locally in Hermes would move it outside the workstation's access controls, so the gateway must leave that work pending. Kubernetes can manage the worker's restart, and the task coordinator can reconcile the job before a retry. This matters particularly for a task that may already have created a pull request or changed a work card.

Before activating each new worker, we want to verify four things:

- An authorized task runs to completion and returns its result to the correct recipient.
- An unrelated agent cannot submit a task or access the worker's credentials or workspace.
- The worker can reach the services required for its role under its network policy.
- Stopping the worker leaves its work pending until it is available again.

The coder gives us a practical starting point, and we still need to verify the full worker boundary against the new standard. The Planner and Bram migrations also remain pending at the time of writing.

When we add a new agent, we want to follow the same steps we would when onboarding an employee. Register the agent in Hermes, define its responsibilities, decide who can assign work and who can receive its results, and provision a workstation with the tools and access required for that role. Later, we can upgrade the workstation or add capacity while continuing to use the same profile and interface.

That gives us a consistent way to work with a growing collection of agents. Hermes manages the agent profiles and user experience. Kubernetes manages the individual environments where the agents do their work.

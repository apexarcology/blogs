---
title: "One model gateway for the homelab"
slug: "how-we-built-our-litellm-gateway"
date: 2026-12-15
description: "Three clients, a GPU host, and a shared LiteLLM gateway. What broke during the move, what the dashboard measures, and which lessons carry over to enterprise teams."
categories: ["workflows"]
tags: ["litellm", "homelab", "llm gateway", "observability"]
draft: true
---

The question that got us to LiteLLM was straightforward. If Open WebUI, our Hermes agents, and Hindsight all need models, how many places should we have to edit when we move one model to a different backend?

We had a GPU box serving Qwen and a separate machine running Ollama. Each app had its own model configuration. We wanted to move the serving endpoint once and see which app was keeping the hardware busy. Giving the apps one gateway solved the configuration problem. Then a successful request quietly ran with a 4,096-token context where we expected 65,536. That was the point at which the gateway became more interesting than the diagram.

## One endpoint for several kinds of model traffic

We had multiple clients and multiple ways to serve models. Open WebUI handled interactive chat. Hermes ran assistants and software delivery workflows. Hindsight generated structured memories and embedded them for search. On the other side, our GPU host served local Qwen models, Ollama served Gemma and embeddings, and selected hosted routes covered other workloads. Each client had its own configuration, which made it harder to tell who was using a model or change where a request went.

We deployed the LiteLLM proxy to Kubernetes under Argo CD. Clients use a common endpoint and request stable model aliases. LiteLLM maps those aliases to backends and uses a separate virtual key for each workload. That lets us grant a service access to a specific model list and attribute usage to the service even when several workloads use the same backend. For our local Qwen models, the GPU broker still handles model serving. LiteLLM handles access and routing in front of it. [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys)

The request path is short enough to draw on a whiteboard. Each client gets its own key. Several clients can ask for the same alias while the gateway keeps their usage separate.

```mermaid
---
config:
  theme: dark
---
flowchart TD
    accTitle: Model request flow through LiteLLM
    accDescr: OpenCode uses Chat Completions, Codex CLI uses Responses, and Claude Code uses Messages. Open WebUI, Hermes, and Hindsight share the gateway. LiteLLM routes requests to the GPU broker, Ollama, or hosted providers.
    OpenCode["OpenCode"] -->|"/v1/chat/completions"| Gateway["LiteLLM<br/>Virtual key + model alias"]
    Codex["Codex CLI"] -->|"/v1/responses"| Gateway
    Claude["Claude Code"] -->|"/v1/messages"| Gateway
    Apps["Open WebUI, Hermes, and Hindsight"] --> Gateway
    Gateway --> Broker["GPU broker<br/>Qwen"]
    Gateway --> Ollama["Ollama<br/>Gemma and embeddings"]
    Gateway --> Hosted["Hosted providers"]
```

We migrated clients in stages. Hindsight needed generation and embeddings. Open WebUI needed interactive chat. Hermes needed the appropriate model access for its default, Mina, and software delivery profiles. Moving them individually made it possible to verify each workload with its own key and narrow a regression to the client that had just moved.

## Connecting coding tools to the gateway

A coding harness connects to the LiteLLM endpoint that speaks its native protocol. The same gateway can serve all three protocols below, and each tool can use its own virtual key and a model alias that key is allowed to call.

| Client | LiteLLM route | Base URL to configure |
| --- | --- | --- |
| OpenCode with an OpenAI-compatible provider | `POST /v1/chat/completions` | `https://llm.example.com/v1` |
| Codex CLI with `wire_api = "responses"` | `POST /v1/responses` | `https://llm.example.com/v1` |
| Claude Code with Anthropic Messages | `POST /v1/messages` | `https://llm.example.com` |

The client appends the operation path. Our Hindsight embeddings also go through LiteLLM, on `POST /v1/embeddings`. [LiteLLM client setup overview](https://docs.litellm.ai/docs/proxy/client_setup/overview) · [Codex CLI setup](https://docs.litellm.ai/docs/proxy/client_setup/codex_cli) · [Claude Code setup](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)

For OpenCode, add an OpenAI-compatible provider in `opencode.jsonc`. Replace the example URL and `qwen-coder` with your gateway's URL and configured model alias. Set `LITELLM_API_KEY` in the environment to the virtual key issued for OpenCode. The model appears as `litellm/qwen-coder` in OpenCode. [OpenCode custom provider configuration](https://opencode.ai/docs/providers#custom)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "litellm": {
      "name": "LiteLLM",
      "env": ["LITELLM_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.example.com/v1"
      },
      "models": {
        "qwen-coder": {
          "name": "Qwen Coder"
        }
      }
    }
  }
}
```

A first streamed answer confirms the basic connection. Then ask the harness to read a file in a scratch project and explain it. That exercises a tool call and the follow-up turn. Check that usage landed under the intended key, and try a configured alias outside the key's allowlist to verify the access boundary.

## How authentication works

We issue each coding workload a LiteLLM virtual key with access to the model aliases it needs. OpenCode reads the key from `LITELLM_API_KEY` in the example above. Codex can read the same environment variable through its provider's `env_key` setting. Claude Code reads its gateway key through `ANTHROPIC_AUTH_TOKEN`. Each tool sends its own key as a bearer credential to the gateway. [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys) · [Codex CLI authentication](https://docs.litellm.ai/docs/proxy/client_setup/codex_cli) · [Claude Code authentication](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)

```mermaid
---
config:
  theme: dark
---
sequenceDiagram
    accTitle: LiteLLM virtual key authentication
    accDescr: A coding tool sends its virtual key and model alias. LiteLLM checks access before calling the backend with the credential configured for that route, when required.
    participant Client as Coding tool
    participant Gateway as LiteLLM
    participant Backend as Model backend
    Client->>Gateway: API request with virtual key and model alias
    Gateway->>Gateway: Validate key and check access to alias
    alt Key invalid or alias denied
        Gateway-->>Client: Reject request
    else Access allowed
        Gateway->>Backend: Forward using route credential if required
        Backend-->>Gateway: Return model output
        Gateway-->>Client: Return output and track usage by key
    end
```

LiteLLM owns upstream authentication. A hosted route can use a provider API key configured at the gateway, while a local route uses whatever authentication its backend requires. The coding tool only needs its gateway key. If we rotate that key, we update the workload's credential at the gateway and in the client environment. The backend credential has its own rotation cycle. [LiteLLM client authentication options](https://docs.litellm.ai/docs/proxy/client_setup/overview) · [LiteLLM model access rules](https://docs.litellm.ai/docs/proxy/access_management/llm)

## Teams made model access easier to reason about

Teams turned out to be one of our favorite features. We organized keys into three teams based on the work they do. Those teams are Assistant, Photography, and SDLC. A photography workflow and a coding worker can share the same gateway while keeping their own credentials and model choices. The SDLC team has a model allowlist covering the local Qwen and subscription-backed coding routes it uses. Assistant and Photography rely on their individual key allowlists. Hindsight's key is scoped to its generation and embedding models. [LiteLLM team and application model access](https://docs.litellm.ai/docs/proxy/access_management/llm)

That segmentation is handy even when one person runs the whole lab. Giving a coding workflow a new model can be a change to that workflow's access. Its model catalog can grow without changing what the assistants or photography jobs can call. In a larger organization, the same structure gives teams a way to own their credentials and model access without running a proxy per team.

### See which models your key can use

Run `GET /v1/models` with the same virtual key your coding tool uses. LiteLLM returns gateway aliases scoped to that credential. An SDLC key can list the coding routes its team and key allow. An Assistant key can return a different list, even though both requests go to the same gateway. A key set to **All Team Models** inherits the team's list. An explicit key allowlist can narrow it further. [LiteLLM team and application model access](https://docs.litellm.ai/docs/proxy/access_management/llm) · [LiteLLM model listing behavior](https://docs.litellm.ai/release_notes/v1.108.0/v1-108-0)

```sh
curl -fsS https://llm.example.com/v1/models \
  -H "Authorization: Bearer ${LITELLM_API_KEY}" |
  jq -r '.data[].id'
```

Use the returned alias as the model ID in the OpenCode provider configuration above. For a coding harness, choose a chat-capable alias and run a short tool-call test. If your expected alias is missing, check the team associated with the key and the key's model settings.

## Where the API abstraction leaked

Hindsight was our clearest compatibility test. Its generation path needs structured output, and its embedding path has to remain compatible with vectors already stored in PostgreSQL. We compared the gateway's Qwen embeddings with direct Ollama output. The test produced 1,024-dimensional vectors and cosine similarity of 1.0. Keeping the same embedding model let us change the route without re-embedding stored memories.

Generation took more work. LiteLLM translated the structured-output request to Ollama's native chat API and supplied the 65,536-token context setting. During rollout, a request had already loaded Gemma with a 4,096-token context. Ollama reused that loaded model even after a request asked for the larger window. We unloaded Gemma, verified the effective context after the gateway loaded it, and ran a retain-and-recall test. An HTTP success from the gateway alone would have missed the context problem.

## What the usage dashboard showed

The December 15 dashboard put two numbers next to each other that are easy to misread. We had moved 9.7 million tokens and the display reported $2.95. This snapshot was filtered to December 1–15.

| Dashboard metric | Reported value |
| --- | ---: |
| Requests | 1,400 |
| Successful / failed | 1,216 / 184 |
| Success rate | 86.9% |
| Tokens | 9.7 million |
| Average latency | 21.4 seconds |
| Reported spend | $2.95 |

The overview is one of the parts we like most. Seeing tokens and reported spend together makes it easy to spot a busy day, then drill down by model or key to see what drove it. A local model can account for a large share of tokens while a hosted model accounts for a large share of the displayed spend. Those are different views of the same workload. [LiteLLM spend tracking by key, user, and team](https://docs.litellm.ai/docs/proxy/virtual_keys#spend-tracking)

The dashboard also gives us a starting point for investigating those 184 failures. The aggregate doesn't tell us which failures came from client configuration, an upstream, or a deliberate access check. The same goes for the 21.4-second average. It combines workloads with different response lengths and serving paths. The useful next view is the one filtered by endpoint, model, and virtual key.

The spend number needs a similar drill-down. Our gateway assigns reference prices to local inference and can simulate per-token spend for subscription traffic. The dashboard shows fixed subscription fees separately, and this screenshot has no fixed fee recorded. To answer what we actually paid, we'd use provider invoices and subscription fees alongside our hardware and electricity costs. To answer how busy a local backend was, we'd use native measurements. Our Ollama usage observer writes its own measurements to a PostgreSQL ledger, so we can compare what the gateway attributes to a client with what the backend reports.

## What we'd build first in another homelab

We'd start with one local model, one alias, and one client key. Make the client perform its real job through the gateway. For a chat UI, check that a streamed answer reaches the browser. For a memory service, write a fact, wait for it to be processed, and find it again. Then check that the request appears under the expected key and backend. With that baseline, you can change a model route and see exactly what changes from the client's point of view.

We'd add a hosted route once a workload needed it. At that point, the usage view can help answer a concrete homelab question. Which workloads are keeping the GPU busy, and which still depend on a hosted service? We would use token counts to show volume, backend measurements to show load, and actual bills to compare cost.

## Where this maps to enterprise

| In our homelab | In an enterprise |
| --- | --- |
| Give Open WebUI, Hermes, and Hindsight their own keys and model access. | Give each application or team a credential with an owner and a model allowlist. Review access and rotate credentials as applications change. |
| Keep a stable alias while moving a client between serving endpoints. | Treat the alias as an application contract. Canary backend changes and verify streaming, tool calls, structured output, or embeddings before expanding the rollout. |
| Look up usage by key, model, and endpoint. | Use that attribution for team reporting. Reconcile metered provider charges, fixed subscriptions, and internal compute before using the numbers for chargeback. |
| Discover the smaller context window with a real retain-and-recall test. | Use workload acceptance tests alongside uptime and latency targets. A healthy proxy can still serve a response that breaks the application. |

The enterprise version also has a larger failure domain. If many applications depend on the gateway, its availability, credential lifecycle, data handling, and recovery need explicit owners. Our rollout exercised individual application paths and gave us usage attribution. High availability, tenant isolation, and enterprise-scale capacity need their own validation.

## What we'd like to try next

LiteLLM already documents a playground for comparing model responses, latency, token usage, and cost side by side. [LiteLLM Model Compare Playground](https://docs.litellm.ai/docs/proxy/model_compare_ui)

Model tuning is the feature we're looking forward to trying once it's generally available. Our first experiment would be to take a repeatable job, keep its current model and settings as the baseline, and run the same cases with a candidate configuration. For a coding workflow, we'd look at whether the result passes its checks, how long it takes, and how many tokens it uses. That would give us a way to decide whether a change is worth rolling out using the same traffic and usage questions that led us to the gateway in the first place.

What we'd carry into either environment is the same rollout habit. Give one workload an identity, prove its real operation through the gateway, and make sure you can explain the resulting usage record before moving the next one.

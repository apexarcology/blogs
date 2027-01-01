---
title: "LiteLLM as the gateway for our AI agents"
slug: "how-we-built-our-litellm-gateway"
date: 2026-12-15
description: "How we use LiteLLM to connect agents to models and MCP tools, segment access with teams and virtual keys, and learn from usage. Where Skills Hub fits into the same architecture."
categories: ["workflows"]
tags: ["litellm", "homelab", "llm gateway", "ai agents", "mcp", "agent skills", "observability"]
draft: true
---

We asked for a 65,536-token context through LiteLLM. The request went through and we got an answer back. When we checked what Ollama had loaded, Gemma was running with 4,096 tokens.

We started looking at LiteLLM because each application had its own model configuration. We had Qwen running on the GPU box and Ollama on another machine. We wanted to move a model once and have all the clients pick up the change. We also wanted to know which one was keeping the GPU busy.

We put LiteLLM in front of the models and gave each application its own virtual key. We could now see which one made a request and where it went. We still had to check the copy of Gemma running on Ollama to find out how much context we got.

## Where the requests go

We use Open WebUI for chat. Hermes runs our assistants and coding workflows. Hindsight uses a model to put together a memory and another one to generate the embedding we use to find it later. We have Qwen on the GPU host, Gemma and embeddings on Ollama and a few routes to hosted services.

We deployed the LiteLLM proxy in Kubernetes through Argo CD. The clients ask for a model by the name we give it in LiteLLM. We can point that alias at another backend and decide which keys can use it. The GPU broker still loads and serves our local Qwen models. [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys)

Two clients can ask for the same alias and we can still tell their usage apart.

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

We moved one client at a time. For Open WebUI we checked that we could get a reply back in the browser. For Hermes we had to check the models available to the default profile, Mina and our coding agents. With Hindsight we had to be able to save a memory and find it again.

## Gemma was already loaded

Hindsight still had to be able to find the memories we had in PostgreSQL. We sent the same input through LiteLLM and directly to Ollama using the same Qwen embedding model. We got 1,024 dimensions both ways and a cosine similarity of 1.0. We could leave the existing embeddings alone.

Hindsight also needs structured output. We checked the request LiteLLM sent to Ollama's native chat API. It included the 65,536 tokens we had asked for.

An earlier request had already loaded Gemma with a 4,096-token window. Ollama kept using that copy. We unloaded Gemma, let the gateway load it again and checked how much context it actually had. Then we gave Hindsight a fact to remember and asked for it back through LiteLLM.

## Connecting our coding tools

One small difference between the coding clients is where to end the URL. We include `/v1` for OpenCode and Codex. We leave it off for Claude Code. All three can use the same gateway with their own keys and model aliases.

| Client | LiteLLM route | Base URL to configure |
| --- | --- | --- |
| OpenCode with an OpenAI-compatible provider | `POST /v1/chat/completions` | `https://llm.example.com/v1` |
| Codex CLI with `wire_api = "responses"` | `POST /v1/responses` | `https://llm.example.com/v1` |
| Claude Code with Anthropic Messages | `POST /v1/messages` | `https://llm.example.com` |

The client fills in the rest of the path. Hindsight uses the same gateway for embeddings at `POST /v1/embeddings`. [LiteLLM client setup overview](https://docs.litellm.ai/docs/proxy/client_setup/overview) · [Codex CLI setup](https://docs.litellm.ai/docs/proxy/client_setup/codex_cli) · [Claude Code setup](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)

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

Once you get the first answer streaming back, ask the agent to read a file in a scratch project and explain it. Now you've tried a tool call and a second turn. Check which key LiteLLM recorded the usage under. We also want to see a request fail when we pick an alias we know exists and the key shouldn't have access to it.

## Which key goes where

OpenCode picks up its key from `LITELLM_API_KEY` in the example above. In Codex we can point the provider's `env_key` at that variable too. Claude Code uses `ANTHROPIC_AUTH_TOKEN`. Each tool sends its own virtual key as a bearer credential. [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys) · [Codex CLI authentication](https://docs.litellm.ai/docs/proxy/client_setup/codex_cli) · [Claude Code authentication](https://docs.litellm.ai/docs/proxy/client_setup/claude_code)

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

When we rotate the OpenCode key we have to update LiteLLM and the environment where we run OpenCode. The key we use to talk to a hosted model stays at the gateway and we can rotate it separately. For a local model we configure whatever authentication its server needs on that route. [LiteLLM client authentication options](https://docs.litellm.ai/docs/proxy/client_setup/overview) · [LiteLLM model access rules](https://docs.litellm.ai/docs/proxy/access_management/llm)

## Giving the coder another model to try

We have three teams in LiteLLM. Assistant and Photography each use the model lists on their individual keys. SDLC has a team list with our local Qwen models and the coding routes we use with a subscription. Hindsight gets access to the models it needs for generation and embeddings. [LiteLLM team and application model access](https://docs.litellm.ai/docs/proxy/access_management/llm)

When we want to try a new coding model we can add it to SDLC. Nothing changes in the list of models our photography jobs see.

### The list OpenCode gets

Run `GET /v1/models` with the same virtual key your coding tool uses. LiteLLM returns gateway aliases scoped to that credential. An SDLC key can list the coding routes its team and key allow. An Assistant key can return a different list, even though both requests go to the same gateway. A key set to **All Team Models** inherits the team's list. An explicit key allowlist can narrow it further. [LiteLLM team and application model access](https://docs.litellm.ai/docs/proxy/access_management/llm) · [LiteLLM model listing behavior](https://docs.litellm.ai/release_notes/v1.108.0/v1-108-0)

```sh
curl -fsS https://llm.example.com/v1/models \
  -H "Authorization: Bearer ${LITELLM_API_KEY}" |
  jq -r '.data[].id'
```

Use an alias from that list in the OpenCode example. Pick one that supports chat and try a tool call. If the model you just added is missing, check which team the key belongs to and whether the key has a list of its own.

## What the $2.95 on our dashboard included

On December 15 we pulled up the first half of the month in LiteLLM. The gateway had counted 9.7 million tokens and showed $2.95 in spend.

That same day we tried Claude Code through our subscription. LiteLLM counted the tokens and put down $0 for those requests.

| Dashboard metric | Reported value |
| --- | ---: |
| Requests | 1,400 |
| Successful / failed | 1,216 / 184 |
| Success rate | 86.9% |
| Tokens | 9.7 million |
| Average latency | 21.4 seconds |
| Reported spend | $2.95 |

Some of the tokens we're counting are from models running on our own GPU. We give those models a reference price so we can estimate what a hosted service would charge us for the same work. So a request that never left the homelab could add to the $2.95 while the one that used our subscription added nothing. [LiteLLM spend tracking by key, user, and team](https://docs.litellm.ai/docs/proxy/virtual_keys#spend-tracking)

At $0 a request, the coder could hit the subscription limit and still have its entire LiteLLM budget left. That's why we also use rate limits and the coder's own counters.

The 184 failed requests need a closer look too. For example, if we ask for a model a key shouldn't be allowed to use, we want that request to fail. We'd have to go through the requests by endpoint, model and key to separate our own checks from a client we set up wrong or a problem at the other end. We haven't done that breakdown. The 21.4-second average also mixes short and long replies from different servers.

For Ollama we have a second record. An observer writes usage to a PostgreSQL ledger. We still have to line up the dates, jobs and models and look for gaps on both sides. To work out what we actually paid we'd need the provider invoices, subscription fees, hardware costs and electricity bill.

On December 16 we picked one Claude Code job and looked it up in the coder's records. Then we checked the SDLC key in LiteLLM for the same run. The token counts matched. The coder's record gave us the job that went with those tokens.

## Assigning a GitHub issue can start a job

Our planner needs to look up GitHub issues. One of the fields we'd like it to leave alone is the assignee. In our homelab, assigning certain issues to the bot starts work on them.

GitHub is one of the Model Context Protocol (MCP) servers we put behind LiteLLM. The agents connect to the same Streamable HTTP endpoint at `/mcp` with the virtual keys they use for the models. LiteLLM checks the key when it lists the tools and again when the agent calls one. The service at the other end still checks its own credential. [LiteLLM MCP overview](https://docs.litellm.ai/docs/mcp) · [MCP permission management](https://docs.litellm.ai/docs/mcp_control)

Here are three servers we have set up.

| MCP server | Who can use it | What we expose |
| --- | --- | --- |
| Google Health | Dr. Lyra's key | Read-only health measurements, such as steps and sleep |
| GitHub | SDLC planner and coder keys | Repository and issue information, plus selected issue and comment operations |
| Home Assistant | Owner test key | Selected read-only context tools, currently being validated |

On December 14 we asked for the tools at `/mcp` with Dr. Lyra's key. The Google Health tools showed up. We sent the same request with the OpenCode key and none of the health tools came back. The health server runs inside the cluster and accepts connections from the gateway.

Two days later the planner's key listed all 14 GitHub tools we had approved. We still have to connect the remaining coding clients. So far we've checked which tools these keys can see.

We left the assignment parameter out of the issue operations we allow. GitHub checks which repositories the server's credential can reach. That still leaves us responsible for what the planner can do inside a repository it can already read.

### The key with an empty list

We had left the MCP server list blank on a key we hadn't set up for tools. That key could inherit its team's servers. Adding a server to the team could give it to that agent too.

On December 16 we enabled this setting in LiteLLM 1.112.2.

```yaml
general_settings:
  require_key_mcp_access_defined: true
```

Now we give each key an explicit list and configure the team permissions as well. That lets the planner and coder share the SDLC models and get different tools. Public server grants are disabled.

It matters which key we use to check this. With the administrator key we can see every server. We have to ask again with the key we're going to give the agent. [MCP key inheritance and access groups](https://docs.litellm.ai/docs/mcp_control)

The grants live in Git next to the gateway configuration. A script reads that file and applies the changes through LiteLLM's management API. If we remove a server from the file, the script takes the grant off the key the next time it runs. The key itself stays out of Git.

## Where we'd try Skills Hub

Say we change how far back Bram, our SRE agent, should look when a pod keeps restarting. He can still use the same monitoring tool. How do we get him the updated instructions?

We already keep those steps in Git. We could put the instructions for investigating the alert in a `SKILL.md` file along with the scripts, templates and reference material Bram needs. An MCP tool would let him check the restart count.

LiteLLM's Skills Hub can sync those files from Git. Starting with version 1.110 it also supports ZIP uploads, imports, administrator review, version history and download records. [Skills Gateway](https://docs.litellm.ai/docs/skills_gateway) · [Skills Hub dashboard](https://docs.litellm.ai/docs/skills_gateway/dashboard)

The model and MCP routes are running here today. The dotted line to Skills Hub is the part we'd like to try.

```mermaid
---
config:
  theme: dark
---
flowchart TD
    accTitle: Shared LiteLLM gateway for models, tools and skills
    accDescr: Each agent connects to LiteLLM using its own virtual key. The gateway routes model requests, grants access to MCP tools and distributes skills available to the agent. Skills Hub is the proposed extension to our deployment.
    Planner["Planner<br/>SDLC key"] --> Gateway
    Lyra["Health assistant<br/>Assistant key"] --> Gateway
    Lumen["Photography agent<br/>Photography key"] --> Gateway
    Gateway["LiteLLM<br/>Teams and virtual keys"] --> Models["Model catalog<br/>Local and hosted inference"]
    Gateway --> MCP["MCP gateway<br/>Authorized tools"]
    Gateway -.-> Skills["Skills Hub<br/>Approved skill packages"]
    Gateway --> Usage["Usage and request logs"]
```

The first thing we'd check with a test skill is who can download it. A new skill goes into the public marketplace by default, even if it came from a private Git repository. For a runbook we'd change the visibility, give the team and worker key access and try downloading it with that key. If both have lists the skill has to be on both. [Control access to skills](https://docs.litellm.ai/docs/skills_gateway/access)

Then we'd take the grant off the key and try again. Even if the second download fails, Bram still has the first copy. We'd have to roll out the replacement to workers that already installed it. Script changes would still go through Git review, and each worker would keep its own tool permissions.

Our planner breaks issues into cards and our coder works on them in a temporary checkout. They could share the model and the GitHub lookup tool. We'd give the planner the steps for breaking an issue into cards and the coder the steps for reviewing code. We could change either procedure without touching the GitHub server or the model.

## When the GPU is still busy

If a card is taking longer than usual, we can start with the key and look up which model the coder has been calling. LiteLLM adds that usage to the team's total. We can put a budget on the team and a separate one on the key, along with limits on requests and tokens per minute. [LiteLLM identities and tenancy](https://docs.litellm.ai/docs/proxy/identities_and_budgets)

| What we want to know | What we'd check |
| --- | --- |
| Which job is keeping the GPU busy? | Check input and output tokens by key, team and model against GPU usage on the host for the same period. |
| Did the new model finish the job sooner? | Check the tests and tool calls, then compare time and tokens for each completed card. |
| Is the coder asking for the same thing over and over? | Match request times, errors and retries to the agent's run. |
| How much work did we move off a hosted model? | Compare local and hosted tokens with server usage and the provider's bill. |
| Did Bram use the updated runbook? | Compare the version he downloaded with the one his worker ran and check the result of the investigation. |

Skills Hub could tell us which version Bram downloaded. We'd still need his worker's record to see whether he used it on that alert and what he found. [Skills Hub download tracking](https://docs.litellm.ai/blog/skills-gateway)

For a retry loop we can start with the counts, timing, spend and errors LiteLLM logs for the key. Saving the prompts and replies is optional. [LiteLLM UI logs](https://docs.litellm.ai/docs/proxy/ui_logs)

## Moving one application at a time

If we were setting this up again, we'd start with one local model, one alias and a key for the first client. With Open WebUI we'd check that the answer streams back to the browser. With Hindsight we'd give it something to remember and wait for the worker to finish before asking for it back. Then we'd check which key and model showed up in LiteLLM.

The next time we move that alias we can leave the client alone and send the same job through again. For a hosted model we'd also check what moved off the GPU and what showed up on the bill.

### If another team shared our gateway

Suppose another team started using the same alias we use for chat. Before we moved everyone over, we'd try the new server with one client and run each team's checks. A reply streaming back in Open WebUI wouldn't tell us whether Hindsight could read its JSON, whether the embeddings still matched or whether Brooks could call a tool.

Someone would need to know which applications use that alias, who rotates their keys and who can read the logs. We'd also have to agree on who restores the gateway if it goes down. We haven't tested losing an instance, separating customers at that scale or how much traffic this setup can take.

If two teams share a GPU and a subscription, we'd also have to agree on how to split the bill. We could give them both an accurate token count and still have that question open.

## Timing the same card twice

LiteLLM has a [playground](https://docs.litellm.ai/docs/proxy/model_compare_ui) where we can put two answers side by side and see how long each one took, how many tokens it used and the cost LiteLLM reported.

Once model tuning is generally available, we'd like to give the coder the same cards twice. We'd keep the current settings for one run and try the new ones for the other. We'd run the checks on both sets of changes and see how long we waited and how many tokens we used.

What I'd like to do is open a pull request and see what it cost us to get that change through review.

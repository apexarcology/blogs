---
title: "What we learned using Hindsight for agent memory"
date: 2026-12-14
slug: "shared-agent-memory-with-hindsight"
description: "A retrospective on sharing memory across Claude Code and Codex, dealing with stale recall, and keeping a self-hosted memory service recoverable."
categories: ["workflows"]
tags: ["agent memory", "hindsight", "homelab", "mcp"]
draft: true
---

While working on this post in Codex, we asked Hindsight what it remembered about running Hindsight. We got back a recovery runbook and a note Claude Code had written about why we pinned an older version. A little further down was the record of the upgrade that let us remove the pin.

If we'd stopped at the first note we would have had a pretty good explanation for a pin we no longer had. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade and migration ownership](https://github.com/apexarcology/homelab/pull/204) · [Recovery runbook](https://github.com/apexarcology/homelab/pull/328)

## Why we pinned Hindsight

During the 1.3.0 rollout the new image tried to use a column that didn't exist in the database yet. We went back to 1.2.1. When we upgraded again, we had the Kubernetes deployment run the migrations at startup.

We could have opened the manifest and seen who runs the migrations today. The note from Claude Code gave Codex the reason we set it up that way and the pull request to check. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade record](https://github.com/apexarcology/homelab/pull/204)

## Getting Claude Code and Codex to share their notes

Both clients connect to the same `coding-assistant` bank over MCP. When Claude Code saves something about the homelab, it tags the note with `repo:homelab` and records who wrote it. Codex can then ask for everything we have on that repo. We put the same instructions in both clients so we don't have to explain how to do this each time we start a session. Mina, our Hermes assistant, has a bank of her own. [Client setup](https://github.com/apexarcology/homelab/blob/6d80e6a/scripts/configure-hindsight-clients.sh) · [Mina operations notes](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hermes-mina.md#memory-bank)

We ask both agents to keep the details we'd otherwise have to dig through Git history to find again. What failed, what fixed it and where did we check it? We also keep repo conventions there and leave credentials out.

## The pin still came up first

The note about pinning 1.2.1 ranked higher than the one about the upgrade. Both were right when we wrote them. If the next agent only read the first one, it could easily get the migration instructions wrong. We now put the date and a link to the change in the note, spell out which earlier decision it replaces and check the repo before we act on it. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade record](https://github.com/apexarcology/homelab/pull/204)

We've also had to pay attention to what we're asking Hindsight to look through. A repo search includes notes with that repo's tag and notes with no tags at all. Say we save a preference we want to use everywhere and the only tag on it is the name of the agent that wrote it. It has a tag. A search scoped to the homelab can miss it. We drop the repo filter for questions that span projects. [Client instructions](https://github.com/apexarcology/homelab/blob/6d80e6a/scripts/configure-hindsight-clients.sh) · [Hindsight recall documentation](https://hindsight.ai/oss/developer/api/recall)

## What we lost in November

In an early trial we copied 78,001 memories from 29 banks into Mina's bank. When we went back later that month to look for them, we couldn't find the copies, the original banks or the migration backups. The database had started empty on November 10. We couldn't find another copy to restore from. [Incident record](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hermes-mina.md#memory-bank)

## What we check when we upgrade

Our runbook now has us decode the database dump and compare the row counts before and after we roll out the change. That tells us we can read the backup and gives us a count to check against.

We also create a disposable bank, give Hindsight a new fact and ask for it back. We need the worker to process the write and the search to find it. [Upgrade runbook](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hindsight-upgrade-1.3.0.md)

When we moved Hindsight behind LiteLLM we checked the embeddings against Ollama directly. We got the same 1,024 dimensions and a cosine similarity of 1.0.

Then we checked the context Gemma was using. We had asked for 65,536 tokens. Ollama had already loaded Gemma with 4,096 and kept using that copy. We unloaded it, let the gateway load it again, verified the window and ran retain and recall through the gateway. [Gateway migration results](https://github.com/apexarcology/homelab/blob/f3fa008/docs/operations/ai-gateway-migration.md) · [Live verification](https://github.com/apexarcology/homelab/pull/425)

We still use Hindsight. When we start a fresh session in Codex, we can pick up something Claude Code was working on without having to walk through the whole incident again. We still open the pull request to see what we ended up doing.

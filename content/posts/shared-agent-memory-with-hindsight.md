---
title: "What we learned using Hindsight for agent memory"
date: 2026-12-14
slug: "shared-agent-memory-with-hindsight"
description: "A retrospective on sharing memory across Claude Code and Codex, dealing with stale recall, and keeping a self-hosted memory service recoverable."
categories: ["workflows"]
tags: ["agent memory", "hindsight", "homelab", "mcp"]
draft: true
---

While putting this retrospective together in Codex, we asked Hindsight what it remembered about operating Hindsight. It surfaced a recovery runbook and a Claude Code note explaining why we had pinned an older release. It also surfaced the later decision that superseded the pin. One search recovered an incident we might have had to reconstruct from Git history. It also gave us two answers to the same operational question.

That has been the trade-off of shared agent memory for us. Claude Code and Codex can pick up decisions from each other's sessions. We still have to check which decisions apply today. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade and migration ownership](https://github.com/apexarcology/homelab/pull/204) · [Recovery runbook](https://github.com/apexarcology/homelab/pull/328)

## What worked well

The biggest win has been preserving the **reason** for a decision. A manifest can tell us that the Kubernetes deployment runs database migrations at startup. Memory can tell us why we gave it that job. During the 1.3.0 rollout, the new image expected a database column that did not exist yet. We pinned back to 1.2.1, then moved forward with the Kubernetes deployment explicitly owning schema migrations. A short memory that names the failure, the decision, and the pull request gives the next agent a place to start. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade record](https://github.com/apexarcology/homelab/pull/204)

The shared bank made those notes portable. Claude Code and Codex connect over MCP to the same `coding-assistant` bank. When either client retains a homelab lesson, it adds a `repo:homelab` tag and records which agent wrote it. Both clients can recall by repository, even if the other client wrote the note. We put the same convention in both clients' instruction files so it carries over to new sessions. We keep Mina, our Hermes assistant, on its own bank. [Client setup](https://github.com/apexarcology/homelab/blob/6d80e6a/scripts/configure-hindsight-clients.sh) · [Mina operations notes](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hermes-mina.md#memory-bank)

In practice, the notes worth keeping are easy to recognize. A repo convention that will come up again, a surprising failure with a verified fix, or a decision whose rationale is buried in a long pull request can save real digging. We ask the agents to retain that kind of durable knowledge and keep credentials out of the bank.

## What was rough

**A good match can be out of date.** The older version-pin note ranked above the note about the completed upgrade when we researched this post. Both were accurate descriptions of their moment. An agent that stopped after the first result could have walked away with the wrong answer about who runs migrations. Dates, links to changes, and explicit wording about which decision supersedes which give the next session enough information to resolve that. We check current operational claims against the repo before acting on them. [Version pin](https://github.com/apexarcology/homelab/pull/203) · [Upgrade record](https://github.com/apexarcology/homelab/pull/204)

**A relevant memory can fall outside the search.** Our default repository query matches the repo tag and fully untagged memories. A global preference tagged only with the writer's agent label is still tagged, so a repo-only query can miss it. We drop the repo filter when the question spans projects. That detail matters because an empty recall can come from the query scope even when the fact is in the bank. [Client instructions](https://github.com/apexarcology/homelab/blob/6d80e6a/scripts/configure-hindsight-clients.sh) · [Hindsight recall documentation](https://hindsight.ai/oss/developer/api/recall)

**A shared service can lose shared history.** An early trial copied 78,001 memories from 29 banks into Mina's bank. When we investigated later that month, the copied history, original banks, and migration backups were gone. The database had started empty on November 10, and we found no other copy. That was a loss in our deployment. The amount we had ingested said nothing about how much we could recover. [Incident record](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hermes-mina.md#memory-bank)

## What we learned

**Write for the next person or agent to verify.** A note that includes the symptom, the fix, and where it was verified is more useful than a broad summary of a session. When a decision changes, the new note should say so plainly. Hindsight can get us to the right pull request faster. The pull request, manifest, or runbook gives us something we can inspect before changing the system.

**Check recovery and the full memory path.** Our upgrade runbook now calls for decoding the database dump, comparing row counts before and after rollout, and retaining and recalling a fresh fact in a disposable bank. Decoding the dump checks that the archive can be read. The count comparison checks for unexpected loss during the upgrade. The retain-and-recall test checks that the worker can process a write and that search can find it. [Upgrade runbook](https://github.com/apexarcology/homelab/blob/a0a4e41/docs/operations/hindsight-upgrade-1.3.0.md)

**Verify what the model backend actually does.** When we moved Hindsight behind LiteLLM, the embedding test still returned 1,024 dimensions and cosine similarity of 1.0 against direct Ollama output. Generation had a wrinkle. Ollama had already loaded Gemma with a 4,096-token context and kept reusing it after the gateway requested 65,536. We unloaded the model, verified the context after the gateway loaded it, then ran retain and recall through the new route. [Gateway migration results](https://github.com/apexarcology/homelab/blob/f3fa008/docs/operations/ai-gateway-migration.md) · [Live verification](https://github.com/apexarcology/homelab/pull/425)

We still use Hindsight because a fresh session can ask why something was done and find the evidence without us retelling the whole story. The most useful memory in this retrospective did exactly that. It pointed us to a failed rollout, a corrective change, and the record of which one to trust today.

---
title: "Qwen4 35B-A3B on an Intel Arc B70: speed, stability, and the fence problem"
date: 2026-12-05
description: "Two days of benchmarks put a 35B-A3B MoE on our 32 GB Intel card. It held ~37 tok/s, wedged the GPU once, and could not stop wrapping answers in Markdown fences."
categories: ["benchmarks"]
tags: ["qwen4", "intel arc", "llama.cpp", "benchmarks"]
draft: false
---

We gave Qwen4 35B-A3B a weekend on Heavyarms — our Ryzen 7 5800X box with a 32 GB Intel Arc Pro B70 — and asked it three questions: how fast does it actually run, does it destabilize the host, and does it behave when we ask for machine-readable output. The short answers: about 37 tokens per second, yes it wedged the GPU once, and no, it will not stop wrapping JSON in Markdown fences.

## The setup

Qwen4 35B-A3B is a mixture-of-experts model with about 3B active parameters. The community Q4_K_M GGUF conversion is 30.64 GiB across three shards, verified by SHA-256 before anything ran. It does not fit entirely on the card: the trial served it through llama.cpp (pinned at b13002) on the Vulkan backend with 4K context, one slot, six CPU threads, per-layer tensors offloaded to system RAM, and thinking disabled.

For comparison, the incumbent on the same machine is Qwen3.8 27B served through vLLM on XPU: GPTQ-INT4, 64K context, three MTP speculative tokens. These are two different serving stacks, quantizations, and context settings — the comparison is between deployed profiles, not architectures in the abstract.

## Speed: close enough to be usable

Six streaming requests each, temperature zero, 256 generated tokens, measured twice on consecutive days:

| Profile | Dec 4 | Dec 5 |
| --- | ---: | ---: |
| Qwen4 35B-A3B Q4_K_M · llama.cpp Vulkan | 37.08 tok/s | 37.01 tok/s |
| Qwen3.8 27B GPTQ-INT4 MTP · vLLM XPU | 40.16 tok/s | 40.43 tok/s |

Qwen4 lands 7.7–8.5% behind the vLLM deployment, and the number repeated within 0.2% across days. For a chat-scale model that is perfectly workable — you feel the gap next to speculative decoding, but it is not a wall. First-token latency was the rougher edge: 2.59 seconds on the first long prompt before the prefix cache kicked in, then under 0.1 seconds on repeats.

## Stability: one wedged GPU, then a fix

The honest part of the story. After the first trial completed successfully, restarting production vLLM caused the Intel `xe` driver to declare the card wedged. The host needed a reboot. The cause was never established — the trial was text-only on Vulkan, so it does not match the earlier vision-trial failure pattern.

With GuC 70.83.0 retained and PCI autosuspend disabled, three short switch cycles and one loaded cycle passed, and the follow-up maintenance restored production without new faults. Qwen4 then shipped as a selectable profile in the GPU broker with six automatic transitions passing. The lesson is not "Vulkan on Intel is flaky" but "never make a GPU-switching path automatic without rehearsing the recovery."

## Behavior: smart where it counts, sloppy on contracts

The December 5 output-scenario run gave Qwen4 twelve tasks — coding fixtures, strict JSON, evidence-vs-invention checks, exact output contracts, parallel tool calls, and four writing prompts — two answers each at fixed seeds. No retries, no repairs, no edits. Only one of sixteen objective answers satisfied every mechanical check, and the mean per-task check fraction was 41.99%. That sounds brutal, and the caveat matters: the metric is dominated by formatting failures, not by wrong answers.

Three patterns stood out:

**It cannot stop adding fences.** All 32 coding fixtures passed with their inputs preserved — the code was correct every time — but every answer wrapped it in Markdown fences, failing the code-only contract. All eight strict-JSON answers failed parsing the same way: the payloads were right (correct totals, correct keys, two-decimal strings), but ` ```json ` around them is not valid JSON. The invoice scenario is the clearest example: both seeds produced a byte-identical, arithmetically perfect object that a parser would reject.

**It follows contracts when the contract is short.** On the exact-checklist task — six lines, fixed prefixes, a five-to-nine-word limit, two banned words — one of two answers passed all fourteen checks, and the other missed by exactly one word. Short, enumerable constraints are its strong suit.

**It under-calls tools.** Asked for two `get_weather` calls in one response, both seeds emitted one call for Chicago and stopped. The parallel-tool-call request flag was unspecified in that run, so this measures the deployed model-and-runtime defaults rather than isolating the model's intrinsic ability — but it is the behavior our stack actually exhibited.

## What we took away

- A 35B-A3B MoE fits a 32 GB Intel card and serves at usable speed through llama.cpp Vulkan, even with per-layer tensors spilling to system RAM. The active-parameter count is doing real work here.
- Strict-output contracts are where local models fail in practice, and they fail on formatting, not reasoning. If you are building agents on a model like this, the parser has to tolerate fences, or the pipeline needs a repair step — and you should budget for that instead of being surprised by it.
- The GPU-switching failure is the most valuable finding. It cost a reboot, forced a driver-config fix, and produced a repeatable switch procedure. Benchmarks that include operational stress find things clean benchmarks never will.

Qwen3.8 has not yet answered these prompts, and the blind side-by-side preference review is still pending. This post is about how Qwen4 behaved — not about who wins.
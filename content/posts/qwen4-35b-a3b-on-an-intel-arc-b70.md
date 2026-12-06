---
title: "Qwen4 35B-A3B on an Intel Arc B70: what 37 tok/s of local MoE feels like"
date: 2026-12-05
description: "A 35B mixture-of-experts model on a 32 GB Intel card: decode rates measured two days running, first-token behavior, memory fit, and the task checks that came with it."
categories: ["benchmarks"]
tags: ["qwen4", "intel arc", "llama.cpp", "benchmarks"]
draft: false
---

Qwen4 35B-A3B is a mixture-of-experts model with roughly 3B active parameters. We put it on Heavyarms — our Ryzen 7 5800X box with a 32 GB Intel Arc Pro B70 — to answer one question: does a model this size serve at a speed people will actually use, on hardware most of us own? The answer from two days of measurements: about 37 tokens per second, remarkably repeatable, with first-token latency that behaves like a much smaller model once the prompt cache warms.

## The setup

The community Q4_K_M GGUF conversion is 30.64 GiB across three shards, SHA-256 verified. It is larger than the card's VRAM, so the serving profile splits it: llama.cpp (pinned at b13002) on the Vulkan backend, 4K context, one slot, six CPU threads, per-layer tensors in system RAM, thinking disabled. During decoding we observed about 19.8 GiB resident in VRAM — the model fits on the card with room to spare once the offloaded layers are accounted for.

The comparison point is the incumbent on the same machine: Qwen3.8 27B served through vLLM on XPU, GPTQ-INT4, 64K context, three MTP speculative tokens. Two different stacks, quantizations and context sizes — this compares deployed profiles, not architectures in the abstract. But it is the deployment Qwen4 has to earn its place next to.

## Decode: 37 tok/s, and it means it

Six streaming requests each — three short prompts, three long — at temperature zero with 256 generated tokens, measured on consecutive days:

| Profile | Dec 4 | Dec 5 |
| --- | ---: | ---: |
| Qwen4 35B-A3B Q4_K_M · llama.cpp Vulkan | 37.08 tok/s | 37.01 tok/s |
| Qwen3.8 27B GPTQ-INT4 MTP · vLLM XPU | 40.16 tok/s | 40.43 tok/s |

The number that stands out is not the rate but the variance. Qwen4's per-request range on December 5 was 36.50–37.42 tok/s, and the two-day average moved by 0.19%. A 35B model with per-layer tensors spilling to system RAM is doing more memory traffic than a fully-resident 27B — and it still holds decode within 8% of a vLLM deployment that has speculative decoding working in its favor. The MoE structure is earning its keep: with ~3B active parameters, most of the 35B never touches the critical path per token.

Short versus long prompts barely matter either: 37.30 tok/s on 57-token prompts versus 36.73 on 1,381-token prompts. Decode is insensitive to context depth in this range, which is what you want from a chat workload.

## First token: the cache does the heavy lifting

This is where the profile gets genuinely good. On the long prompt (1,381 tokens), the first uncached request took 2.16 seconds to first token. The two repeats — with prefix cache reuse — took **0.098 seconds each**. The short prompt settled at 0.098–0.136 seconds.

Sub-100ms first token on a kilobyte-scale prompt means the perceived latency of this deployment is dominated by decode, not prefill. For interactive use — the kind where a human is watching the first character appear — that is the difference between "fast local model" and "cloud-like." The 2.2-second cold prefill is a one-time cost per prompt shape, and the broker's idle-unload policy (models stay loaded for two hours) means it is usually paid long before anyone asks.

For reference, the vLLM baseline's long-prompt first tokens ran 0.85–0.90 seconds uncached — Qwen4's warm-cache numbers beat it; its cold number is the price of the smaller context window and the Vulkan stack.

## What the model did with the tokens

Speed is only half of "how it behaved." The December 5 scenario suite gave Qwen4 twelve tasks — coding fixtures, strict JSON, evidence checks, exact output contracts, tool calls, writing prompts — two answers each at fixed seeds, no retries.

On the substance, it was strong. All 32 coding fixtures passed with inputs preserved — interval merging, stable event deduplication, correct every time. Arithmetic, a 13-case `is_prime` implementation, and structured weather tool calls all passed on both benchmark days. On the exact-checklist task (six lines, fixed prefixes, word-count limits, banned words), one of two answers passed all fourteen checks and the other missed by a single word. Short, enumerable constraints are clearly its home turf.

The weak spot was packaging, not reasoning: every strict-JSON answer was arithmetically and structurally correct but wrapped in Markdown fences, which a parser rejects. One line of fence-stripping in the client recovers all of it — worth knowing before you build on it, but not a model-intelligence problem.

## Takeaway

A 35B-A3B MoE runs on a 32 GB Intel Arc card at ~37 tok/s decode with sub-100ms warm first-token latency, within 8% of a speculative-decoding vLLM deployment, and the number repeats to within a fifth of a percent across days. If you are evaluating local models on hardware you already own, Qwen4 at Q4_K_M is a credible chat-scale deployment today — the MoE architecture is exactly what makes a 30 GiB model feel like a 3B one on the critical path.

Qwen3.8 has not yet answered the scenario suite, and the blind preference review is pending — so this is a performance report on Qwen4, not a verdict on the matchup.
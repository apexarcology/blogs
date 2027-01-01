---
title: "Qwen4 35B-A3B review on the Intel Arc Pro B70"
slug: "qwen4-35b-a3b-review-on-the-intel-arc-pro-b70"
aliases:
  - "/posts/2026/12/qwen4-35b-a3b-on-an-intel-arc-b70/"
date: 2026-12-05
description: "Qwen4 gave us the right values on every strict JSON task. Our parser rejected every reply. Here's what we ran on Heavyarms and what we changed in the client."
categories: ["benchmarks"]
tags: ["qwen4", "intel arc", "llama.cpp", "benchmarks"]
draft: false
---

We asked Qwen4 for a JSON object. If I read the replies in chat, every one of them looks right. The fields are there and the numbers add up.

Our parser rejected every one of them.

Qwen4 put Markdown fences around each object. It took one line in the client to strip them off. Every one of those replies went through.

We already had [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) on Heavyarms, our Ryzen 7 5800X box with a 32 GB Intel Arc Pro B70. On December 4 and 5, 2026, we tried Qwen4 35B-A3B on the same machine with llama.cpp. We got about 37 tokens a second with some of the model in system RAM.

## The three files we downloaded

| Item | Details |
| --- | --- |
| Exact model / variant | [Qwen4 35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (published by Qwen), mixture-of-experts; base/instruct split not recorded in the run notes |
| Model revision | Not recorded in the run notes |
| Architecture / parameters | MoE: ~35B total, ~3B active per token |
| Tested artifact | Community Q4_K_M GGUF conversion ([ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)), 3 shards, SHA-256 verified |
| Download size | 30.64 GiB (binary GiB) |
| Inputs and outputs | Advertised: text, images, video (natively multimodal); tested: text only |
| Context | Configured 4K; publisher maximum 1M tokens (1,048,576); longest input tested 1,381 tokens |
| License | Apache 2.0 (per the [Hugging Face model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)) |
| Local availability | Community GGUF download ([ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)); no account required |

## How much of Qwen4 ended up on the card

| Configuration | Evidence | Memory and context | Experience |
| --- | --- | --- | --- |
| AMD Ryzen 7 5800X + 32 GB Intel Arc Pro B70 ("Heavyarms"), offloaded layers in system RAM | Measured | 30.64 GiB artifact > 32 GB VRAM, so the model splits across VRAM and system RAM; ~19.8 GiB resident in VRAM at decode; 4K context | ~37 tok/s decode, sub-100 ms warm first token, within 8% of the vLLM baseline on the same box |

The B70 is rated at 32 GB and the GGUF comes to 30.64 GiB. Convert that to decimal and we're at about 32.9 GB for the files alone. We still need room for the OS, Vulkan and the KV cache.

With a 4K window we had about 19.8 GiB in VRAM while Qwen4 was answering. We kept some of the tensors in system RAM. We haven't tried a smaller card. If we move more layers over to the CPU, the speed of that memory will matter more for each token we generate.

## Two days on Heavyarms

| Setting | Value |
| --- | --- |
| CPU / GPU / memory | AMD Ryzen 7 5800X; Intel Arc Pro B70, 32 GB VRAM; offloaded layers in system RAM (size not recorded) |
| OS / driver | Not recorded in the run notes |
| Runtime / backend | llama.cpp pinned at b13002, Vulkan backend |
| Model / quantization | Qwen4 35B-A3B, community Q4_K_M GGUF, 3 shards |
| Context / cache | 4K configured context; prompt (prefix) cache enabled; longest input 1,381 tokens |
| Acceleration | Per-layer tensors offloaded to system RAM; 6 CPU threads; one slot |
| Generation | Temperature 0; 256 generated tokens; fixed seeds for the scenario suite; top-p/top-k not recorded |
| Prompt format | Thinking disabled; chat template not recorded |
| Workload | Single user; six streaming requests per day (three short at 57 tokens, three long at 1,381); tools used in the scenario suite |
| Procedure | Cold vs. warm distinguished (first uncached request vs. cached repeats); measured on consecutive days, Dec 4 and Dec 5; per-request values reported as day averages and ranges |

## The checks we ran before handing off the result

On December 5 we gave Qwen4 twelve tasks covering code, JSON, evidence checks, exact output requirements, tool calls and writing. We asked for two answers to each task with fixed seeds and no retries. We ran the code, checked the weather calls against the tool's schema and gave the JSON replies to the parser.

| Task | Test and success criterion | Result | Why it matters |
| --- | --- | --- | --- |
| Coding fixtures | 32 executable fixtures (interval merging, stable event deduplication, …); output correct and inputs preserved | 32/32 passed, both benchmark days | We could use the result and keep the original inputs |
| Arithmetic / small code | 13-case `is_prime` implementation; each case must return the right boolean | 13/13 passed, both days | We ran all 13 cases on each day |
| Structured tool calls | Weather tool calls against a fixed schema; call must be well-formed | Passed on both days | We checked the call against the weather tool's schema |
| Exact output contract | Six-line checklist: fixed prefixes, word-count limits, banned words; all 14 checks must pass | 1 of 2 answers passed all 14; the other missed by a single word | One word was enough to fail a check |
| Strict JSON | Output must parse; fields arithmetically and structurally correct | Content correct, but wrapped in Markdown fences — parser rejected it | We had to strip the fences before parsing |
| Evidence checks / writing | Part of the twelve-task suite | Per-task results not broken out in the run notes; overall read: strong | — |

### Merging intervals without changing the originals

One of the jobs was to merge overlapping intervals. Say I want to use the original intervals again after I get the merged list back. I need to check both lists.

The function merged the intervals and left the original list alone.

All 32 coding fixtures passed both days. These examples come from our run notes. We have the prompts in the raw results, and the notes summarize what we got back.

### One word on a six-line checklist

For another task we asked for a six-line checklist. We checked the beginning of each line, counted the words and looked for words we'd asked it to leave out.

One answer passed all 14 checks. The other missed by a word.

Taking the fences off the JSON was easy enough. With the checklist I'd still have to decide which word to take out.

## Speed and resource use

| Metric | Measured result | Conditions |
| --- | --- | --- |
| Cold model load | Not measured | Loading time not captured in the run notes |
| Time to first token | Cold 2.16 s (1,381-token prompt); warm 0.098 s repeats; 0.098–0.136 s on the 57-token prompt | First uncached request vs. prefix-cache repeats; streaming |
| Prompt processing | Not measured directly (~640 input tok/s is implied by the 2.16 s cold prefill of 1,381 tokens) | 1,381-token prompt; uncached |
| Generation speed | 37.01–37.08 tok/s day averages; per-request range 36.50–37.42 tok/s (Dec 5); 37.30 at 57-token input vs. 36.73 at 1,381 | 256 output tokens; temperature 0; six requests per day, two consecutive days |
| End-to-end completion | Not measured | Decode rate and first-token latency recorded instead |
| Peak memory | ~19.8 GiB resident in VRAM | llama.cpp Vulkan; 4K context; offloaded layers in system RAM |
| Power or energy | Not measured | — |

The run notes don't include a link to the individual request logs.

## The second time we sent the long prompt

Our broker leaves a model loaded for two hours after the last request. The first time we sent the 1,381-token prompt we waited 2.16 seconds for Qwen4 to start answering. We sent the same prompt again and got the first token in 98 milliseconds. This time llama.cpp had the prefix cached.

Once it got going we saw 37.30 tok/s on the 57-token prompt and 36.73 on the longer one. On December 4 and 5, 2026, we streamed six replies a day, three at each length. The daily averages were 37.08 and 37.01 tok/s, within 0.19% of each other. On December 5 the individual requests ranged from 36.50 to 37.42 tok/s.

## Qwen3.8 on the same machine

| Model and tested variant | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B), GPTQ-INT4, vLLM on XPU, 64K context, three MTP speculative tokens | You need 64K context or the raw decode edge | 27B dense at 64K is a heavier memory profile; slower warm first token (0.85–0.90 s uncached vs. Qwen4's 0.098 s warm) | Same-machine test: 40.16/40.43 tok/s over Dec 4–5 vs. Qwen4's 37.08/37.01; different quantization and context, so this compares deployed profiles, not architectures |

For Qwen3.8 we had vLLM on XPU with a 64K window and three speculative tokens. With Qwen4 we used llama.cpp, a different quantization and a 4K window. If we need 64K today we'd use the Qwen3.8 setup. The longest prompt we actually timed on Qwen4 was 1,381 tokens.

## The settings we used with llama.cpp

1. We used llama.cpp b13002. We didn't keep the build steps or the URL for that build.
2. We downloaded all three shards of the community Q4_K_M GGUF and verified the SHA-256. The checksum is in the run notes.
3. We gave llama.cpp one slot, a 4K window and six CPU threads. We used Vulkan, kept some layers in system RAM and turned thinking off.
4. Each request streamed 256 tokens at temperature 0. We sampled VRAM during generation.

We didn't save the exact launch command. These are the settings we have in our notes.

We ran the model locally and saw no external retrieval or telemetry. We haven't tried disconnecting the machine and running the suite again.

## The comparison we're missing

Qwen3.8 generated a few more tokens a second. Qwen4 came within about 8% of it on these requests and left us more room on the B70.

I'd like to give Qwen3.8 those same twelve tasks. If we point the same client at it and ask for one JSON object, can we pass the first reply straight to the parser? We still have that run and the blind writing comparison to do.

## Sources, test files, and updates

- Official model card: <https://huggingface.co/Qwen/Qwen4-35B-A3B>
- Comparison model: <https://huggingface.co/Qwen/Qwen3.8-27B>
- Exact tested weights / quantization: community Q4_K_M GGUF, 3 shards, SHA-256 verified — <https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF>
- License: Apache 2.0 (per the Hugging Face model card)
- Runtime documentation: llama.cpp b13002 (Vulkan backend); documentation link not recorded
- Prompts, evaluation rules, configuration, and raw results: referenced by the run notes; link not recorded
- External benchmark claims, if used: none — all numbers above are measured on this machine
- Disclosures: hardware is our own test box ("Heavyarms"); no sponsorship or affiliate links
- Changes since initial review: none yet — initial publication 2026-12-05 (retest scheduled: Qwen3.8 scenario suite + blind preference review)

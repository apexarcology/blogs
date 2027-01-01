---
title: "Qwen4 35B-A3B on an Intel Arc B70"
date: 2026-12-05
description: "A 35B mixture-of-experts model on a 32 GB Intel card: decode rates measured two days running, first-token behavior, memory fit, and the task checks that came with it."
categories: ["benchmarks"]
tags: ["qwen4", "intel arc", "llama.cpp", "benchmarks"]
draft: false
---

We already had [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) running on Heavyarms, our Ryzen 7 5800X box with a 32 GB Intel Arc Pro B70. We tried Qwen4 35B-A3B on the same machine. The three files we downloaded came to 30.64 GiB.

Once we had llama.cpp serving it, we were using about 19.8 GiB of VRAM during generation. We had some of the tensors in system memory. We were still getting about 37 tokens per second.

We streamed six replies a day on December 4 and 5, 2026, three with a short prompt and three with a longer one. We averaged 37.08 tok/s the first day and 37.01 the second. On the strict JSON tasks the values were right every time. Our parser rejected every one of those replies.

## Model at a glance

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

## How we got it running on Heavyarms

| Configuration | Evidence | Memory and context | Experience |
| --- | --- | --- | --- |
| AMD Ryzen 7 5800X + 32 GB Intel Arc Pro B70 ("Heavyarms"), offloaded layers in system RAM | Measured | 30.64 GiB artifact > 32 GB VRAM, so the model splits across VRAM and system RAM; ~19.8 GiB resident in VRAM at decode; 4K context | ~37 tok/s decode, sub-100 ms warm first token, within 8% of the vLLM baseline on the same box |

The units make a difference here. The 30.64 GiB download works out to about 32.9 GB. We used llama.cpp with Vulkan to keep part of the model in system RAM. That left us room on the card for the OS, Vulkan and the KV cache at 4K. We haven't tried a smaller card. The more data we have to move through system RAM for each token, the more the speed of that memory matters.

## What we tested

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

## What we could use straight out of the reply

On December 5 we gave Qwen4 twelve tasks covering code, JSON, evidence checks, exact output requirements, tool calls and writing. We asked for two answers to each task with fixed seeds and no retries. For the code we could run tests. For the replies going to another application we had to check what that application could read.

| Task | Test and success criterion | Result | Why it matters |
| --- | --- | --- | --- |
| Coding fixtures | 32 executable fixtures (interval merging, stable event deduplication, …); output correct and inputs preserved | 32/32 passed, both benchmark days | We could use the result and keep the original inputs |
| Arithmetic / small code | 13-case `is_prime` implementation; each case must return the right boolean | 13/13 passed, both days | We ran all 13 cases on each day |
| Structured tool calls | Weather tool calls against a fixed schema; call must be well-formed | Passed on both days | We checked the call against the weather tool's schema |
| Exact output contract | Six-line checklist: fixed prefixes, word-count limits, banned words; all 14 checks must pass | 1 of 2 answers passed all 14; the other missed by a single word | One word was enough to fail a check |
| Strict JSON | Output must parse; fields arithmetically and structurally correct | Content correct, but wrapped in Markdown fences — parser rejected it | We had to strip the fences before parsing |
| Evidence checks / writing | Part of the twelve-task suite | Per-task results not broken out in the run notes; overall read: strong | — |

### Keeping the inputs intact

One of the coding tasks was to merge overlapping intervals. We gave it a fixed set of inputs and checked those inputs again after the function returned.

It merged the intervals correctly and left the original inputs alone.

We ran 32 coding fixtures on both days. All 32 passed each time. The examples here summarize the tasks from the run notes. The exact prompts are in the raw results and we didn't keep verbatim replies in the notes.

### What the JSON parser got

We asked for one JSON object. The fields were there, the arithmetic was right and the structure was what we had asked for.

Qwen4 put Markdown fences around it.

We got fences around every strict JSON answer. One line in the client to strip them was enough to get all of those answers through the parser. Any client that tries to parse the reply directly still runs into the same issue.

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

## Waiting for the first token

With the 1,381-token prompt it took 2.16 seconds to get the first token back. When we sent it again with the prefix cached, it took 98 milliseconds. Our broker keeps the model loaded for two hours after the last request. Whether llama.cpp has already processed the prompt makes a difference even while the model is loaded.

Within the range we tried, the length of the prompt made very little difference once Qwen4 started answering. We got 37.30 tok/s on the 57-token prompt and 36.73 on the longer one. On December 5 the slowest request came in at 36.50 tok/s and the fastest at 37.42. The two daily averages were within 0.19% of each other.

## What we already had running on the same card

| Model and tested variant | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B), GPTQ-INT4, vLLM on XPU, 64K context, three MTP speculative tokens | You need 64K context or the raw decode edge | 27B dense at 64K is a heavier memory profile; slower warm first token (0.85–0.90 s uncached vs. Qwen4's 0.098 s warm) | Same-machine test: 40.16/40.43 tok/s over Dec 4–5 vs. Qwen4's 37.08/37.01; different quantization and context, so this compares deployed profiles, not architectures |

Qwen3.8 was running with vLLM, a 64K window and three speculative tokens. For Qwen4 we used llama.cpp, a different quantization and a 4K window. Those are the two configurations we could actually choose between on Heavyarms. We haven't measured Qwen4 at 64K here.

## The settings we used with llama.cpp

1. We pinned llama.cpp at b13002. We didn't record the build steps or the download URL for that build.
2. We downloaded all three shards of the community Q4_K_M GGUF and verified the SHA-256. The checksum is in the run notes.
3. We used Vulkan with a 4K context, one slot, six CPU threads and per-layer tensors in system RAM. We turned thinking off.
4. We streamed 256 tokens per request at temperature 0 and checked VRAM usage during generation.

We didn't save the exact launch command. The settings above are what we have for this run.

We ran the model locally and saw no external retrieval or telemetry. We haven't tried disconnecting the machine and running the suite again.

## What we'd still like to compare

If we need the 64K window with the setups we tested, we'd use Qwen3.8. It also generated a few more tokens a second. On our short requests Qwen4 came within about 8% of it. We had room left on the card, though we were also using system memory for the model.

What we'd like to know is how often we'd have to fix an answer before we could use it. We know what happened to Qwen4's JSON. We still need to give Qwen3.8 the same twelve tasks and finish the blind writing comparison before we can say which set of answers we'd rather keep.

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

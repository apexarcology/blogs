---
title: "Qwen4 35B-A3B on an Intel Arc B70"
date: 2026-12-05
description: "A 35B mixture-of-experts model on a 32 GB Intel card: decode rates measured two days running, first-token behavior, memory fit, and the task checks that came with it."
categories: ["benchmarks"]
tags: ["qwen4", "intel arc", "llama.cpp", "benchmarks"]
draft: false
---

**Choose instead:** [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B), if your workload needs the 64K context window or the last few tokens-per-second of raw decode — Qwen4 35B-A3B stays within 8% of it on the same machine and is far gentler on memory, but the blind preference review is pending, so treat the quality head-to-head as open.

**Evidence:** Two days of streaming decode (six requests a day — three short, three long — at temperature 0, 256 tokens each), warm/cold first-token latency, VRAM residency, and a twelve-task scenario suite, all measured on our Ryzen 7 5800X box with a 32 GB Intel Arc Pro B70. Last tested: 2026-12-05.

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

## Can your hardware run it?

| Configuration | Evidence | Memory and context | Experience |
| --- | --- | --- | --- |
| AMD Ryzen 7 5800X + 32 GB Intel Arc Pro B70 ("Heavyarms"), offloaded layers in system RAM | Measured | 30.64 GiB artifact > 32 GB VRAM, so the model splits across VRAM and system RAM; ~19.8 GiB resident in VRAM at decode; 4K context | ~37 tok/s decode, sub-100 ms warm first token, within 8% of the vLLM baseline on the same box |

The quantization is larger than the card, so "runs" here means "serves at a usable rate," not "fully resident": llama.cpp keeps the working set in VRAM and spills per-layer tensors to system RAM. At decode, 19.8 GiB was resident in VRAM, leaving headroom for the OS, the Vulkan runtime, and the 4K KV cache. We have no measurement on a smaller-VRAM configuration, so do not extrapolate: below some VRAM floor the split moves the whole model's critical path onto system memory bandwidth, and the rate will fall well away from 37 tok/s.

## What I tested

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

## Real tasks: strengths and failures

The December 5 scenario suite gave twelve tasks — coding fixtures, strict JSON, evidence checks, exact output contracts, tool calls, and writing prompts — two answers each at fixed seeds, no retries.

| Task | Test and success criterion | Result | Why it matters |
| --- | --- | --- | --- |
| Coding fixtures | 32 executable fixtures (interval merging, stable event deduplication, …); output correct and inputs preserved | 32/32 passed, both benchmark days | The workhorses pass cleanly |
| Arithmetic / small code | 13-case `is_prime` implementation; each case must return the right boolean | 13/13 passed, both days | Deterministic correctness on enumerable logic |
| Structured tool calls | Weather tool calls against a fixed schema; call must be well-formed | Passed on both days | Reliable function calling for agentic use |
| Exact output contract | Six-line checklist: fixed prefixes, word-count limits, banned words; all 14 checks must pass | 1 of 2 answers passed all 14; the other missed by a single word | Short enumerable constraints are its home turf, but not airtight |
| Strict JSON | Output must parse; fields arithmetically and structurally correct | Content correct, but wrapped in Markdown fences — parser rejected it | Correct reasoning, wrong packaging |
| Evidence checks / writing | Part of the twelve-task suite | Per-task results not broken out in the run notes; overall read: strong | — |

### A result that worked

**Prompt:** (Representative of the coding fixtures; exact prompts are in the raw results.) A short interval-merging task with fixed inputs, asking for corrected output with the inputs preserved.

**Response:** (Not quoted in the run notes.) Merged the intervals correctly; the fixture's inputs came back untouched.

**Assessment:** One of 32 fixtures, representative of the class: all 32 passed on both benchmark days with inputs preserved. Success criterion — correct output, inputs intact — met with no manual judgment needed.

### A result that failed

**Prompt:** (Representative of the strict-JSON tasks; exact prompts are in the raw results.) A task whose output contract is a single JSON object, parse-checked by the client.

**Response:** (Not quoted in the run notes.) A JSON object that was arithmetically and structurally correct — but wrapped in Markdown fences.

**Assessment:** The parser rejected the fences, so the answer failed its delivery contract even though the content was right. It repeated across every strict-JSON answer in the suite, and one line of fence-stripping in the client recovers all of it. That is a packaging habit, not a model-intelligence problem — but it is the kind of thing that burns you the first time you wire this into an automated pipeline.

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

Raw per-request logs: not linked in the run notes (update this post with the link when they are published).

## Reasons to choose it

- Decodes at ~37 tok/s on a 32 GB Intel Arc card, within 8% of a vLLM deployment that is doing speculative decoding in its favor — chat-speed on hardware most people already own.
- The rate is remarkably repeatable: the two-day average moved 0.19%, and per-request spread stayed inside 36.50–37.42 tok/s. A number this stable is one you can plan a product around.
- Warm first-token latency is sub-100 ms, so interactive use feels decode-dominated rather than prefill-dominated — and the broker's idle-unload policy (models stay loaded for two hours) means the 2.16 s cold prefill is usually paid long before anyone asks.
- The MoE design earns its keep: ~3B active parameters keep most of the 35B off the critical path, which is what makes a 30.64 GiB artifact feel like a small model per token.
- It beats the incumbent's uncached first-token times (0.85–0.90 s) on warm repeats, and decode is flat across context depth in the tested range (57 vs. 1,381-token prompts).

## Reasons to avoid it

- Strict JSON output arrives Markdown-fenced, which parsers reject; every strict-JSON answer in the suite was correct underneath but failed the delivery contract until fence-stripping was added client-side.
- The 30.64 GiB artifact does not fit in 32 GB VRAM, so the deployment is a VRAM/system-RAM split — it "runs," but it is not a fully-resident model, and the memory floor for smaller cards is unmeasured.
- The configured context is 4K, and the cold first token on the longest tested prompt was 2.16 s — slower than the vLLM baseline's 0.85–0.90 s uncached; the smaller context window is the price of the Vulkan stack here.
- Exact output contracts are near, not airtight: on the 14-check checklist, one of two seeded answers missed by a single word.
- Quality head-to-head is still open: Qwen3.8 has not run the scenario suite, and the blind preference review is pending.

## Alternatives worth considering

| Model and tested variant | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Qwen3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B), GPTQ-INT4, vLLM on XPU, 64K context, three MTP speculative tokens | You need 64K context or the raw decode edge | 27B dense at 64K is a heavier memory profile; slower warm first token (0.85–0.90 s uncached vs. Qwen4's 0.098 s warm) | Same-machine test: 40.16/40.43 tok/s over Dec 4–5 vs. Qwen4's 37.08/37.01; different quantization and context, so this compares deployed profiles, not architectures |

The comparison is deliberately uneven in the ways that matter in opposite directions: different stacks, quantizations, and context sizes. It measures what Qwen4 has to earn its place next to — the incumbent on the same box — not which architecture wins in the abstract. Qwen3.8's scenario-suite results and the blind preference review are pending; when they land, this table gets a quality column.

## Run the exact setup

1. Install llama.cpp, pinned at b13002 (the pinned build is referenced in the run notes; the build/URL steps were not recorded).
2. Download the community Q4_K_M GGUF conversion of Qwen4 35B-A3B — three shards — and verify the SHA-256 (checksum recorded in the run notes, not pasted here).
3. Run with the Vulkan backend, 4K context, one slot, six CPU threads, per-layer tensors in system RAM, and thinking disabled (exact command not recorded in the run notes).
4. Verify: expect ~19.8 GiB VRAM residency at decode and ~37 tok/s sustained over a 256-token streaming completion.

**Configuration / commands:** The exact invocation was not recorded in the run notes — the table in "What I tested" is the full configuration as measured.

**Offline behavior:** Not tested (model, weights, and runtime are all local; no external retrieval or telemetry observed, but no explicit offline run was performed).

## Final recommendation

If you are evaluating local models on hardware you already own — specifically an Intel Arc card with 32 GB — Qwen4 35B-A3B at Q4_K_M is a credible chat-scale deployment today: ~37 tok/s decode that repeats to within a fifth of a percent across days, sub-100 ms warm first tokens, and task checks that mostly pass, with the failures in packaging rather than reasoning.

Skip it (or wait) if you need 64K context, hard 100% compliance with exact output contracts, or a final verdict on quality against Qwen3.8 — none of those are answered here. The evidence that would change this review: Qwen3.8's scenario-suite results and the blind preference review. If the incumbent wins that head-to-head on quality at a context you actually use, the 8% decode gap stops being noise.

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

---
title: "Inkling 2 Mini review on the Intel Arc Pro B70"
slug: "inkling-2-mini-review-on-the-intel-arc-pro-b70"
aliases:
  - "/posts/2026/12/inkling-2-mini-on-an-arc-pro-b70-faster-concurrent-output-uneven-coding/"
date: 2026-12-19
description: "Five agents using Inkling 2 Mini passed all 73 tests they wrote. Two of our own checks caught a problem with the order of the ledger reports on the Arc Pro B70."
categories: ["benchmarks"]
tags: ["inkling 2 mini", "thinking machines", "local models", "multimodal"]
draft: false
---

We gave five coding agents five different projects on the Intel Arc Pro B70 in our homelab. With Inkling 2 Mini they wrote 73 tests between them. All 73 passed.

We had another 25 tests the agents hadn't seen. The code passed 23.

Both misses were on the ledger. Two of our tests checked the order the reports came back in. The other four projects passed everything we gave them.

With all five running at once, Inkling finished about 17 seconds ahead of Muse Glimmer 1.5. We waited the extra 17 seconds for Muse and all five passed.

We also gave both models two projects to run one at a time. On the database project we ended up looking at the length of the request the agent sent.

## How we ran the projects

| Setting | Value |
| --- | --- |
| CPU / GPU | AMD Ryzen 7 5800X; Intel Arc Pro B70, 32 GiB |
| Runtime / backend | llama.cpp b13515, Vulkan; Mesa 26.3.2; Vulkan SDK loader 1.4.370 |
| Model / quantization | Inkling 2 Mini IQ4_NL GGUF; SHA-256 listed above |
| Serving | Five slots, 81,920-token unified pool, 16,384-token per-slot cap, Q8_0 KV, flash attention on, six CPU threads, batch 256, microbatch 128 |
| Speculative decoding | Disabled in the full rerun; tested separately with DSpark |
| Agent prompts | Temperature 0.2, seed 42; bounded turn and output-token budgets |
| Workload | Two solo coding projects, five concurrent coding agents, and twelve single-response scenarios with two seeds each |
| Procedure | Sequential model runs; generated workspaces were independently graded against hidden tests |

### The database request was 1,464 tokens too long

We split the 81,920-token pool into five slots with a limit of 16,384 tokens apiece. When we ran just one agent, that slot still had the same limit.

On the database job the agent sent a request with 17,848 tokens. That stopped it before it could write its own tests for the database. The 12 tests Inkling wrote across the solo jobs all passed.

Our grader gave the database a malformed write-ahead log and checked whether it caught the corruption. We also checked for a conflict after a delete and recreate. It missed both.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 1/2 clean; 26/28 hidden tests; 12/12 self-written tests | The database request exceeded the slot limit and failed database checks; the ledger missed two report-order checks |
| Five-agent coding workload | 4/5 clean; 23/25 hidden tests; 73/73 self-written tests | One project did not pass all hidden checks |
| Total coding suite | 5/7 clean; 49/53 hidden tests | Lower correctness than Muse on the same updated Vulkan stack |
| Objective scenarios | 14/16 answers passed every check; 91.07% mean objective check fraction | Same number of fully successful answers as Muse, but lower mean check coverage |
| Blind writing preference | Pending | No preference result is available |

We started with a short speed test on December 18. On December 19, 2026, we gave Inkling and Muse the same seven projects, 53 hidden tests and fixed scenarios. Each model started with a clean workspace. We wrote our own versions of the jobs from comparison screenshots. We didn't have the original code or prompts.

## Why we left drafting off

| Metric | Measured result | Conditions |
| --- | --- | --- |
| Solo coding wall time | 588.55 s | Two solo projects; updated stack; excludes final grading |
| Solo native decode | 40.72 tok/s | Server timing fields across solo requests |
| Solo client response throughput | 38.67 tok/s | Includes prefill and response wait time |
| Five-agent wall time | 284.13 s | Five concurrent projects; includes grading |
| Five-agent aggregate throughput | 59.23 tok/s | End-to-end throughput across the concurrent workload |
| Peak sampled GPU-resident VRAM | 18.09 GiB | One-second DRM fdinfo samples; allocated VRAM, GTT, and system RAM not measured |
| 512-token prefill | 421.77 tok/s | December 18 synthetic run; mean of three runs on older b13467 / Mesa 26.2.4 stack |
| 2,048-token prefill | 395.34 tok/s | Same December 18 synthetic run |
| 128-token generation | 44.27 tok/s | Same December 18 synthetic run; no speculative decoding |
| Speculative decode probe | 45.66 tok/s without DSpark; 41.81 with 3 draft tokens | Updated-stack matched short probe; 7 tokens reached 24.62 |

With DSpark turned off we got 45.66 tok/s on a short prompt. We let it draft three tokens at a time and got 41.81. At seven we were down to 24.62. We left drafting off for the coding projects.

The December 18 synthetic tests used an older build of llama.cpp and an older Mesa driver. We ran the short DSpark comparison on the updated setup we used on December 19.

## Waiting on one agent and waiting on five

With five agents generating at once, Inkling gave us 59.23 tok/s across all five. Muse gave us 43.91. By the time the grader finished we had waited 284.13 seconds for Inkling and 301.00 for Muse.

For a job I'm waiting on by itself, the number I'd look at is the 40.72 tok/s Inkling averaged while it was generating in one slot. The two solo jobs took 588.55 seconds with Inkling and 354.74 with Muse. Neither time includes final grading.

That's almost four more minutes waiting on the two jobs we gave it one at a time.

### Counting the checks on the other two answers

On the separate scenarios we could grade automatically, both models passed every check on 14 of 16 replies. That count gives the same result whether the model missed one check on a reply or missed all of them.

We counted the fraction of checks each reply passed and averaged those fractions across all 16. Inkling came in at 91.07% and Muse at 98.21%.

## Running the same jobs with Muse and Qwen

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Muse Glimmer 1.5](https://dev.meta.ai/docs/muse-glimmer) | Solo coding correctness and task completion matter more than concurrent aggregate throughput | In this suite it had lower five-agent throughput, but more clean projects and hidden tests | Same updated Arc Pro B70 rerun: 7/7 clean projects and 53/53 hidden tests; see our [Muse Glimmer 1.5 review]({{< relref "/posts/models/muse-glimmer-1-5-review-on-the-intel-arc-pro-b70.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | You need the fastest five-agent wall time in this particular comparison | Different vLLM XPU stack, 64K context, and MTP setup; not a pure model comparison | Rerun: 182.05 s and 60.47 tok/s aggregate across five agents; Qwen's hidden-test result was 50/53 |

Muse and Inkling ran on the same Vulkan setup with the same grader. For Qwen we used the vLLM setup we had on XPU with a different context size and speculative decoding configuration.

## The version we downloaded

| Item | Details |
| --- | --- |
| Exact model / variant | [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini), IQ4_NL GGUF |
| Release date | 2026-11-20, according to the model card |
| Architecture / parameters | 24-layer decoder-only transformer with sparse MoE layers; 26.4B total parameters and 5.4B active parameters including looping |
| Inputs and outputs | Text and images in; text out |
| Context | Advertised maximum: up to 1M tokens |
| Checkpoints | Tested IQ4_NL GGUF, 16.41 GiB; provider also publishes mixed NVFP4/MXFP8 weights |
| Tested artifact SHA-256 | `cbdf3fa9dc50a4124977980f37da4f1fa764b0cfe800d275cd43d26ce2a81af4` |
| License | Apache 2.0 |
| Post-training knowledge cutoff | 2026-09-26 |
| Local availability | Hugging Face weights; the provider also lists access through Tinker and third-party inference providers |

We timed the 16.41 GiB IQ4_NL GGUF. Thinking Machines also publishes mixed-precision weights. The measurements here are for the GGUF.

## What fit on the B70

| Configuration | Provider guidance | Our result |
| --- | --- | --- |
| Apple silicon | 32 GB or more of unified memory | Not tested |
| NVIDIA | One NVIDIA DGX Spark is listed as supported; 32 GB or more of VRAM is recommended for other GPUs | Not tested; this benchmark used Intel Arc |
| Intel Arc Pro B70 | Not listed as a provider minimum | 18.09 GiB peak sampled GPU-resident VRAM in the updated agentic rerun |
| Quantized GGUF | GGUF builds are listed through Unsloth and llama.cpp | Tested IQ4_NL GGUF, 16.41 GiB |

We sampled the server's GPU memory once a second through DRM fdinfo. The highest reading we saw was 18.09 GiB. We didn't measure allocated VRAM, GTT or system RAM.

## How Inkling reuses its layers

Inkling has 24 decoder layers. When it gets to the middle 12, it goes through them three times using the same weights each time. That gives us 48 passes through layers for each token while we only have to store 24 sets of weights. Each layer routes the token to 8 of 128 experts.

That's where the 5.4B active parameters on the model card come from. Thinking Machines counts 3.4B for one trip through the model and about 1.0B for each additional trip through the middle layers. We have to account for the work of running those weights three times when we compare it to a dense model.

Inkling uses a vision transformer to encode images and feeds them to the decoder along with the text. The model card lists text and image input. We only tried text. It doesn't list audio or video input.

## What we can check with these tests

Thinking Machines says it has limited control over Inkling's chain of thought. In the agent environments it tested, it didn't find the model working on covert side tasks. Our checks cover the code the agents handed back. They tell us very little about what else an agent could do with the tools we give it.

The provider advises against using Inkling for medical, legal or safety-critical decisions without further tuning, validation in that field and human oversight. We'd keep a person reviewing those decisions and separately test which tools the agent can use, what it refuses and how it handles images.

## Running the same configuration

Thinking Machines lists several ways to run Inkling locally. We used the GGUF with llama.cpp.

- Apple silicon: Ollama and Exo Labs
- NVIDIA: SGLang, vLLM, Unsloth, NVIDIA NIM and Dynamo, among other listed options
- Quantized GGUF: Unsloth and llama.cpp

We followed the [model card](https://thinkingmachines.ai/model-card/inkling-2-mini/) and used the llama.cpp settings in the first table. The December 19 report below has the launcher, configuration and run files. December 19, 2026 was the last time we ran this setup.

We haven't tried image input or measured the memory, latency or quality we'd get anywhere near the advertised million tokens. The blind writing comparison is still pending.

## Giving the database project more room

For these seven coding projects we'd use Muse. It passed 53 of 53 hidden tests. Inkling passed 49. Two of the four misses were on that database project where we ran out of room.

Before I change anything else I'd give that database project a larger slot. The request was 1,464 tokens over our limit. I'd like to see which tests the agent writes once it gets past that request. Then I'd run our two checks again with the malformed log and the delete followed by a recreate.

## Sources, test files, and updates

- Thinking Machines model card, architecture, intended uses, license, hardware, and safety notes: <https://thinkingmachines.ai/model-card/inkling-2-mini/>
- Hugging Face weights: <https://huggingface.co/thinkingmachines/Inkling-2-Mini>
- Provider's acceptable use policy: <https://thinkingmachines.ai/model-acceptable-use-policy/>
- GGUF option: <https://huggingface.co/ggml-org/Inkling-2-Mini-GGUF>
- [December 19 three-model rerun](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/rerun-2026-12-19/README.md)
- [December 18 synthetic throughput and reproduction details](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/README.md)
- [Original agentic coding benchmark and methodology](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/agentic/README.md)
- Raw turns, generated code, hidden-test outputs, and server logs: retained on Heavyarms; not linked publicly
- Disclosures: no sponsorship or affiliate links
- Changes since initial review: replaced source-only assessment with the December 18–19 local benchmark results

---
title: "Inkling 2 Mini on an Arc Pro B70: faster concurrent output, uneven coding"
date: 2026-12-19
description: "A measured local review of Inkling 2 Mini IQ4_NL: synthetic throughput, coding-agent results, context-cap failures, and the limits of the benchmark."
categories: ["benchmarks"]
tags: ["inkling 2 mini", "thinking machines", "local models", "multimodal"]
draft: false
---

We had five coding agents working on five different projects with Inkling 2 Mini. Between them they wrote 73 tests. All 73 passed.

We ran another 25 tests the agents hadn't seen. Inkling passed 23.

Both failures were in the ledger. We were checking the order of the reports. The other four projects passed all of our tests.

We ran the same projects with Muse Glimmer 1.5 on December 19, 2026. Inkling finished the five concurrent projects about 17 seconds sooner. With Muse we got all five projects back with the tests passing.

We used one Intel Arc Pro B70 in the homelab for both models. Here's what happened when we gave each of them a project to work on by itself.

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

### We ran out of room on the database project

We also ran two projects one at a time. The agent passed all 12 of its own tests across the two projects. On the database project it ran out of context. Before the agent could write its tests, it sent a request with 17,848 tokens. We had given it 16,384.

We started with a short speed test on December 18 and ran the comparison on December 19, 2026. We used the same seven projects, 53 hidden tests and fixed scenarios for Muse and Inkling. Each model started in a fresh workspace. We wrote our own versions of the tasks from the comparison screenshots we had. We didn't have the original code or prompts.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 1/2 clean; 26/28 hidden tests; 12/12 self-written tests | The database request exceeded the slot limit and failed database checks; the ledger missed two report-order checks |
| Five-agent coding workload | 4/5 clean; 23/25 hidden tests; 73/73 self-written tests | One project did not pass all hidden checks |
| Total coding suite | 5/7 clean; 49/53 hidden tests | Lower correctness than Muse on the same updated Vulkan stack |
| Objective scenarios | 14/16 answers passed every check; 91.07% mean objective check fraction | Same number of fully successful answers as Muse, but lower mean check coverage |
| Blind writing preference | Pending | No preference result is available |

Our grader checked whether the database caught corruption in a malformed write-ahead log and whether it detected a conflict after a delete and recreate. It missed both.

## How long we waited for the code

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

We tried DSpark with a short prompt on the updated setup. We got 45.66 tok/s with drafting off, 41.81 with three draft tokens and 24.62 with seven. We left it off for the projects.

When we ran five agents together, we got 59.23 tok/s across all five with Inkling and 43.91 with Muse. That's the combined output of five agents. For a single agent on the solo projects we measured 40.72 tok/s during generation. The December 18 run used an older version of llama.cpp and Mesa, so we kept those results separate.

## Where we spent the extra time

Inkling took 284.13 seconds to finish the five concurrent projects, including grading. Muse took 301.00 seconds.

When we ran the two solo projects we waited 588.55 seconds for Inkling and 354.74 for Muse, before grading either one. That's almost four extra minutes on the two jobs we ran one at a time.

### What we missed by counting complete answers

Both models passed every check on 14 of the 16 answers we could grade automatically. When we counted how many checks passed on each answer and averaged those fractions, we got 91.07% for Inkling and 98.21% for Muse. The difference was in how much each model missed on the other two answers.

## The other two models we ran

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Muse Glimmer 1.5](https://dev.meta.ai/docs/muse-glimmer) | Solo coding correctness and task completion matter more than concurrent aggregate throughput | In this suite it had lower five-agent throughput, but more clean projects and hidden tests | Same updated Arc Pro B70 rerun: 7/7 clean projects and 53/53 hidden tests; see our [Muse Glimmer 1.5 review]({{< relref "muse-glimmer-1-5-local-model-review.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | You need the fastest five-agent wall time in this particular comparison | Different vLLM XPU stack, 64K context, and MTP setup; not a pure model comparison | Rerun: 182.05 s and 60.47 tok/s aggregate across five agents; Qwen's hidden-test result was 50/53 |

We could use the same Vulkan setup and grader for Muse and Inkling. For Qwen we used vLLM on XPU with a different context size and speculative decoding setup. That's what we had running on this machine when we measured it.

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

We sampled the server's GPU memory once a second through DRM fdinfo. The highest reading we saw was 18.09 GiB. We didn't measure allocated VRAM, GTT or system RAM. With five agents we allowed each one 16,384 tokens. That limit came up on the database project.

## How Inkling reuses its layers

Inkling has 24 decoder layers. When it gets to the middle 12, it goes through them three times using the same weights each time. That gives us 48 passes through layers for each token while we only have to store 24 sets of weights. Each layer routes the token to 8 of 128 experts.

That's where the 5.4B active parameters on the model card come from. Thinking Machines counts 3.4B for one trip through the model and about 1.0B for each additional trip through the middle layers. We have to account for the work of running those weights three times when we compare it to a dense model.

Inkling uses a vision transformer to encode images and feeds them to the decoder along with the text. The model card lists text and image input. We only tried text. It doesn't list audio or video input.

## What we can check with these tests

Thinking Machines says it has limited control over Inkling's chain of thought. In the agent environments it tested, it didn't find the model working on covert side tasks. Our checks cover the code the agents handed back. They tell us very little about what else an agent could do with the tools we give it.

The provider advises against using Inkling for medical, legal or safety-critical decisions without further tuning, validation in that field and human oversight. We'd keep a person reviewing those decisions and separately test which tools the agent can use, what it refuses and how it handles images.

## Running the same configuration

Thinking Machines lists several ways to run Inkling locally. We used llama.cpp.

- Apple silicon: Ollama and Exo Labs
- NVIDIA: SGLang, vLLM, Unsloth, NVIDIA NIM and Dynamo, among other listed options
- Quantized GGUF: Unsloth and llama.cpp

The [model card](https://thinkingmachines.ai/model-card/inkling-2-mini/) lists the supported runtimes. Check the instructions for Inkling in the runtime you're using. We used the settings in the table above, including five slots sharing 81,920 tokens and a 16,384-token limit on each slot. The December 19 report below has the launcher, settings and run files. We last tested this setup on December 19, 2026.

We haven't tried image input or measured the memory, latency or quality we'd get anywhere near the advertised million tokens. The blind writing comparison is still pending.

## The next run we'd like to do

For the coding jobs we tried, we'd use Muse. It passed 53 of 53 hidden tests. Inkling passed 49. We did get more output per second from Inkling when all five agents were busy.

We'd like to give Inkling the same database project again with a larger context window. The request that went over our limit was 1,464 tokens too long. We'd like to see what tests the agent writes once it gets past that request and whether the code handles a bad log and a delete followed by a recreate.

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

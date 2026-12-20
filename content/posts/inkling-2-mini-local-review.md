---
title: "Inkling 2 Mini on an Arc Pro B70: faster concurrent output, uneven coding"
date: 2026-12-19
description: "A measured local review of Inkling 2 Mini IQ4_NL: synthetic throughput, coding-agent results, context-cap failures, and the limits of the benchmark."
categories: ["benchmarks"]
tags: ["inkling 2 mini", "thinking machines", "local models", "multimodal"]
draft: false
---

**Choose it when:** Concurrent generation throughput matters and your workload fits the tested context profile. On one Arc Pro B70, Inkling's five-agent run generated more aggregate output per second than Muse, but it passed fewer coding checks and took longer on the solo tasks.

**Evidence:** Benchmarked December 18–19, 2026, on a Ryzen 7 5800X system with one 32 GiB Intel Arc Pro B70, using llama.cpp and Vulkan. This post reports measured local results and separates them from provider-published specifications. Last tested: 2026-12-19.

## Model at a glance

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

The benchmark used the GGUF quantization rather than the provider's mixed-precision checkpoint. Runtime measurements below are specific to that artifact and serving stack.

## Can your hardware run it?

| Configuration | Provider guidance | Our result |
| --- | --- | --- |
| Apple silicon | 32 GB or more of unified memory | Not tested |
| NVIDIA | One NVIDIA DGX Spark is listed as supported; 32 GB or more of VRAM is recommended for other GPUs | Not tested; this benchmark used Intel Arc |
| Intel Arc Pro B70 | Not listed as a provider minimum | 18.09 GiB peak sampled GPU-resident VRAM in the updated agentic rerun |
| Quantized GGUF | GGUF builds are listed through Unsloth and llama.cpp | Tested IQ4_NL GGUF, 16.41 GiB |

The 18.09 GiB figure is a one-second DRM fdinfo sample of the server process. Allocated VRAM, GTT, and system RAM were not measured. The agentic profile allowed 16,384 tokens per slot; it does not validate the provider's advertised one-million-token context.

## Why the architecture is different

Inkling 2 Mini is a multimodal autoregressive looped transformer. Its 24 decoder layers contain sparse mixture-of-experts feed-forward layers. The middle 12 layers run three times with shared weights, giving 48 layer applications per token while retaining 24 layers of distinct weights. Each layer routes a token to 8 of 128 experts.

The provider reports 5.4B active parameters with looping. Its note says one pass through the looped layers corresponds to 3.4B active parameters per token, with each additional pass adding about 1.0B. This makes "5.4B active" a compute description, not a claim that the model is simply equivalent to a conventional dense 5.4B model.

Images are encoded through a vision transformer and processed with text by the decoder. The model card specifies text and image input, but not video or audio input. Do not infer support for those modalities from the architecture or its training data.

## What we tested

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

### Real tasks: strengths and failures

The rerun used the same seven coding projects, 53 hidden tests, and frozen scenario suite as Muse. Each model generated new implementations in fresh workspaces. The original benchmark code and prompts were unavailable; the benchmark tasks were original equivalents inspired by supplied comparison screenshots.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 1/2 clean; 26/28 hidden tests; 12/12 self-written tests | The database request exceeded the slot limit and failed database checks; the ledger missed two report-order checks |
| Five-agent coding workload | 4/5 clean; 23/25 hidden tests; 73/73 self-written tests | One project did not pass all hidden checks |
| Total coding suite | 5/7 clean; 49/53 hidden tests | Lower correctness than Muse on the same updated Vulkan stack |
| Objective scenarios | 14/16 answers passed every check; 91.07% mean objective check fraction | Same number of fully successful answers as Muse, but lower mean check coverage |
| Blind writing preference | Pending | No preference result is available |

The database request reached 17,848 tokens, exceeding the benchmark's 16,384-token per-slot cap before the agent authored tests. The database also missed malformed-WAL corruption and deletion/recreation conflict checks. The ledger module missed two report-order checks. A larger-context run could change the database result; these failures describe the tested serving profile, not a universal model limit.

## Safety and oversight

The model card reports that Inkling 2 Mini has little controllability over its chain of thought, and says the provider's evaluation did not find covert side tasks in realistic agentic environments. That is a report about the provider's tests, not a guarantee that every prompt, tool, runtime, or deployment is safe.

The provider advises against using the model for medical, legal, or safety-critical decisions without additional fine-tuning, domain-specific validation, and human oversight. Keep consequential decisions under explicit human review, and independently test tool permissions, refusal behavior, and image handling in the environment where the model will run.

## Speed and resource use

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

The full rerun disabled Inkling speculation because it was the fastest tested setting in the matched tuning probe. The short probe and the agentic tasks are different workloads; 45.66 tok/s is not the measured average for the coding suite. During the five-agent phase, Inkling's 59.23 tok/s aggregate throughput exceeded Muse's 43.91, while Muse had higher coding correctness.

## Reasons to consider it

- **Higher concurrent throughput in this run:** 59.23 tok/s aggregate across five agents, compared with Muse's 43.91 tok/s under the same updated Vulkan stack.
- **Good synthetic decode rate:** 44.27 tok/s for 128-token generation in the December 18 three-run synthetic test; that used an older stack and should not be mixed with the updated agentic results.
- **Strong performance on some tasks:** one solo project completed cleanly, and all 73 self-written tests in the concurrent phase passed.
- **A distinctive model design:** shared-weight looping increases layer applications without adding a separate parameter set for each application.
- **Provider-listed local paths:** the model card lists local Apple silicon and NVIDIA serving options, as well as a GGUF path through llama.cpp and Unsloth.

## Reasons to wait or avoid it

- **Lower coding correctness than Muse in this suite:** 49/53 hidden tests and 5/7 clean projects, versus Muse's 53/53 and 7/7.
- **Solo completion was slower:** 588.55 seconds against Muse's 354.74 seconds for the two solo projects.
- **A context cap affected the database task:** the 17,848-token request exceeded the 16,384-token slot before the agent wrote tests. Do not extrapolate this result to a larger-context configuration.
- **The objective score was lower:** 91.07% mean check fraction versus Muse's 98.21%, despite both having 14/16 answers pass every check.
- **Speculation reduced the measured decode rate:** three DSpark draft tokens yielded 41.81 tok/s versus 45.66 with speculation off; seven tokens fell to 24.62.
- **Long context remains untested:** the advertised one-million-token maximum was not exercised; memory, latency, and answer quality at that length are unknown.
- **Safety requires oversight:** the provider notes low controllability over the chain of thought and advises against high-impact decision use without domain validation and human oversight.
- **Image quality was not evaluated:** this suite tested coding and text scenarios, not visual understanding.

## Alternatives worth considering

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Muse Glimmer 1.5](https://dev.meta.ai/docs/muse-glimmer) | Solo coding correctness and task completion matter more than concurrent aggregate throughput | In this suite it had lower five-agent throughput, but more clean projects and hidden tests | Same updated Arc Pro B70 rerun: 7/7 clean projects and 53/53 hidden tests; see our [Muse Glimmer 1.5 review]({{< relref "muse-glimmer-1-5-local-model-review.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | You need the fastest five-agent wall time in this particular comparison | Different vLLM XPU stack, 64K context, and MTP setup; not a pure model comparison | Rerun: 182.05 s and 60.47 tok/s aggregate across five agents; Qwen's hidden-test result was 50/53 |

The Muse–Inkling comparison uses the same updated Vulkan stack, tasks, and grading rules. Qwen uses a different serving stack and context profile, so treat that result as a comparison of deployed configurations rather than architecture alone.

## Reproduce a local trial

The provider lists Hugging Face weights and the following local-serving routes:

- Apple silicon: Ollama and Exo Labs
- NVIDIA: SGLang, vLLM, Unsloth, NVIDIA NIM and Dynamo, among other listed options
- Quantized GGUF: Unsloth and llama.cpp

The benchmark used the GGUF IQ4_NL artifact with llama.cpp b13515 on Vulkan, Mesa 26.3.2, five slots, an 81,920-token unified pool, a 16,384-token per-slot cap, Q8_0 KV, six CPU threads, batch 256, microbatch 128, and speculation disabled. Start from the [model card](https://thinkingmachines.ai/model-card/inkling-2-mini/) and the framework's current model-specific recipe rather than assuming a generic model loader supports the checkpoint. The full launcher, settings, and run artifacts are preserved in the linked benchmark report.

The rerun did not test images or the advertised one-million-token context. Blind writing preference and full long-context quality also remain pending.

## Final recommendation

Inkling 2 Mini is a promising local model when concurrent throughput is valuable: it reached 59.23 tok/s aggregate in the five-agent workload and completed that phase slightly sooner than Muse. But Muse passed more hidden tests, had the higher objective score, and finished the solo work faster. For coding work where correctness matters, our results favor Muse; for a throughput-sensitive workload, Inkling merits another run with a context allocation that accommodates the database prompt.

These results describe one quantization, one Arc Pro B70, and one bounded suite. Before production, test the exact checkpoint and runtime with your own images, tool schemas, and target context lengths. Keep human oversight for high-impact decisions, and do not treat provider-reported safety evaluations as a deployment guarantee.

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

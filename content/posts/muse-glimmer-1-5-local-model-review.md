---
title: "Muse Glimmer 1.5 on an Arc Pro B70: clean coding results, tuned decode"
date: 2026-12-19
description: "A measured local review of Muse Glimmer 1.5 INT4 on Intel Arc: coding tasks, objective scenarios, speculative decoding, memory use, and what remains untested."
categories: ["benchmarks"]
tags: ["muse glimmer", "meta", "local models", "multimodal"]
draft: false
---

**Choose it when:** You want a local coding model with strong results on our small, fixed agentic suite. On one Arc Pro B70, Muse passed all 53 hidden tests across seven coding projects and completed its two solo builds fastest. The best decode result required DFlash2; do not treat it as a general speed ranking outside the tested workload and runtime.

**Evidence:** Benchmarked December 18–19, 2026, on a Ryzen 7 5800X system with one 32 GiB Intel Arc Pro B70, using llama.cpp and Vulkan. This post reports measured local results and separates them from Meta's published specifications. The 64K configuration was [rerun on December 28](#64k-rerun-on-december-28). Last tested: 2026-12-28.

## Model at a glance

| Item | Details |
| --- | --- |
| Exact model / variant | [Muse Glimmer 1.5](https://dev.meta.ai/docs/muse-glimmer), INT4 Q4_K GGUF |
| Tested artifact SHA-256 | `ded20b3bb3e98b9872a53e6e4c59b4b2e4c77d793c9559ac5c534d415addeb91` |
| Architecture / parameters | Dense, decoder-only multimodal transformer; 30B parameters; built-in vision encoder |
| Inputs and outputs | Text, images, and video in; text out; audio input is not supported |
| Context | Advertised maximum: 1,048,576 tokens; usable context and memory impact depend on runtime and settings |
| Checkpoints | Tested GGUF INT4 Q4_K model; Meta also publishes BF16, NVFP4, packed INT4, and DFlash2 draft checkpoints |
| Tested model size | 14.60 GiB for the text model; vision projector and draft model are separate files |
| License | Apache License 2.0, according to Meta's model documentation |
| Local availability | Meta and Hugging Face downloads; after downloading, Meta says the model can run offline |

The benchmark used the GGUF text model with DFlash2 speculative decoding for the main rerun. Memory figures below are sampled GPU residency, not a complete allocation or system-RAM measurement.

## Can your hardware run it?

| Checkpoint | Published runtime | Published size | Our result |
| --- | --- | --- | --- |
| BF16 | vLLM, SGLang, Transformers, post-training | 59.6 GB | Not tested |
| NVFP4 | vLLM and SGLang on NVIDIA Blackwell GPUs | 17.4 GB | Not tested; this benchmark used Intel Arc |
| GGUF INT4 Q4_K | llama.cpp | Tested text model 14.60 GiB; separate vision and draft artifacts | 16.89 GiB peak sampled GPU-resident VRAM in the updated agentic rerun |

The measured 16.89 GiB is specific to this one Arc Pro B70 deployment and the benchmark's sampling method. It does not report allocated VRAM, GTT, or system RAM, and it is not a minimum-memory guarantee for another context or runtime.

Meta also offers ExecuTorch exports for its Muse Inference workflow. The export repository contains builds for different hardware targets; download the export for the device rather than assuming the entire collection is needed.

## What changed in 1.5

Glimmer 1.5 keeps the 1.0 text-decoder architecture but uses new weights, a new vision encoder, and a new chat template. Its notable additions are video input, a stated one-million-token context, and the Muse Spark Open format. Meta recommends 1.5 for new work.

That chat-format change is operationally important. Glimmer 1.0 and 1.5 do not use interchangeable templates. Version 1.5 adds named reasoning-effort levels, commentary messages, and parallel tool calls; prompts and special tokens written for 1.0 should not be carried over as-is. The server or tokenizer needs to apply the right model template.

The 52 decoder layers combine sliding-window attention with 13 full-attention layers. This gives the model a particular long-context design, but it does not mean a million-token request is cheap or that every serving setup can sustain that length. The published maximum is a capability limit, not a promise about latency, quality, or memory at that size.

## What we tested

| Setting | Value |
| --- | --- |
| CPU / GPU | AMD Ryzen 7 5800X; Intel Arc Pro B70, 32 GiB |
| Runtime / backend | llama.cpp b13515, Vulkan; Mesa 26.3.2; Vulkan SDK loader 1.4.370 |
| Model / checkpoint | Muse Glimmer 1.5 INT4 Q4_K GGUF; SHA-256 listed above |
| Serving | Five slots, 81,920-token unified pool, 16,384-token per-slot cap, Q8_0 KV, flash attention on, six CPU threads, batch 256, microbatch 128 |
| Speculative decoding | DFlash2, maximum three draft tokens in the main rerun |
| Agent prompts | Temperature 0.2, seed 42; bounded turn and output-token budgets |
| Workload | Two solo coding projects, five concurrent coding agents, and twelve single-response scenarios with two seeds each |
| Procedure | Sequential model runs; generated workspaces were independently graded against hidden tests |

### Real tasks: strengths and failures

The rerun used seven coding projects with 53 hidden tests and a separate frozen scenario suite. The task implementations were newly generated in fresh workspaces. These are bounded tests, not a broad measure of software engineering quality.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 2/2 clean; 28/28 hidden tests; 30/30 self-written tests | Both solo builds passed the recorded completion criteria |
| Five-agent coding workload | 5/5 clean; 25/25 hidden tests; 111/111 self-written tests | All five concurrent projects completed and passed grading |
| Total coding suite | 7/7 clean; 53/53 hidden tests | Muse retained full correctness across both phases |
| Objective scenarios | 14/16 answers passed every check; 98.21% mean objective check fraction | High average check coverage, but two answers missed at least one check |
| Blind writing preference | Pending | No preference result is available |

The same rerun's Inkling database request exceeded the 16,384-token per-slot cap before it authored tests. That is a serving-profile constraint, not proof the model cannot solve the task with a larger context. The coding specifications were original equivalents inspired by supplied comparison screenshots; the original benchmark code and prompts were unavailable.

## Speed and resource use

| Metric | Measured result | Conditions |
| --- | --- | --- |
| Solo coding wall time | 354.74 s | Two solo projects; updated stack and DFlash2; excludes final grading |
| Solo native decode | 41.45 tok/s | Server timing fields across solo requests |
| Solo client response throughput | 40.13 tok/s | Includes prefill and response wait time |
| Five-agent wall time | 301.00 s | Five concurrent projects; includes grading |
| Five-agent aggregate throughput | 43.91 tok/s | End-to-end throughput across the concurrent workload |
| Peak sampled GPU-resident VRAM | 16.89 GiB | One-second DRM fdinfo samples; allocated VRAM, GTT, and system RAM not measured |
| 512-token prefill | 403.11 tok/s | December 18 synthetic run; mean of three runs on older b13467 / Mesa 26.2.4 stack |
| 2,048-token prefill | 394.84 tok/s | Same December 18 synthetic run |
| 128-token generation | 32.02 tok/s | Same December 18 synthetic run; no speculative decoding |
| Speculative decode probe | 31.13 tok/s without DFlash2; 59.12 with 3 draft tokens | Updated-stack matched short probe; 7 tokens reached 51.52, 15 reached 23.47 |

The synthetic probe and agentic rerun are different workloads and software profiles. The 59.12 tok/s result is a short matched probe, not the expected decode rate for the coding suite. In the full rerun, Muse used three DFlash2 draft tokens; the optimized setup is part of the result.

## 64K rerun on December 28

On December 19 we also ran the suite with 65,536 tokens per slot. On December 28 we repeated that 64K configuration twice with llama.cpp b13792 instead of b13515. The other results in this review were not rerun.

The host changed too: the B70 moved from a PCIe 4.0 x8 slot to a PCIe 4.0 x16 slot. These runs cannot separate the effect of the llama.cpp build from the effect of the wider link.

| Metric (64K per slot) | Dec 19 (b13515, x8) | Dec 28 run 1 (b13792, x16) | Dec 28 run 2 (b13792, x16) |
| --- | ---: | ---: | ---: |
| Coding projects clean / hidden tests | 7/7, 53/53 | 7/7, 53/53 | 7/7, 53/53 |
| Objective answers passing every check | 14/16 | 14/16 | 14/16 |
| Solo native decode | 41.74 tok/s | 57.28 tok/s | 57.39 tok/s |
| Solo wall time | 352.37 s | 389.30 s | 354.50 s |
| Five-agent wall time | 307.83 s | 280.68 s | 291.92 s |
| Five-agent aggregate throughput | 44.17 tok/s | 45.62 tok/s | 46.25 tok/s |
| Near-limit exact retrievals | 5/5 | 5/5 | 5/5 |
| Near-limit wall time | 1,156.58 s | 958.10 s | 957.52 s |
| Peak sampled GPU-resident VRAM | 18.54 GiB | 18.54 GiB | 18.56 GiB |

Solo decode was faster, but solo wall time did not clearly improve: the model took 16 turns in each new run against 9 on December 19. Each new run also had one tool-call error in a solo task.

The near-limit test sends five prompts of about 59,000 tokens at once and asks each to return an identifier exactly. It checks capacity and retrieval on repetitive synthetic input, not general long-context quality. We also tried 128K per slot on December 19, where only 1 of 5 retrievals was exact; that configuration was not rerun.

## Reasons to consider it

- **Full correctness on this coding suite:** 53/53 hidden tests and 7/7 clean projects across solo and concurrent runs.
- **Best solo coding time in this comparison:** 354.74 seconds for its two solo projects, versus 588.55 seconds for Inkling under the same rerun harness.
- **The concurrent workload stayed reliable:** all five projects passed their hidden tests and self-written test checks.
- **Speculative decoding helped in a controlled probe:** DFlash2 at three draft tokens improved the short matched Muse probe from 31.13 to 59.12 tok/s. Longer draft lengths were slower, so the setting matters.
- **Broad published modalities and formats:** Meta lists text, image, and video input, plus BF16, NVFP4, GGUF, packed INT4, and ExecuTorch exports.

## Reasons to wait or avoid it

- **This is still a small coding suite:** two solo and five concurrent projects do not establish broad coding quality or reliability.
- **Two objective answers were imperfect:** 14/16 passed every check even though the mean check fraction was 98.21%.
- **The concurrency speed result was not the fastest:** Qwen 3.8 completed the five-agent phase in 182.05 seconds versus Muse's 301.00; it used a different vLLM XPU profile, so this is not a pure model comparison.
- **The million-token maximum was not tested:** the largest configuration tried was 128K per slot, and the 64K retrieval test is too narrow to establish long-context quality.
- **Image and video weren’t exercised:** this benchmark tests coding and text tasks, not the model's multimodal capabilities.
- **Memory reporting is partial:** sampled GPU residency was recorded, but allocated VRAM, GTT, and system RAM were not measured.
- **The chat format changed from 1.0:** existing integrations need the correct 1.5 template and reasoning values.

## Alternatives worth considering

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Inkling 2 Mini](https://thinkingmachines.ai/model-card/inkling-2-mini/) | Concurrent output throughput matters and you want to test a looped MoE model | In this suite it had lower coding correctness and a slower solo completion; text and image input only | Same Arc Pro B70 rerun: 5/7 clean projects and 49/53 hidden tests; see our [Inkling 2 Mini review]({{< relref "inkling-2-mini-local-review.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Five-agent turnaround is your main measure | Different vLLM XPU stack, 64K context, and MTP setup; comparison is of deployed profiles, not architectures | Rerun: 182.05 s for five-agent tasks and 60.47 tok/s aggregate throughput versus Muse's 301.00 s and 43.91 tok/s |

The Muse–Inkling comparison uses the same updated Vulkan stack, fixed tasks, and grading rules. Qwen uses a different serving stack and context profile, so treat its results as a comparison of deployed configurations rather than a controlled architecture head-to-head.

## Run a reproducible local trial

Meta's documented GGUF download command is:

```sh
hf download meta-models/Muse-Glimmer-1.5-30B-GGUF --local-dir ./muse-glimmer-1.5-gguf
```

The benchmark used Muse's INT4 Q4_K GGUF model and separate DFlash2 draft artifact. Keep the files together and follow the current [deployment guide](https://dev.meta.ai/docs/muse-glimmer/deploy) for the runtime you choose. The tested run used llama.cpp b13515 on Vulkan, Mesa 26.3.2, five slots, an 81,920-token unified pool, a 16,384-token per-slot cap, Q8_0 KV, six CPU threads, batch 256, microbatch 128, and DFlash2 capped at three draft tokens. The full command and run artifacts are preserved in the linked benchmark report.

For a reproducible comparison, pin the model hash and runtime, use the same tasks and context limits, and report single-user and concurrent phases separately. Image and video tasks, cold and warm first-token latency, and million-token context quality remain unmeasured. The December 28 reruns used llama.cpp b13792 with 64K slots.

## Final recommendation

Muse Glimmer 1.5 is the strongest coding result in this particular comparison: it passed every hidden test, built all seven projects cleanly, and finished the solo work faster than Inkling. Its optimized short decode probe also responded well to DFlash2. The main caveat is workload shape: Inkling produced more aggregate concurrent output, while Qwen finished the five-agent phase fastest using a different serving stack.

Use these results as evidence for one Arc Pro B70 configuration, not as a universal ranking. The one-million-token context, image/video quality, and blind writing preference still need direct tests.

## Sources, test files, and updates

- Meta model overview, versions, architecture, and license: <https://dev.meta.ai/docs/muse-glimmer>
- Meta checkpoint formats, sizes, and download steps: <https://dev.meta.ai/docs/muse-glimmer/get-the-model>
- Meta prompting, chat templates, tools, and multimodal input: <https://dev.meta.ai/docs/muse-glimmer/prompting>
- Meta deployment guide: <https://dev.meta.ai/docs/muse-glimmer/deploy>
- Hugging Face collection: <https://huggingface.co/collections/meta-models/muse-glimmer-1x>
- [December 19 three-model rerun](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/rerun-2026-12-19/README.md)
- [December 18 synthetic throughput and reproduction details](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/README.md)
- [Original agentic coding benchmark and methodology](https://github.com/apexarcology/homelab/blob/6111ba06a4f8ee36b0d7f88cca511319b09cc0d5/docs/hardware/benchmarks/heavyarms-glimmer-inkling-2026-12-18/agentic/README.md)
- Raw turns, generated code, hidden-test outputs, and server logs: retained on Heavyarms; not linked publicly
- Disclosures: no sponsorship or affiliate links
- Changes since initial review: replaced source-only assessment with the December 18–19 local benchmark results

---

<small>**Updated December 29, 2026:** Added the December 28 reruns of the 64K configuration (llama.cpp b13792, with the card now in a PCIe x16 slot), plus the December 19 64K and 128K context results. Revised the long-context caveat and the last-tested date. The 16K results and model comparisons are unchanged.</small>

---
title: "Muse Glimmer 1.5 on an Arc Pro B70: clean coding results, tuned decode"
date: 2026-12-19
description: "A measured local review of Muse Glimmer 1.5 INT4 on Intel Arc: coding tasks, objective scenarios, speculative decoding, memory use, and what remains untested."
categories: ["benchmarks"]
tags: ["muse glimmer", "meta", "local models", "multimodal"]
draft: false
---

On December 19, 2026, our coding agent took a little under six minutes to finish two projects with Muse Glimmer 1.5. On December 28 we tried them again. We had gone from about 42 tokens a second to 57. The first time through we waited another 37 seconds for the projects to finish.

We checked the turn counts for those two jobs. On December 19 it took 9 turns. On December 28 it took 16. We ran it again and got 16 turns the second time too.

Those are the [64K runs](#64k-rerun-on-december-28). We also had five agents working at the same time on the same Intel Arc Pro B70. Between the two solo projects and the five we ran together, Muse passed all 53 hidden tests.

We ran the first set of tests December 18–19, 2026, using llama.cpp and Vulkan. We last ran the 64K configuration on December 28, 2026.

## What we gave the agents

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

### The tests we kept out of the projects

We gave each agent a fresh workspace and checked the result against the tests it wrote and the ones we kept separate. We also gave Muse twelve scenarios with two seeds each. We could grade 16 answers automatically. We can repeat this comparison with the same seven projects. We'd need a lot more projects to know how often we'd get the same result on other code.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 2/2 clean; 28/28 hidden tests; 30/30 self-written tests | Both solo builds passed the recorded completion criteria |
| Five-agent coding workload | 5/5 clean; 25/25 hidden tests; 111/111 self-written tests | All five concurrent projects completed and passed grading |
| Total coding suite | 7/7 clean; 53/53 hidden tests | Muse retained full correctness across both phases |
| Objective scenarios | 14/16 answers passed every check; 98.21% mean objective check fraction | High average check coverage, but two answers missed at least one check |
| Blind writing preference | Pending | No preference result is available |

We wrote our own versions of the projects based on the comparison screenshots we had. We didn't have the original benchmark code or prompts. On one of those projects Inkling sent a request that went over our 16,384-token limit before it could write tests. We'd need to run it with more room to see how it does on that database project.

## Picking a draft length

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

On a short prompt we got 31.13 tok/s with Muse on its own. With DFlash2 drafting three tokens at a time we got 59.12. We tried seven and then fifteen. By fifteen we were down to 23.47 tok/s, slower than when we started.

We set the draft length to three for the December 19 coding run. On the two solo projects we measured 41.45 tok/s while Muse was generating and 40.13 tok/s from the client side once we included the wait for the response. The December 18 synthetic tests used an older build and driver.

## 64K rerun on December 28

On December 19 we ran the same tasks again with 65,536 tokens per slot. We repeated that configuration twice on December 28. By then we'd upgraded llama.cpp from b13515 to b13792 and moved the B70 from a PCIe 4.0 x8 slot to a PCIe 4.0 x16 slot.

We changed both at once, so we can't tell how much of the difference came from upgrading llama.cpp and how much came from moving the card. We only repeated the 64K configuration.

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

The second time we ran the solo projects on December 28, we got within a little over two seconds of the December 19 time. Both new runs took 16 turns, and in each run the agent had one tool call fail on a solo project. We were getting the tokens back faster each time the agent asked. It kept going back for more turns.

We also sent five prompts of about 59,000 tokens at once. We asked the model to return an identifier from each prompt exactly as we sent it. We got all five back on all three 64K runs. When we tried 128K per slot on December 19 we got one out of five. We haven't repeated the 128K test. The prompts repeat a lot of text, so we'd still want to try this with code from an actual project.

## How the other models did on the same projects

With the original 16K slots, Muse took 301 seconds to finish all five projects. Inkling finished in 284.13 seconds. For the two solo projects, Muse finished almost four minutes ahead of Inkling.

All seven Muse projects passed the tests. On the separate scenarios we got 14 of 16 answers through every automated check. The average across the individual answers was 98.21%. We still need to do the blind writing comparison.

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Inkling 2 Mini](https://thinkingmachines.ai/model-card/inkling-2-mini/) | Concurrent output throughput matters and you want to test a looped MoE model | In this suite it had lower coding correctness and a slower solo completion; text and image input only | Same Arc Pro B70 rerun: 5/7 clean projects and 49/53 hidden tests; see our [Inkling 2 Mini review]({{< relref "inkling-2-mini-local-review.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Five-agent turnaround is your main measure | Different vLLM XPU stack, 64K context, and MTP setup; comparison is of deployed profiles, not architectures | Rerun: 182.05 s for five-agent tasks and 60.47 tok/s aggregate throughput versus Muse's 301.00 s and 43.91 tok/s |

We could keep the Vulkan setup and the grading the same for Muse and Inkling. For Qwen we switched to vLLM with a different context size and decoding setup. Qwen took 182.05 seconds to finish the five concurrent projects, the fastest time we measured on this machine.

## Which Muse we used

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

The 14.60 GiB download covers the text model. The DFlash2 draft model we used and the vision projector are separate downloads. We only tried text.

## How much of the card we used

| Checkpoint | Published runtime | Published size | Our result |
| --- | --- | --- | --- |
| BF16 | vLLM, SGLang, Transformers, post-training | 59.6 GB | Not tested |
| NVFP4 | vLLM and SGLang on NVIDIA Blackwell GPUs | 17.4 GB | Not tested; this benchmark used Intel Arc |
| GGUF INT4 Q4_K | llama.cpp | Tested text model 14.60 GiB; separate vision and draft artifacts | 16.89 GiB peak sampled GPU-resident VRAM in the updated agentic rerun |

We saw 16.89 GiB resident on the card at the highest sample during the main rerun. We sampled once a second, so we could have missed a higher value between samples. We didn't measure total allocations, GTT or system RAM.

Meta also distributes ExecuTorch builds for Muse Inference. If you're using that route, you can pick the export for the device you're running it on.

## Moving from 1.0 to 1.5

Meta kept the 1.0 text decoder architecture and changed the weights, vision encoder and chat template. The 1.5 release adds video input, the Muse Spark Open format and an advertised context window of a million tokens. Meta recommends 1.5 for new work.

One thing to check when moving an existing client over is which template the server or tokenizer applies. Version 1.5 has named reasoning levels, commentary messages and parallel tool calls. If you have 1.0 special tokens in your prompts, you'll need to update those too.

Of the 52 decoder layers, 13 use full attention and the rest use a sliding window. The model card lists a million tokens. The longest context we tried was 128K per slot. We still need to measure how much memory we'd use and how long we'd wait at the advertised maximum.

## Running it on the B70

Here's the command Meta gives for downloading the GGUF files.

```sh
hf download meta-models/Muse-Glimmer-1.5-30B-GGUF --local-dir ./muse-glimmer-1.5-gguf
```

We used the INT4 Q4_K GGUF with the separate DFlash2 draft model. Meta's [deployment guide](https://dev.meta.ai/docs/muse-glimmer/deploy) covers the other runtimes. The December 19 report below has the full command and run files for the five 16K slots we used with llama.cpp b13515 on December 19.

For the December 28 numbers use b13792 with 64K per slot. To compare those with December 19, keep the model hash, prompts and context fixed and time the solo and concurrent projects separately. We haven't measured cold and warm first-token latency, image or video quality, or what happens at a million tokens.

## What we'd check on the next run

In the December 19 comparison Muse passed 53 of 53 hidden tests. Inkling passed 49 and Qwen passed 50.

We'd leave the card in the same slot and change one thing at a time. We'd put the turn count next to the time it took to finish each project. That's the part we would have missed looking at tokens per second alone.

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

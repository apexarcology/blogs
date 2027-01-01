---
title: "Muse Glimmer 1.5 review on the Intel Arc Pro B70"
slug: "muse-glimmer-1-5-review-on-the-intel-arc-pro-b70"
aliases:
  - "/posts/2026/12/muse-glimmer-1.5-on-an-arc-pro-b70-clean-coding-results-tuned-decode/"
date: 2026-12-19
description: "Muse Glimmer went from 42 to 57 tokens a second on our Arc Pro B70. We checked how many turns the coding agent took and how long we waited for the code."
categories: ["benchmarks"]
tags: ["muse glimmer", "meta", "local models", "multimodal"]
draft: false
---

On December 19, 2026, we gave our coding agent two projects to work on one at a time. With Muse Glimmer 1.5 on Heavyarms, our Intel Arc Pro B70 was giving us about 42 tokens a second. We had both projects back in a little under six minutes.

On December 28 we were getting 57 tokens a second out of the same card. If I give the coder those same two projects, how much sooner do I get the code back?

The first time through I had to wait another 37 seconds.

We ran them again. This time we finished a little over two seconds behind the December 19 run.

## 64K rerun on December 28

For those three runs we gave each slot 65,536 tokens. In between the two dates we moved the B70 from a PCIe 4.0 x8 slot to a PCIe 4.0 x16 slot and upgraded llama.cpp from b13515 to b13792.

Now, granted, we changed two things at once. We'd have to leave the card in the same slot to see how much of that difference we can get just by changing the build. On December 28 we only reran the 64K configuration.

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

Take a look at the two December 28 runs. At 57.28 and 57.39 tok/s, I'd have a hard time telling them apart watching Muse type. By the time we had both projects back there was almost 35 seconds between them.

So we went back and counted the turns. The coder took 9 turns on December 19. On December 28 it took 16. Both times.

Each December 28 run also had one failed tool call on a solo project. We don't know how much time that cost us.

The five projects we ran together finished sooner on both December 28 runs. All seven projects passed the same 53 hidden tests each time.

### Five long prompts on one card

For another check we put a different identifier in each of five prompts, about 59,000 tokens apiece, and sent them all at once. All Muse had to do was give us back the identifier from each prompt exactly as we sent it.

At 64K per slot we got five out of five on December 19 and on both December 28 runs. On December 19 we also tried 128K per slot. We got one out of five.

We haven't repeated the 128K run. Most of the text in these prompts repeats. I'd still like to try it with that much code from a project and see what it can find.

## The seven projects we gave Muse

| Setting | Value |
| --- | --- |
| CPU / GPU | AMD Ryzen 7 5800X; Intel Arc Pro B70, 32 GiB |
| Runtime / backend | llama.cpp b13515, Vulkan; Mesa 26.3.2; Vulkan SDK loader 1.4.370 |
| Model / checkpoint | Muse Glimmer 1.5 INT4 Q4_K GGUF; [SHA-256 below](#the-muse-glimmer-files-on-heavyarms) |
| Serving | Five slots, 81,920-token unified pool, 16,384-token per-slot cap, Q8_0 KV, flash attention on, six CPU threads, batch 256, microbatch 128 |
| Speculative decoding | DFlash2, maximum three draft tokens in the main rerun |
| Agent prompts | Temperature 0.2, seed 42; bounded turn and output-token budgets |
| Workload | Two solo coding projects, five concurrent coding agents, and twelve single-response scenarios with two seeds each |
| Procedure | Sequential model runs; generated workspaces were independently graded against hidden tests |

### Checking the code a second time

The December 19 comparison with Inkling used 16,384 tokens per slot. Two projects went to the coder one at a time. For the other five we gave each agent a clean workspace and started all five on the B70 at once.

Between them those five agents wrote 111 tests. All 111 passed. Our grader had another 25 tests the agents hadn't seen. The code passed those too.

The last two rows are for a separate set of twelve scenarios. We tried each one with two seeds and could grade 16 replies automatically.

| Task | Result | What it shows |
| --- | --- | --- |
| Solo coding projects | 2/2 clean; 28/28 hidden tests; 30/30 self-written tests | Both projects passed our tests and the agent's own tests |
| Five-agent coding workload | 5/5 clean; 25/25 hidden tests; 111/111 self-written tests | All five concurrent projects completed and passed grading |
| Total coding suite | 7/7 clean; 53/53 hidden tests | All seven projects passed our hidden tests |
| Objective scenarios | 14/16 answers passed every check; 98.21% mean objective check fraction | Two replies missed at least one check |
| Blind writing preference | Pending | No preference result is available |

Two of those 16 replies missed at least one check. We still have to do the blind writing comparison.

We had screenshots from the original comparison, so we wrote our own versions of the projects. We didn't have the code or the prompts that went with those screenshots. That gives us seven jobs we can repeat here on Heavyarms. We'd need to try a lot more code before I'd expect to get 53 out of 53 every time.

## How we ended up with three draft tokens

With DFlash2, a draft model takes a guess at the next few tokens and Muse checks them. On a short prompt Muse gave us 31.13 tok/s by itself. Having DFlash2 guess three at a time got us up to 59.12. At seven we got 51.52.

At fifteen we were down to 23.47. We'd have been better off turning it off.

We used three for the December 19 coding run. While Muse was generating on the two solo projects the server reported 41.45 tok/s. From the client side we got 40.13 tok/s once we included the wait for the first token.

The December 18 synthetic tests in the table used an older build and driver. We measured 31.13 and 59.12 on the same updated setup.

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

## How the other models did on the same projects

Say we have five cards ready for the coder and we want to run them all at the same time. With 16K per slot, Inkling 2 Mini finished in 284.13 seconds and Muse took 301.00, including grading. Inkling had four projects pass. We waited another 17 seconds for Muse and got all five back passing.

Now give the coder one project at a time. Muse finished the two solo projects almost four minutes sooner than Inkling. Both times exclude final grading.

On the database project Inkling went over the 16,384-token limit before it could write tests. We'd have to give it more room to see how it does on that one.

| Model and version | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Inkling 2 Mini](https://thinkingmachines.ai/model-card/inkling-2-mini/) | Concurrent output throughput matters and you want to test a looped MoE model | In this suite it had lower coding correctness and a slower solo completion; text and image input only | Same Arc Pro B70 rerun: 5/7 clean projects and 49/53 hidden tests; see our [Inkling 2 Mini review]({{< relref "/posts/models/inkling-2-mini-review-on-the-intel-arc-pro-b70.md" >}}) |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Five-agent turnaround is your main measure | Different vLLM XPU stack, 64K context, and MTP setup; comparison is of deployed profiles, not architectures | Rerun: 182.05 s for five-agent tasks and 60.47 tok/s aggregate throughput versus Muse's 301.00 s and 43.91 tok/s |

Qwen had all five concurrent projects back in 182.05 seconds. For that run we used vLLM on XPU with a different context size and decoding setup. For Muse and Inkling we could keep the same Vulkan setup and grader.

Across all seven jobs Muse passed all 53 hidden tests. Qwen passed 50 and Inkling passed 49.

## The Muse Glimmer files on Heavyarms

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

The 14.60 GiB download is for the text model. The DFlash2 draft model and the vision projector are separate files. We only tried text.

## How much of the card we used

| Checkpoint | Published runtime | Published size | Our result |
| --- | --- | --- | --- |
| BF16 | vLLM, SGLang, Transformers, post-training | 59.6 GB | Not tested |
| NVFP4 | vLLM and SGLang on NVIDIA Blackwell GPUs | 17.4 GB | Not tested; this benchmark used Intel Arc |
| GGUF INT4 Q4_K | llama.cpp | Tested text model 14.60 GiB; separate vision and draft artifacts | 16.89 GiB peak sampled GPU-resident VRAM in the updated agentic rerun |

With five 16K slots the highest reading we got was 16.89 GiB. At 64K per slot we saw a high of 18.56 GiB over the three runs. We checked once a second and could have missed a peak in between. We didn't measure allocations, GTT or system RAM.

Meta also distributes ExecuTorch builds for Muse Inference. If you're using that route, you can pick the export for the device you're running it on.

## Moving from 1.0 to 1.5

Meta kept the 1.0 text decoder architecture and changed the weights, vision encoder and chat template. The 1.5 release adds video input, the Muse Spark Open format and an advertised context window of a million tokens. Meta recommends 1.5 for new work.

One thing to check when moving an existing client over is which template the server or tokenizer applies. Version 1.5 has named reasoning levels, commentary messages and parallel tool calls. If you have 1.0 special tokens in your prompts, you'll need to update those too.

Of the 52 decoder layers, 13 use full attention and the rest use a sliding window. The model card lists a million tokens. The longest context we tried on the B70 was 128K per slot.

## Running it on the B70

Here's the command Meta gives for downloading the GGUF files.

```sh
hf download meta-models/Muse-Glimmer-1.5-30B-GGUF --local-dir ./muse-glimmer-1.5-gguf
```

We used the INT4 Q4_K GGUF, the separate DFlash2 draft model and llama.cpp b13515. The December 19 report below has the full command and run files for the five 16K slots. Meta's [deployment guide](https://dev.meta.ai/docs/muse-glimmer/deploy) covers the other runtimes.

For the December 28 runs we used b13792 with 64K per slot. We haven't measured how long it takes to get the first token back cold or warm, how it handles images or video, or how much time and memory a million-token request would take.

## The seven extra turns

I'd like to go back through the two solo jobs separately. Did the coder take all seven extra turns on the project with the failed tool call, or did it go back for more on both projects?

For the next comparison we'd leave the B70 in the same slot, try both builds of llama.cpp and put the turn count next to the time for each project.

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

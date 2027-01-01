---
title: "Replacing llama.cpp with B-Line on an Arc Pro B70"
date: 2027-01-01
description: "How we tested B-Line against llama.cpp on one Intel GPU, moved Muse Glimmer and Qwen4 to it, and kept Inkling where it was."
categories: ["benchmarks"]
tags: ["b-line", "llama.cpp", "intel arc", "local models", "muse glimmer", "qwen4"]
draft: false
---

Muse Glimmer is the default model for our coding agents in the homelab. We can have several agents working on different projects at the same time, all sharing one Intel Arc Pro B70 with 32 GiB of memory.

With llama.cpp, it took a little over three minutes for Muse to start responding to a 64K-token prompt. If we gave the agents the same projects and required the code to pass the same tests, how much sooner could they finish?

We ended up moving Muse Glimmer and Qwen4 to [B-Line](https://github.com/nxtlvlyt/b-line). With Muse, our agents finished seven coding projects in 2 minutes and 24 seconds. The same projects took 9 minutes and 21 seconds with llama.cpp.

| Model | What we use now | Why |
| --- | --- | --- |
| Muse Glimmer 1.5 30B | B-Line | Passed our checks with a shorter stability test than planned |
| Qwen4 35B-A3B | B-Line | Passed API, stability and speed checks. We skipped the quality comparison |
| Inkling 2 Mini | llama.cpp | B-Line dropped the arguments from tool calls |

## How we picked B-Line

We tried four ways of serving Muse Glimmer 1.5 30B on the B70. Our goal was to get a correct result at least 20% faster than we could with llama.cpp.

We gave each engine five 64K slots and ran two coding projects individually and another five concurrently. We also timed how long it took to get the first token back on a 64K prompt and checked whether the model could call more than one tool at a time.

| Measure | llama.cpp | B-Line | Intel Arc Inference Server 2.0.0 | Strata 0.2.47 |
| --- | ---: | ---: | ---: | ---: |
| Hidden tests passed | 53/53 | 53/53 | 53/53 | 53/53 |
| Two solo coding projects | 372 s | 82 s | 111 s | 164 s |
| Five concurrent projects | 286 s | 47 s | 42 s | 133 s |
| First token, 64K prompt | 186 s | 27 s | 33 s | 135 s |
| Parallel tool-call scenarios | 2/2 | 2/2 | **0/2** | 2/2 |

We ran the first round once per configuration. For the llama.cpp project times we used the average of two runs from two days earlier. We measured its first token latency the same day as the other three.

Intel Arc Inference Server finished the five concurrent projects five seconds ahead of B-Line. We then asked it for the weather in two cities. It told us it needed to make two tool calls and then made none. We never figured out why. Our agents need to be able to call tools, so we spent the rest of the time we had on B-Line.

Strata was the only other engine where we could use the same weights and draft model files we used with llama.cpp. B-Line and the Arc server each use their own weights and drafters. That matters if you're trying to figure out how much of the improvement you can attribute to the engine itself.

We ran these tests on one machine between December 30, 2026 and January 1, 2027. With one GPU, every time we want to try another configuration we have to take our local models offline. We ran the tests overnight and put the production services back at the end of each window.

## How we checked the quality of Muse's work

All four configurations passed all 53 hidden tests. That covered seven small coding projects. We wanted to know how often we could repeat that result and how Muse would do on tasks outside those seven projects.

Before starting the longer runs we wrote down what we wanted B-Line to pass. We used 710 items from HumanEval+, MBPP+, GSM8K and BFCL for the quality comparison, including tool calling. We ran the generated code in a sandbox.

| What we checked | What we wanted to see |
| --- | --- |
| API behavior | B-Line passes every check llama.cpp passes |
| Quality | On the same items, no more than 2 points below llama.cpp overall, and no set more than 4 below |
| Agent suite | All hidden tests, exact retrieval and parallel tool calls on each of five runs per engine |
| Speed | At least 20% faster to a correct result |
| Stability | A soak with no GPU faults, crashes, hung or garbled replies, and no steady memory growth |
| Recovery | 20 model switches and 20 restarts with no wedged GPU |
| Network | No outbound connections from the engine |

Here's how the five runs went.

| Measure | llama.cpp b13792 | B-Line v1.5.13.2 |
| --- | ---: | ---: |
| Agent suite, mean of five runs | 561 s | 144 s |
| Retrieval probe, five agents near 64K | 950 s | 136 s |
| GPU energy, agent suite | 45.2 Wh | 14.1 Wh |
| GPU energy, retrieval probe | 93.7 Wh | 22.3 Wh |
| Quality, 710 public items | 666 | 669 |
| Agent suite hidden tests | 53/53 in four runs, 52/53 in one | 53/53 in all five |

The agents finished the coding projects 3.9 times as fast with B-Line and passed all 53 hidden tests on each run. When we had five agents retrieve information from prompts close to 64K tokens, the same work went from almost 16 minutes to a little over two.

We used a 4 GiB cap on B-Line's second-tier cache for the timing and energy measurements. We ran the 710 quality questions without the cap, using the same image and weights. B-Line passed every API check. The one check llama.cpp missed was outside the acceptance criteria.

The GPU averaged about 269 W under continuous load, pretty close to its 275 W limit. With llama.cpp the GPU used 3.2 times as much energy to finish the agent suite as it did with B-Line. We used the card's own energy counter for both workloads. We didn't measure power at the wall.

We also had the GPU broker switch models 20 times. Between those switches, 20 restarts and 3 reloads after sitting idle, we had no failures. The slowest cold start took 29 seconds with the weights already in the file cache.

### How much of that was the draft model?

Both setups use speculative decoding. A smaller model guesses the next few tokens and Muse checks them. We were using a different draft model with B-Line, so we turned drafting off on both sides and ran each workload once more.

| Workload | llama.cpp with drafter | B-Line with drafter | llama.cpp without drafter | B-Line without drafter |
| --- | ---: | ---: | ---: | ---: |
| Agent suite | 561 s | 144 s | 982 s | 595 s |
| Retrieval probe | 950 s | 136 s | 973 s | 142 s |

Turning off the drafter took B-Line from 144 seconds to 595 on the coding projects. It was still about 1.7 times as fast as llama.cpp. On retrieval, turning off the drafter only added six seconds to B-Line's time. We still had most of the improvement we were looking for on long prompts.

## Why was B-Line holding on to 13 GiB of system memory?

We made it through about ten hours of requests across our first two stability runs without losing a reply or getting garbled output. We had set a 5% limit on host memory growth. We went over it both times.

We initially looked at the wrong cache. We had enabled B-Line's second-tier KV cache so it could reuse work from previous conversations. We hadn't told it how much system memory it could use. Left to size itself, it can use a quarter of the free memory on the host. On our machine that came out to 17 GiB.

The amount it keeps in memory depends on the last 64 conversations. As those conversations change, the cache grows and shrinks. We were picking up that change in our memory measurements. We set `--kv-spill-gib 4` and ran it again.

| Soak | No cap, first | No cap, second | 4 GiB cap |
| --- | ---: | ---: | ---: |
| Hours | 6.24 | 3.78 | 4.0 |
| Requests | 4,743 | 2,864 | 3,005 |
| Garbled or lost replies | 0 | 0 | 0 |
| Wrong answers | 0 | 0 | 1 |
| Host memory growth | 7.3% | 13.1% | 0.3% |
| Peak engine system RAM | 12.7 GiB | 12.6 GiB | 4.7 GiB |

The one wrong answer in the third run was 504965 for 833 × 605.

We had planned to run the capped test for 10 hours. We accepted the four hours we had at 4 GiB, with 0.3% growth over 3,005 requests. After we moved Muse over, we raised the cap to 12 GiB to keep more conversations in memory. **We still need to run the stability test at the 12 GiB we use today.** We didn't run the same soak on llama.cpp, so we have no baseline for how its memory usage would have changed over those hours.

## The first time we switched Muse over, it didn't start

Our agents kept using the same model name, port and key. We changed the service behind the GPU broker.

```mermaid
flowchart LR
  C[Agents and apps] --> G[Model gateway]
  G --> B[GPU broker]
  B -->|Muse Glimmer| L1[B-Line]
  B -->|Qwen4| L2[B-Line]
  B -->|Inkling| L3[llama.cpp]
```

The broker loads one model at a time. We keep llama.cpp installed so we can put it back behind the same service name. We ended up doing that within a few minutes of moving Muse.

We use a stable path to identify the GPU we pass into the container. That path has colons in it. Podman uses colons to split up the arguments to `--device`. The production service failed to start and requests for Muse failed until we rolled back. We now have a small launcher script look up the device node before starting the container.

One of the checks we had marked as passed was network access. We watched for outbound connections from B-Line during testing and never saw it make one.

The production container still had a route to the internet and the rest of our LAN. We had been watching to see if B-Line used a route we didn't want it to have in the first place.

We moved the container to an internal network with no route out and bound the port to loopback only. When we test the production unit again, we want to try making a connection from inside the container and verify that it fails.

Running Podman rootless also meant we had to turn off several of the systemd protections we had on the llama.cpp service and remove the unit's CPU limit. The container drops all capabilities and has its own memory and process limits.

## We moved Qwen4 over without a quality comparison

B-Line's author also publishes weights for Qwen4 35B-A3B. We tried the same long prompts with and without the drafter. On a 64K prompt we got the first token back in 7.3 seconds either way. With llama.cpp we had been waiting a little over a minute.

| Measure | llama.cpp b13368 | B-Line, no drafter | B-Line, with drafter |
| --- | ---: | ---: | ---: |
| Decode, coding prompt | 69.5 tok/s | 135.3 tok/s | 372.4 tok/s |
| 32K-token prompt | 36.0 s | 3.7 s | 3.7 s |
| 64K-token prompt | 74.4 s | 7.3 s | 7.3 s |
| Five long retrievals on one slot | 369 s | 37 s | 37 s |
| Peak GPU memory | 22.0 GiB | 22.0 GiB | 23.3 GiB |

We stopped the llama.cpp runs partway through and finished testing B-Line on its own. B-Line scored 631 out of 710. How would Qwen4 have done with the weights we were using on llama.cpp? We don't have that score.

**We dropped the quality comparison for Qwen4** and moved it over based on the other checks. We ran Qwen4 with thinking off throughout. Our earlier [Qwen4 review]({{< relref "/posts/models/qwen4-35b-a3b-review-on-the-intel-arc-pro-b70.md" >}}) covers the model itself.

B-Line passed all 26 API checks, including the three llama.cpp missed. It found all 20 needles in the long prompts and recalled all 320 items from earlier conversations.

The coding agents got 48 of 53 hidden tests on each of three runs. All five misses were on the same database project. We got 9 of 14 on that one every time and passed everything on the other six projects.

We sent 1,740 requests over an hour. We didn't get any garbled replies or GPU faults. We did get 8 wrong answers out of 443 multiplication questions, all involving three-digit numbers. An hour is as long as we've run the stability test on Qwen4.

On this model we're using about 12 GiB more system RAM with B-Line than we did with llama.cpp. Most of that memory is locked, so the host can't swap it out. On the production service we tried 5 restarts, switched between Qwen4 and Muse 3 times and verified we could roll back to llama.cpp.

## Why we still use llama.cpp for Inkling

When we asked Inkling 2 Mini for the weather in Oslo, we could see the tool call the model generated.

```text
<|message_model|>get_weather<|content_invoke_tool_json|>{"name":"get_weather","args":{"city":"Oslo"}}<|end_message|>
```

For the same request, B-Line's chat API returned `get_weather` as the function name and also included it in the reply text. Here's what our agent got for the arguments.

```json
{}
```

We tried the other built-in chat template and got HTTP 400 on requests with tools. B-Line doesn't give us an option to change the parser.

Inkling passed 21 of the 26 API checks. We also queued eight requests on five slots and only got four complete replies back. We still need to look into what happened to the other four.

## What we're running now

We still use llama.cpp for Inkling. We'll try it again when B-Line changes how it parses tool calls.

For Muse, we now get the first token back on a 64K prompt in 27 seconds. With llama.cpp we'd still be waiting another two and a half minutes.

If you're running one of the supported models on a supported card and have time to take it offline, we'd start with a few requests from the applications you use. If you need to keep the exact weights you're using today, check that first. We used B-Line's own quantized weights for these comparisons.

B-Line releases frequently. Before we upgrade, we'll rerun the acceptance tests. For us that includes putting the actual service on the B70, checking what the container can reach and making sure we can switch back. We still owe ourselves a longer run on Qwen4 and ten hours with Muse at the cache size we're actually using.

*We received no sponsorship for this post. There are no affiliate links.*

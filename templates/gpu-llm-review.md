**Choose instead:** [Alternative model and the specific reason to prefer it.]

**Evidence:** [Hands-on / source-based overview]. Last tested: [date].

## Model at a glance

| Item | Details |
| --- | --- |
| Exact model / variant | [Organization/model ID; base, instruct, fine-tune, or distillation] |
| Model revision | [Commit/revision; release date] |
| Architecture / parameters | [Dense or MoE; total and active parameters where applicable] |
| Tested artifact | [Repository, filename, revision, format, quantization; checksum if available] |
| Download size | [GB; identify whether decimal GB or GiB] |
| Inputs and outputs | [Text, images, audio; distinguish advertised from tested] |
| Context | [Publisher maximum / configured limit / actually tested length] |
| License | [Exact license link; relevant conditions from the source] |
| Local availability | [Download access, supported runtime, any required account] |

## Can your hardware run it?

| Configuration | Evidence | Memory and context | Experience |
| --- | --- | --- | --- |
| [Actual tested machine] | Measured | [Peak RAM/VRAM or unified memory; context] | [Speed, responsiveness, limits] |
| [Other configuration, if useful] | Estimated / reported | [Assumptions and source] | [Unverified expectation] |

[Explain memory headroom for the OS, runtime, and KV cache. Download size alone
is not a memory requirement. On unified-memory machines, do not add RAM and VRAM
as though they were separate pools. Distinguish “loads” from “usable for this task.”]

## What I tested

| Setting | Value |
| --- | --- |
| CPU / GPU / memory | [Exact hardware; RAM and VRAM or unified memory] |
| OS / driver | [Versions] |
| Runtime / backend | [Ollama, llama.cpp, MLX, etc.; exact version/build] |
| Model / quantization | [Exact artifact from above] |
| Context / cache | [Configured context, KV cache type, actual input length] |
| Acceleration | [GPU offload, CPU threads, relevant backend settings] |
| Generation | [Temperature, top-p, top-k, seed if supported, output limit] |
| Prompt format | [Chat template; system prompt; thinking mode/budget] |
| Workload | [Single user or concurrency; tools/RAG enabled or disabled] |
| Procedure | [Warm/cold distinction, repetitions, summary statistic] |

## Real tasks: strengths and failures

<!-- Select tasks your readers actually use. Suggested starting set: coding with
executable tests; document questions grounded in supplied text; structured JSON
validated against a schema; instruction following; writing with a stated rubric.
Add multilingual, vision, or tools only when relevant. -->

| Task | Test and success criterion | Result | Why it matters |
| --- | --- | --- | --- |
| [Task 1] | [Prompt set, number of cases, pass rule] | [Passed/total; representative behavior] | [Practical consequence] |
| [Task 2] | [Prompt set, number of cases, pass rule] | [Passed/total; representative behavior] | [Practical consequence] |
| [Task 3] | [Prompt set, number of cases, pass rule] | [Passed/total; representative behavior] | [Practical consequence] |

### A result that worked

**Prompt:** [Exact prompt, or link to a long input.]

**Response:** [Representative excerpt.]

**Assessment:** [Check against the success criterion; explain any manual judgment.]

### A result that failed

**Prompt:** [Exact prompt.]

**Response:** [Representative excerpt.]

**Assessment:** [What went wrong, whether it repeated, and whether a workaround helped.]

## Speed and resource use

| Metric | Measured result | Conditions |
| --- | --- | --- |
| Cold model load | [Seconds / not measured] | [Loading and cache conditions] |
| Time to first token | [Seconds; median and range] | [Input length; warm/cold; streaming] |
| Prompt processing | [Input tokens/second / not measured] | [Prompt length; cached or uncached] |
| Generation speed | [Output tokens/second; median and range] | [Input/output lengths; context occupancy] |
| End-to-end completion | [Seconds] | [Task; include thinking tokens where applicable] |
| Peak memory | [RAM / VRAM / unified memory] | [Measurement tool; context; offload] |
| Power or energy | [Optional measurement / not measured] | [Method; wall versus device reading] |

[Do not substitute a synthetic throughput score for interactive response latency.
Link raw logs and note run count. Tokenizers can differ, so include task completion
time when comparing models. Report quality alongside speed.]

## Reasons to choose it

- [Observed strength + evidence + reader benefit.]
- [Observed strength + evidence + reader benefit.]
- [Observed strength + evidence + reader benefit.]

## Reasons to avoid it

- [Observed weakness + affected workload + practical consequence.]
- [Memory, latency, compatibility, or setup limitation.]
- [Capability or license constraint, with source; mark anything unverified.]

## Alternatives worth considering

| Model and tested variant | Prefer it when | Tradeoff | Evidence |
| --- | --- | --- | --- |
| [Alternative A] | [Specific reason] | [What you give up] | [Same-machine test / external source / untested] |
| [Alternative B] | [Specific reason] | [What you give up] | [Same-machine test / external source / untested] |

[Explain comparison fairness: same hardware and task set, comparable memory budget,
documented settings, and any differences. Keep publisher benchmarks separate from
your measurements; record benchmark version, harness, and prompting when citing them.]

## Run the exact setup

1. Install [runtime and tested version; official instructions].
2. Download [exact model artifact/revision; source link].
3. Run [verified command/configuration, including relevant settings].
4. Verify [expected model identity and a short successful response].

**Configuration / commands:** [Insert a fenced code block containing the commands
you actually tested. Include recovery steps for common errors you encountered.]

**Offline behavior:** [Tested with network disconnected / not tested. Note any
cloud fallback, remote tools, telemetry, or external retrieval in this setup.]

## Final recommendation

[State who benefits, who should skip it, and which alternative fits that reader.
Explain what evidence would change your verdict. Avoid a universal numeric rating
unless you publish a consistent scoring rubric.]

## Sources, test files, and updates

- Official model card: [URL]
- Exact tested weights / quantization: [URL and revision]
- License: [URL]
- Runtime documentation: [URL]
- Prompts, evaluation rules, configuration, and raw results: [URL]
- External benchmark claims, if used: [URL, date, and methodology]
- Disclosures: [Sponsorship, affiliate links, provided hardware, or none]
- Changes since initial review: [Date and material change; distinguish edits from retests]

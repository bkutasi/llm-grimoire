---
title: Reading benchmarks
updated: 2026-12-30
status: draft
tags: [evaluation, method]
---

# Reading benchmarks

A benchmark number is comparable only inside the same setup. Check the benchmark version, harness, quant, context size, token budget, hardware, and date before trusting a ranking.

## Where a number comes from

| Source | What it settles | What to check |
| --- | --- | --- |
| Model card and GGUF repository | Architecture, total and active parameters, license, file sizes, required llama.cpp build, vendor benchmark numbers | Harness and sampling. Vendor comparisons choose their own baselines and sometimes their own benchmark versions |
| Artificial Analysis | Third-party API or hosted evaluations and Progress Index v1 on recent model pages | AA pages mix AA-run and vendor-reported scores. Read the source label on each row. Recent pages often leave Intelligence Index blank and list Progress Index v1 instead |
| AI-Leaderboard.dev | Agentic Coding Index built from public coding, reasoning, and agentic benchmarks, with a source link on each raw score | Missing scores are imputed. Models with thin coverage carry a Preliminary ranking label. Click into the model for raw scores and their sources |
| TinyLeague | Official model-card and report scores for recent open-weight models, with source links, raw benchmark tables, and a conflict log when a card reports two settings | It aggregates published scores rather than running tests or calculating an index. Missing scores stay absent. Its data is CC BY 4.0, so credit Tiny League with the URL when quoting a table |
| OpenEvals Local LLM Leaderboard | Self-served GGUF and API runs on DeepSWE-113 and Terminal-Bench 2.1, with quant, harness, attempts, memory cost, and raw data | Covers selected models and quants. Read the setup and how many tasks were graded before comparing a local GGUF with a hosted model |
| Your machine | Fit, speed, and behavior on your prompts | Record the details listed below |

## Limits of a ranking

- Benchmark version and harness: SWE-bench Verified, Pro, and Multilingual are different tests. Terminal-Bench 2.1 and 4.1 differ, as do two agent scaffolds on the same model. Compare scores only within the same version and setup.
- Time limits and completion: HenchBench ran 26 assistant scenarios on one M3 Max with a 180-second wall-clock limit per scenario, then reported composite score, strict passes, completion, and speed separately. Stock Qwen4 scored 81.6 and Swift-Qwen4 scored 92.1, a gain the page ties to token-efficient post-training. Remove the clock and the order can change. Strict pass count and task completion are separate outcomes.
- Quantization and KV precision: the exact GGUF matters. Unsloth's table for Mistral 5 Nano puts average top-token agreement at 98.28% for 4-bit and 81.84% for its smallest 2-bit file. In HenchBench, Inkling 2 Mini scored 97.2 at 4-bit and 93.9 at BF16, a 3.3 point gap. Test the file you plan to run. In these notes, Q4_K_M or the closest vendor 4-bit K quant is the baseline, and higher quants are optional upgrades for tasks that need them.
- Context and memory placement: a model fast at 1K tokens can fall to about 7 tok/s at 28K when KV moves to system RAM, as in the 8 GB Ornith 9B test. An advertised 1M context is not a local target.
- Hardware and runtime: Apple MLX, NVIDIA CUDA, Vulkan, and CPU-only produce different speed. Do not carry an M5 Max or M3 Max tok/s result to a PC or an AMD APU. Prompt processing and token generation are different measurements.
- Composite scores: an index that mixes capability with speed, memory fit, license, or time limit answers a different question from "which model is smartest." Match the index to your constraint.
- Index versions: Artificial Analysis shows Progress Index v1 on recent pages, while older notes and vendor tables quote Intelligence Index v5.1 or v5.0.2. Values from different indices do not compare directly.

## Agreement between Artificial Analysis and AI-Leaderboard

Snapshot from 30 December 2026. AA is Progress Index v1. AI-Leaderboard is the Agentic Coding Index.

| Model | AA Progress v1 | AI-Leaderboard Agentic |
| --- | ---: | ---: |
| Muse Glimmer 1.5 30B | 324 | 69.8 |
| Qwen4-35B-A3B | 305 | 58.1 |
| Inkling 2 Mini | 300 | 46.7 |
| Nanbeige4.3-33B | 299 | 58.3 |
| Nanbeige4.3-3B | 281 | 37.0 |
| MiniCPM5-15B-A2.5B | 264 | 26.1 |
| Granite 4.2 8B | 215 | 11.5 |
| Ornith 1.5 9B | no entry | 23.6 preliminary |
| LFM2.5-24B-A2B | no entry | 14.0 preliminary |

The indices agree on the broad capability order for models they both cover: Muse Glimmer 1.5 leads, Qwen4, Inkling 2 Mini, and Nanbeige4.3-33B form the next group, then Nanbeige4.3-3B, MiniCPM5, and Granite 4.2 8B. Inkling 2 Mini and Nanbeige4.3-33B swap places, which fits their different mixes of general and agentic tests. Ornith 1.5 9B lands at 23.6 with a preliminary flag, below MiniCPM5 at 26.1. LFM2.5-24B-A2B is also preliminary at 14.0. Both missing-AA models have plenty of official scores in TinyLeague, and their AI-Leaderboard indices rest on a subset of those rows, so treat the index values as leads for testing.

## Finding details for a model missing from AA

1. Read the model card and its linked report first. That gives parameters, context, license, quant files, recommended sampling, and the lab's own benchmark table. Note which harness produced each number, because one card can list two settings for the same benchmark.
2. Check [Artificial Analysis](https://artificialanalysis.ai/models/releases) for a model page. Recent pages usually list Progress Index v1, with labels marking which scores AA ran and which came from the lab. If the model is missing, continue with the sources below.
3. Check [TinyLeague](https://tinyleague.org). It collects official model-card and report scores for open-weight models released since 5 April 2026, links each score to its source, and logs conflicts when a card reports two settings. For the gap models in this guide it currently carries 13 official rows for Ornith 1.5 9B, 15 for Ornith 1.5 35B-A3B, and 16 for LFM2.5-24B-A2B. It does not calculate a combined quality score, so use it to read the raw rows and see which harness produced them.
4. Check [AI-Leaderboard.dev](https://www.ai-leaderboard.dev/agentic_coding_index). Turn on the Open Weights / Self-Hostable filter and search the model. The bundle covers more models than AA, including Ornith 1.5 9B, Ornith 1.5 35B-A3B, and LFM2.5-24B-A2B. Its model view lists each benchmark, score source, weighting, and whether the ranking is preliminary. AI-Leaderboard is an aggregator and imputes missing benchmarks, so read its raw score list instead of relying on the single index number.
5. Check the [OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) for self-served GGUF and API runs. Its current models include Qwen4-35B-A3B, Inkling 2 Mini, Qwen3.8 models, Muse Glimmer 1.5, Flint v1.1, Mistral 5 Nano, and DeepSeek-V4.1-Flash. It has raw JSON for DeepSWE-113, Terminal-Bench 2.1, speed, and memory. Coverage does not yet include Nanbeige4.3-3B, MiniCPM5, or Ornith.
6. For the gaps, look for an independent llama.cpp run on the exact quant and hardware class. Examples here are the Ornith 9B 8 GB RX 7600M XT test and the 32 GB Mac Studio comparison in [community builds](community-builds.md). Many recent models have no independent public test yet. That absence belongs in your decision.

Raw public scores behind the missing-AA models above:

| Model | AA | AI-Leaderboard | Public raw scores |
| --- | --- | --- | --- |
| Ornith 1.5 9B | no page | 23.6 preliminary | Official rows in TinyLeague: GPQA-Diamond 86.4, HLE 20.2 without tools and 30.5 with tools, SWE-bench Pro 47.5, SWE-bench Verified 70.6, MCP-Atlas 54.2. Terminal-Bench 2.1 is 46.2 on Terminus-2 and 47.0 on Claude Code. AI-Leaderboard marks the index preliminary because it has only four benchmark inputs |
| Ornith 1.5 35B-A3B | no page | 35.4 | Official rows in TinyLeague: GPQA-Diamond 89.2, HLE 25.6 without tools and 33.4 with tools, SWE-bench Verified 79, SWE-bench Pro 59.6, DeepSWE v1.1 22, MCP-Atlas 70.2. Terminal-Bench 2.1 is 67.8 on Terminus-2 and 68.5 on Claude Code |
| LFM2.5-24B-A2B | no page | 14.0 preliminary | Official rows in TinyLeague: GPQA-Diamond 74.42, HLE 7.4, MATH-500 96.04, SciCode 32.71, IFBench 74.69, SWE-bench Verified 51.0 with the OpenCode harness, ToolSandbox 80.71. AI-Leaderboard uses five benchmark inputs for its preliminary estimate |

AA has a page for the older LFM2-24B-A2B release. Check the release date in the repository metadata before assuming a similar name is covered.

TinyLeague scores above come from its public dataset under CC BY 4.0: Benchmark data from Tiny League (https://tinyleague.org), CC BY 4.0.

## Record your own runs

Keep the model hash, quant file, llama.cpp build, backend, GPU and driver, context size, KV precision, active slots, reasoning effort, prompt tokens, output tokens, peak memory, other GPU jobs, and exact command. Use at least three varied prompts so prefix caching does not hide real speed. Include a long prompt to see prompt-processing cost and KV behavior.

The [llama.cpp guide](../docs/llama-cpp.md) covers serving commands, and [community builds](community-builds.md) separates vendor-run figures from independent tests.

## Sources

- [AI-Leaderboard Agentic Coding Index](https://www.ai-leaderboard.dev/agentic_coding_index)
- [TinyLeague](https://tinyleague.org) and its [data repository](https://github.com/nunodonato/tinyleague)
- [OpenEvals Local LLM Leaderboard](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard)
- [Artificial Analysis releases](https://artificialanalysis.ai/models/releases)
- [HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work)
- [Qwen4 vs Inkling same-machine comparison](https://joshuawarren.com/blog/inkling-vs-qwen4-harness-and-hardware-guide/)
- [Artificial Analysis on Muse Glimmer 1.5](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5)
- [Unsloth Mistral 5 NemoChonk quant table](https://unsloth.ai/docs/models/mistral-5-nemochonk)
- [Ornith 9B 8 GB test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith)
- [llama.cpp performance tips](https://github.com/ggml-org/llama.cpp/blob/master/docs/development/token_generation_performance_tips.md)

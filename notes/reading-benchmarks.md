---
title: Reading benchmarks
updated: 2026-12-30
status: draft
tags: [evaluation, method]
---

# Reading benchmarks

Scores compare only within the same benchmark version, harness, quant, context, and hardware.

## Sources

| Source | Use | Watch for |
| --- | --- | --- |
| Model card and GGUF | Specs, license, quant files, vendor scores | Labs choose their own baselines and settings |
| [Artificial Analysis](https://artificialanalysis.ai/models/releases) | Third-party tests and Progress Index v1 | Mixes AA-run and vendor scores. Read the label on each row |
| [AI-Leaderboard.dev](https://www.ai-leaderboard.dev/agentic_coding_index) | Agentic Coding Index from public coding, reasoning, and agentic tests | Imputes missing scores. Preliminary marks thin data |
| [TinyLeague](https://tinyleague.org) | Official model-card scores with source links | No combined index. Publishes conflicts. Data is CC BY 4.0 |
| [OpenEvals local](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) | Self-served GGUF and API runs on DeepSWE-113 and Terminal-Bench 2.1 | Selective coverage. Check quant, harness, attempts, and memory |
| Your machine | Real fit, speed, and behavior on your prompts | Record the full setup below |

## Limits of a ranking

- Benchmark versions differ. SWE-bench Verified, Pro, and Multilingual are separate tests. Terminal-Bench 2.1 and 4.1 differ, and the agent scaffold matters as much as the model.
- Time limits change the order. [HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work) ran 26 assistant scenarios on an M3 Max with a 180-second clock per scenario. Stock Qwen4 scored 81.6 and Swift-Qwen4 scored 92.1. Remove the clock and the order can move. Completion and strict passes are separate outcomes.
- Quantization matters. Unsloth's Mistral 5 Nano table shows 98.28% top-token agreement at 4-bit and 81.84% for its smallest 2-bit file. In HenchBench, Inkling 2 Mini scored 97.2 at 4-bit and 93.9 at BF16. Test the exact file you plan to run.
- Memory placement matters. In the [Ornith 9B 8 GB test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith), decode fell from 40.7 tok/s at short context to about 7 tok/s at 28.5K when KV moved to RAM. Advertised 1M context is not a local target.
- Runtime and hardware differ. Apple MLX, NVIDIA CUDA, Vulkan, and CPU-only produce different speeds. Prompt processing and token decode are separate. An index that mixes capability with speed or time limits answers a narrower question.

## Index scores

Scores are Artificial Analysis Progress Index v1 and AI-Leaderboard Agentic Coding Index.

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

Both indices agree on the broad order. Muse Glimmer 1.5 leads, followed by Qwen4, Inkling 2 Mini, and Nanbeige4.3-33B, then Nanbeige4.3-3B, MiniCPM5, and Granite 4.2 8B. Inkling and Nanbeige4.3-33B swap places. Ornith 1.5 9B (23.6) and LFM2.5-24B-A2B (14.0) have only preliminary AI-Leaderboard values and no AA page.

## Models missing from AA

1. Read the model card and report: parameters, context, license, quant files, sampling, vendor scores, and benchmark settings.
2. Check [AA releases](https://artificialanalysis.ai/models/releases). Recent pages list Progress Index v1 and mark AA-run vs vendor scores.
3. Check [TinyLeague](https://tinyleague.org). It aggregates official scores, links sources, and logs conflicts.
4. Check [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index). Turn on Open Weights and read the raw rows, weights, and Preliminary flag.
5. Check [OpenEvals local](https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard) for self-served GGUF runs.
6. Look for an independent llama.cpp test on the exact quant and hardware class. Many recent models have none yet.

| Model | Agentic | Official scores |
| --- | ---: | --- |
| Ornith 1.5 9B | 23.6 preliminary | GPQA-Diamond 86.4, SWE-bench Verified 70.6, SWE-bench Pro 47.5, Terminal-Bench 2.1 46.2 on Terminus-2 and 47.0 on Claude Code, MCP-Atlas 54.2 |
| Ornith 1.5 35B-A3B | 35.4 | GPQA-Diamond 89.2, SWE-bench Verified 79, SWE-bench Pro 59.6, Terminal-Bench 2.1 67.8 on Terminus-2 and 68.5 on Claude Code, MCP-Atlas 70.2 |
| LFM2.5-24B-A2B | 14.0 preliminary | GPQA-Diamond 74.42, MATH-500 96.04, IFBench 74.69, SciCode 32.71, SWE-bench Verified 51.0 on OpenCode |

TinyLeague data: Benchmark data from Tiny League (https://tinyleague.org), CC BY 4.0.

## Record your own runs

Write down the exact command, model file, llama.cpp build, backend, GPU and driver, context size, KV precision, active slots, reasoning effort, prompt and output tokens, peak memory, and other GPU jobs. Use three varied prompts including a long one because repeated prompts hit the prefix cache. The [llama.cpp guide](../docs/llama-cpp.md) covers serving commands.

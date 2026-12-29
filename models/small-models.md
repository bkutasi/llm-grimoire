---
title: Small models
updated: 2026-12-30
status: draft
tags: [models, dense, moe, small]
---

# Small models

Models for 8 GB VRAM and 16 GB unified memory. Loaded figures are approximate llama.cpp memory with q8 KV and runtime overhead. Scores are Artificial Analysis Progress v1 / AI-Leaderboard Agentic Coding.

| Model | Loaded | Scores | Fit |
| --- | ---: | ---: | --- |
| [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | ~11 GB | 264 / 26.1 | 16 GB unified, 8 GB VRAM with `-cmoe` |
| [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | ~4 GB | 281 / 37.0 | 8 GB VRAM, 16 GB unified |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF) | ~7 GB | 215 / 11.5 | 8 GB VRAM, 16 GB unified |
| [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) | ~7 GB | n/a / 23.6 preliminary | 8 GB VRAM, 16 GB unified |
| [LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B) | ~15 GB | n/a / 14.0 preliminary | 16 GB unified, short context |

## [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)

Apache 2.0 · MoE 15B (2.5B active) · 524K context · AA 264 / Agentic 26.1 · [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)

Memory (q8 KV): ~11 GB loaded · ~15 GB at 256K

Best default for 16 GB unified memory and a good MoE on 8 GB VRAM plus 32 GB RAM. `Q5_K_M` and `Q6_K` are optional for short-context precision. `Q8_0` does not fit a 16 GB machine. Needs llama.cpp b12847 or newer and `--min-p 0` because the default `min_p=0.05` can cause repetition loops. Long-context LCO variants use a separate `llama.cpp-omni` build.

## [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)

Apache 2.0 · looped dense 4.2B · 524K context · AA 281 / Agentic 37.0 · [GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)

Memory (q8 KV): ~4 GB loaded · ~29 GB at 256K

Top scores in this group. Thinking is on by default. Non-thinking mode uses `enable_thinking`, and `preserve_thinking` keeps reasoning across tool turns. Its looped layers use more compute per token than MiniCPM5. Official options are `Q4_K_M`, `Q6_K`, and `Q8_0`. Q4_K_M and Q6_K target `q5_1` KV cache, while Q8_0 uses `q8_0`. The card suggests Q6_K for short prompts and Q4_K_M for 8 GB devices or longer context.

## [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b)

Apache 2.0 · dense 8B · 128K context (512K extension) · AA 215 / Agentic 11.5 · [GGUF](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF)

Memory (q8 KV): ~7 GB loaded · ~18 GB at 128K

Assistant fallback with think tags and tool training. In HenchBench's 26-scenario test on an M3 Max, its 4-bit MLX build was third with 95.6, 19 of 26 strict passes, 100% completion, and 41.2 tok/s decode. Card sampling is temperature 1.0 and top_p 0.95.

## [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B)

MIT · dense 9B · 262K context · Agentic 23.6 preliminary · [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF)

Memory (q8 KV): ~7 GB loaded · ~12 GB at 256K

Coding model. Vendor scores: SWE-bench Verified 70.6, SWE-bench Pro 47.5, Terminal-Bench 2.1 46.2 on Terminus-2 and 47.0 on Claude Code, GPQA 86.4, MCP-Atlas 54.2. Preliminary Agentic 23.6. On an 8 GB RX 7600M XT, an [independent llama.cpp test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith) measured about 928 tok/s prompt and 40.7 tok/s decode, falling to about 7 tok/s at 28.5K context when KV moved to RAM. `Q8_0` (~9.8 GB) fits 16 GB unified memory with shorter context.

## [LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B)

LFM Open 1.0 · MoE 24B (2.45B active) · 131K context · Agentic 14.0 preliminary · [GGUF](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF)

Memory (q8 KV): ~15 GB loaded · ~17 GB at 128K

Only for 16 GB unified memory at short context using QAD-Q4_0 (~13.6 GB). Card scores: GPQA-Diamond 74.42, MATH-500 96.04, IFBench 74.69, SciCode 32.71, and SWE-bench Verified 51.0 in the OpenCode harness. Coding trails Ornith 1.5 9B. `Q4_K_M` (~14.5 GB) leaves no room for KV and runtime.

## Separate runtime

Neutrino-2 (4.8 GB) and draft models are covered in [community builds](../notes/community-builds.md).

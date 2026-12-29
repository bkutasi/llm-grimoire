---
title: Small models
updated: 2026-12-30
status: draft
tags: [models, dense, moe, small]
---

# Small models

Models that fit small memory budgets. Scores come from Artificial Analysis Progress Index v1 and AI-Leaderboard.dev Agentic Coding Index where the model has an entry. Sizes are decimal GB for the text-only GGUF. The default quant in these notes is Q4_K_M. Higher quants are noted where they help.

## MiniCPM5-15B-A2.5B

OpenBMB's text MoE, Apache 2.0, with 15B total parameters and 2.5B active per token. Advertised context reaches 524,288 tokens. Thinking is on by default and tool use is supported natively. Its index scores are 264 on [Artificial Analysis](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b) Progress Index v1 and 26.1 on [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) Agentic Coding Index, both below Nanbeige4.3-3B and above Granite 4.2 8B.

The official Q4_K_M GGUF is 9.12 GB ([card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B), [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)). [bartowski](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF) has Q5_K_M at 11.63 GB and Q6_K at 13.33 GB for tasks where the extra precision helps and you can give up context. Q6_K leaves under 2 GB of a 15 GB budget for KV and runtime. Q8_0 is 15.97 GB and does not fit that budget.

Run it on llama.cpp b12847 or newer and pass `--min-p 0`. The [official llama.cpp recipe](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/llama_cpp.md) says llama.cpp's default `min_p=0.05` causes repetition loops, which is why this flag is required. Long-context LCO variants use a separate `llama.cpp-omni` build, so the ordinary Q4 file does not support the same 524K behavior in every runtime. Independent write-ups are positive on tool use and coding ([one guide](https://www.nlpskill.com/guides/local-coding-models-qwen4-vs-minicpm5/)).

Fit: the default on 16 GB unified memory because only 2.5B parameters activate per token. Q4_K_M leaves enough room for 32K context. On 8 GB VRAM plus 32 GB RAM, send experts to system RAM with `-cmoe`. On 12 GB VRAM plus 96 GB RAM it runs small and fast, and Q5_K_M or Q6_K are easy upgrades if you want more precision.

## Nanbeige4.3-3B

Nanbeige's compact reasoning and agent model, Apache 2.0, with 4.2B total parameters and 3B non-embedding parameters in a looped dense Transformer. Context reaches 524,288 tokens. Artificial Analysis puts it at 281 on Progress Index v1, the highest score in this small set. AI-Leaderboard lists 37.0 on its Agentic Coding Index and counts 7.32B active compute because of the looped layers. Both indices rank it above MiniCPM5-15B-A2.5B and Granite 4.2 8B.

Official GGUF files ([card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)): Q4_K_M 2.79 GB, Q6_K 3.72 GB, Q8_0 4.43 GB, and BF16 8.34 GB. Q4_K_M and Q6_K use QAD with online RL-QAT and target quantized KV cache: `q5_1` for both K and V on Q4_K_M, `q8_0` and `q5_1` on Q6_K. Q8_0 was verified with `q8_0` KV. The official GGUF card recommends Q6_K for 8 GB to 16 GB devices and Q4_K_M for 8 GB devices or longer context.

Thinking is on by default. Non-thinking mode is available through `enable_thinking`, and `preserve_thinking` keeps reasoning across tool turns. The base card claims it beats every 4B baseline and leads 9B to 15B models across 41 benchmarks on its harness ([base card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)). The AA and AI-Leaderboard scores are the independent checks.

Fit: tiny enough for 8 GB VRAM or 16 GB unified memory with long context to spare. The looped dense path is heavier per token than MiniCPM5's MoE path. Use it when the higher scores or 64K context matter more than decode speed. Q6_K is worth trying on short prompts if you want a little more precision.

## Granite 4.2 8B

IBM's 8B dense model, Apache 2.0, with 128K native context and a 512K extension. It ships with think tags, full thinking by default, non-thinking and low-effort modes, and tool-oriented post-training. The official Q4_K_M GGUF is 5.35 GB. The card recommends temperature 1.0 and top_p 0.95 across chat, reasoning, and tool calls ([card](https://huggingface.co/ibm-granite/granite-4.2-8b), [GGUF](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF)).

Its scores are 215 on [Artificial Analysis](https://artificialanalysis.ai/models/granite-4-2-8b) Progress Index v1 and 11.5 on [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) Agentic Coding Index, both below Nanbeige4.3-3B and MiniCPM5-15B-A2.5B. In [HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work), 22 local models ran 26 multi-turn assistant scenarios on one M3 Max with 128 GB unified memory using MLX and a 180-second limit per scenario. Granite 4.2 8B 4-bit ranked third with a 95.6 composite, 19 of 26 strict passes, 100% task completion, and 41.2 tok/s decode. The task set focused on assistant work, which accounts for the stronger showing here.

Fit: easy on 8 GB VRAM and 16 GB unified memory. Keep it as a fallback when you want 128K context, low memory use, and existing HenchBench evidence for assistant work.

## Other small models

[Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) is a dense 9B coding model, MIT licensed, with 262K advertised context and an August 2026 release. Artificial Analysis has no page for it. [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) marks it preliminary at 23.6, below MiniCPM5 at 26.1 and above Granite at 11.5. Vendor figures on its own harness are SWE-bench Verified 70.6, Terminal-Bench 2.1 46.2 on Terminus-2 and 47.0 on Claude Code, SWE-bench Pro 47.5, GPQA 86.4, HLE 20.2 without tools and 30.5 with tools, and MCP-Atlas 54.2. [TinyLeague](https://tinyleague.org) collects 13 of those official rows with their settings. Official quants are Q4_K_M 5.78 GB and Q8_0 9.79 GB ([card](https://huggingface.co/ornith-ai/Ornith-1.5-9B), [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF)).

On an 8 GB RX 7600M XT under Vulkan, [an independent llama.cpp test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith) measured about 928 tok/s prompt and 40.7 tok/s decode at short context with the full model in VRAM. At about 28.5K context with Q8 KV in system RAM, decode fell to about 7 tok/s. A separate [RTX 5060 Ti 16 GB comparison](https://www.mauriziofonte.it/blog/post/ornith-1-5-35b-a3b-vs-ornith-1-5-9b-16gb-rtx-5060-ti-moe-dense-benchmark.html) found that Ornith 1.5 35B-A3B solved more coding tasks at higher speed once the larger model fit. The 9B suits an 8 GB card where it runs fully in VRAM.

LFM2.5-24B-A2B is a 24B MoE with 2.45B active per token and 131K context, released 12 October 2026. QAD-Q4_0 is 13.58 GB and fits 16 GB unified memory at short context. It has no AA page, and AI-Leaderboard marks it preliminary at 14.0. Its card reports SWE-bench Verified 51.0 in the OpenCode harness, and TinyLeague collects 16 official rows from the card. Details and the command are in the [16 GB tier](../tiers/16gb-unified.md).

Neutrino-2 uses 4.8 GB in Fermion's own runtime and does not use llama.cpp. It is covered in [community builds and runtimes](../notes/community-builds.md). Older models such as Qwen3.5-4B and Qwen3.5-9B still run, and they no longer lead current scores on these tiers.

---
title: 16 GB unified memory
updated: 2026-12-30
status: draft
tags: [tier, 16gb, unified]
---

# 16 GB unified memory

CPU and GPU share one 16 GB pool. Budget 14 GB to 15 GB peak memory and leave 1 GB to 2 GB for the OS and background apps. Close the browser during long-context runs. Apple silicon uses Metal. AMD APUs use Vulkan or CPU and run slower.

On this tier, start with a MoE model. Each token reads only its active experts, while a dense model reads all weights for every token. MiniCPM5-15B-A2.5B activates 2.5B of its 15B parameters per token. Dense 7B to 14B models fit the same RAM pool but tend to decode slower on CPU and iGPU paths.

## Recommended models

The main recommendations below are open-weight text models released between 30 June 2026 and 30 December 2026 that need at most 14 GB to 15 GB of total memory at 4-bit K quant. A heavier 4-bit Q4_0 experiment follows them. Scores are AA Progress Index v1 and AI-Leaderboard Agentic Coding Index from 30 December 2026. AA has no page for Ornith 1.5 9B or LFM2.5-24B-A2B, so those use AI-Leaderboard and vendor cards.

| Role | Model and size | Scores and fit |
| --- | --- | --- |
| Default MoE | [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) Q4_K_M, [9.12 GB](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF) | [AA 264](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b) and [Agentic 26.1](https://www.ai-leaderboard.dev/agentic_coding_index). Apache 2.0, 15B total, 2.5B active, 524K advertised context. Q4_K_M leaves about 5.9 GB under a 15 GB cap for context, KV, and runtime. |
| Dense alternative | [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) Q4_K_M, [2.79 GB](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF) | [AA 281](https://artificialanalysis.ai/models/nanbeige4-3-3b) and [Agentic 37.0](https://www.ai-leaderboard.dev/agentic_coding_index). Apache 2.0, 4.2B total, looped dense. AI-Leaderboard lists its active compute as 7.32B per token. The small file leaves room for 64K context. |
| Tiny reasoning runtime | [Neutrino-2](https://www.fermionresearch.com/research/neutrino-2/), 4.8 GB | No AA or AI-Leaderboard row. Runs in Fermion's own runtime. Vendor: 102.1 tok/s on a fanless 16 GB M5 Air with the draft head, and 131K context in 6.3 GB with Fermion-KV. |

## Start with MiniCPM5-15B-A2.5B

```bash
./build/bin/llama-server \
  -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M \
  --host 127.0.0.1 --port 8080 --jinja \
  -ngl 99 -fa on -c 32768 --min-p 0
```

Build from master or llama.cpp b12847 and newer. Older builds do not include the `minicpm5_moe` architecture. The [official recipe](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/llama_cpp.md) starts at 8192 context with `--min-p 0`. The flag matters: llama.cpp defaults to `min_p=0.05`, and OpenBMB reports that this causes repetition loops. 32768 context should fit under the 15 GB cap with Q4_K_M. Check the startup log and drop to 16384 if memory looks tight.

`-cmoe` on unified memory changes where experts sit, not how much memory they use, so leave it out on a Mac or APU.

Higher quants are worth trying for a hard prompt when you keep context short. [bartowski](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF) lists `Q5_K_M` at 11.63 GB and `Q6_K` at 13.33 GB. Q6_K leaves under 2 GB for KV and runtime, so 8K to 16K context is the practical range. The official Q8_0 is 15.97 GB and misses the memory target.

## Dense alternative: Nanbeige4.3-3B

```bash
./build/bin/llama-server \
  -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M \
  --host 127.0.0.1 --port 8080 --jinja \
  -ngl 99 -fa on -c 65536 -ctk q5_1 -ctv q5_1 \
  --temp 0.6 --top-p 0.95 --top-k 20
```

This model needs a current llama.cpp with `nanbeige` architecture support. The Q4_K_M file targets `q5_1` KV cache and handles 8 GB devices or long context in the [official card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF). On 16 GB, Q6_K (3.72 GB) and Q8_0 (4.43 GB) also fit if you want more weight precision and still have room for context. For agent and tool work, the card uses temperature 1.0. For fast non-thinking replies, add `--chat-template-kwargs '{"enable_thinking": false}'`.

The two indices put this model above MiniCPM5 on general capability and agentic coding. Its dense looped path activates 7.32B per token against MiniCPM5's 2.5B, so expect a slower decode on unified memory. Choose it when the higher scores and 64K context matter more than speed.

## Heavy MoE experiment: LFM2.5-24B-A2B

```bash
./build/bin/llama-server \
  -hf LiquidAI/LFM2.5-24B-A2B-GGUF \
  --hf-file LFM2.5-24B-A2B-QAD-Q4_0.gguf \
  --host 127.0.0.1 --port 8080 --jinja \
  -ngl 99 -fa on -c 8192
```

LFM2.5-24B-A2B is a 24B MoE with 2.45B active per token, released on 12 October 2026 under LFM Open License 1.0. Artificial Analysis has no page for this release. [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) marks it with a preliminary Agentic score of 14.0 because five benchmark inputs feed that estimate. The official QAD-Q4_0 file is 13.58 GB and fits a 15 GB cap only with short context and apps closed. Its Q4_K_M file is 14.53 GB, which leaves too little room for KV and runtime.

The official card reports GPQA-Diamond 74.42, MATH-500 96.04, IFBench 74.69, SciCode 32.71, HLE 7.4, and SWE-bench Verified 51.0 in the OpenCode harness. TinyLeague collects those rows and other tool benchmarks from the same card. The math and instruction-following numbers are the reason to test it, while its coding score sits below Ornith 9B and it lands below MiniCPM5 on the agentic index.

## Other options

- [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B), Q4_K_M 5.78 GB. A dense 9B coding model with vendor claims of SWE-bench Verified 70.6 and Terminal-Bench 2.1 46.2 on Terminus-2, or 47.0 on Claude Code. It has no AA page, and AI-Leaderboard gives it a preliminary Agentic score of 23.6, below MiniCPM5 at 26.1. Try it for its coding behavior if you accept a denser compute path.
- [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF), Q4_K_M 5.35 GB. AA 215 and Agentic 11.5. Keep it as a fallback for 128K native context and low memory use. HenchBench put its 4-bit MLX build third of 22 on assistant tasks with 95.6 and 100% completion.
- Neutrino-2: `pip install -U fermion-research` then `fermion chat neutrino-2`. The license is free for research and personal use. Commercial terms depend on company size and funding.

## Models that miss this budget

- Muse Glimmer 1.5 30B: AA 324 and Agentic 69.8, but dense UD-Q4_K_XL is 15.69 GB of weights alone. The 3-bit file is 14.12 GB and still needs KV and runtime.
- Qwen4-35B-A3B: AA 305 and Agentic 58.1. Four-bit UD-Q4_K_M is 35.18 GB on disk and 21 GB to 25 GB total memory with the n-gram table on SSD.
- Inkling 2 Mini: AA 300 and Agentic 46.7. UD-Q4_K_M is 16.61 GB and 17 GB to 18 GB total memory. UD-Q3_K_XL is 13.63 GB and 13 GB to 15 GB total, which sits below the Q4 baseline. See the [12 GB tier](12gb-vram-96gb-ram.md).
- Mistral 5 Nano Preview: UD-Q4_K_XL is 53.38 GB.
- LFM2.5-24B-A2B Q4_K_M: 14.53 GB, too close to 15 GB once KV and runtime count. Use the QAD-Q4_0 file above.

## Related

[Small models](../models/small-models.md), [llama.cpp guide](../docs/llama-cpp.md), [8 GB VRAM and 32 GB RAM](8gb-vram-32gb-ram.md), [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md), [community builds and runtimes](../notes/community-builds.md), [reading benchmarks](../notes/reading-benchmarks.md).

Sources: [MiniCPM5 card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B), [MiniCPM5 llama.cpp guide](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/llama_cpp.md), [bartowski MiniCPM5 GGUF](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF), [Nanbeige4.3-3B card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B), [Nanbeige4.3-3B GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF), [LFM2.5-24B-A2B card](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B), [LFM2.5-24B-A2B GGUF](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF), [AA Nanbeige](https://artificialanalysis.ai/models/nanbeige4-3-3b), [AA MiniCPM5](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b), [AA Granite](https://artificialanalysis.ai/models/granite-4-2-8b), [AA releases](https://artificialanalysis.ai/models/releases), [AI-Leaderboard Agentic Coding Index](https://www.ai-leaderboard.dev/agentic_coding_index), [Ornith 9B card](https://huggingface.co/ornith-ai/Ornith-1.5-9B), [Neutrino-2 post](https://www.fermionresearch.com/research/neutrino-2/), [Unsloth Qwen4 guide](https://unsloth.ai/docs/models/qwen4), [Unsloth Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini), [Unsloth Muse guide](https://unsloth.ai/docs/models/muse-glimmer), [Unsloth Mistral guide](https://unsloth.ai/docs/models/mistral-5-nemochonk).

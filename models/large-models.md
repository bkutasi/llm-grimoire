---
title: Large models
updated: 2026-12-30
status: draft
tags: [models, moe, dense, large]
---

# Large models

Models for 12 GB VRAM and 96 GB RAM. They keep weights or experts in system RAM. Scores are Artificial Analysis Progress v1 / AI-Leaderboard Agentic Coding.

| Model | Loaded | Scores | Role |
| --- | ---: | ---: | --- |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | ~25 GB | 305 / 58.1 | Everyday coding and agents |
| [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | ~18 GB | 300 / 46.7 | Hard tasks and accuracy |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | ~17 GB | 324 / 69.8 | Best quality and vision, slow |
| [Ornith 1.5 35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) | ~24 GB | n/a / 35.4 | MIT license |
| [Mistral 5 Nano Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | ~59 GB | vendor only | Slower preview |

## [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

Apache 2.0 · MoE 35B (3B active), text, image, video input · 1M context · AA 305 / Agentic 58.1 · [Unsloth guide](https://unsloth.ai/docs/models/qwen4)

Memory (q8 KV): ~25 GB loaded · ~29 GB at 256K · ~39 GB at 1M

Default on 12 GB VRAM and 96 GB RAM. `UD-Q4_K_M` is the baseline, and `UD-Q4_K_XL` is an optional larger 4-bit build. Keep the n-gram table off VRAM with `-ot per_layer_token_embd=CPU`, and use `--load-mode mmap --lazy-mode on` when RAM is tight. Loaded memory is about 25 GB with the table on SSD, so 16 GB unified memory cannot run it. On 8 GB VRAM and 32 GB RAM it is an experiment with 8K context. The card lists 35B language parameters plus a 20B n-gram table and 2B MTP module, so a roster that counts every module lists 56.8B total.

Independent same-machine llama.cpp tests put Qwen4 about four times faster than Inkling 2 Mini, while Inkling won three accuracy suites by small margins. A trimmed-thinking Swift build gained 10.5 points over stock Qwen4 in HenchBench. See [community builds](../notes/community-builds.md).

## [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Apache 2.0 · looped MoE 26.4B (5.4B active), text and image input · 1M context · AA 300 / Agentic 46.7 · [Unsloth guide](https://unsloth.ai/docs/models/inkling-2-mini)

Memory (q8 KV): ~18 GB loaded · ~23 GB at 256K · ~37 GB at 1M

Accuracy choice for hard debugging, security, and careful one-off tasks. Vendor scores are DeepSWE v1.1 48.2 and SWE-bench Pro v2 Hard 77.9. It won all three held-out suites in the same-machine comparison above but decoded slower than Qwen4. Unsloth's `UD-Q4_K_M` is the baseline and `UD-Q4_K_XL` is optional. Lower-bit files exist but fall below the Q4 baseline. A 0.4 GB DSpark draft can speed it up. It fits 12 GB VRAM and 96 GB RAM with `-cmoe` at 32K context. Four-bit needs 17 GB to 18 GB total memory, so 16 GB unified memory misses it.

## [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)

Apache 2.0 · dense 29.6B, text, image, video input · 1M+ context · AA 324 / Agentic 69.8 · [Unsloth guide](https://unsloth.ai/docs/models/muse-glimmer)

Memory (q8 KV): ~17 GB loaded · ~19 GB at 256K · ~25 GB at 1M

Quality-first model with the best scores here. Closed-book knowledge is weak, so add retrieval for factual work. Use `UD-Q4_K_XL`, Unsloth's 4-bit build from Meta's INT4 QAT weights. It needs about 18 GB total memory. A 3-bit file fits 16 GB on paper but is tight, and 2-bit files lose quality. Dense layers split across the 12 GB card and RAM, so decode is slow.

## [Mistral 5 Nano Preview (NemoChonk)](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)

Mistral 5 Ecosystem Open-Weight License · MoE 95.2B (6.7B active), text and image input · 1M context · [Unsloth guide](https://unsloth.ai/docs/models/mistral-5-nemochonk)

Memory (q8 KV): ~59 GB loaded · ~60 GB at 256K · ~64 GB at 1M

Quality-first preview, slower than Qwen4 because 6.7B parameters are active per token. `UD-Q4_K_XL` loads at about 59 GB, so it is limited to 12 GB VRAM and 96 GB RAM. Reasoning effort accepts low, high, or max, with high as default. Mainline chat-template issues stripped thinking and lowered DeepSWE scores until fixed, so use a current build and check the template. Check license terms before commercial use.

## [Ornith 1.5 35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B)

MIT · MoE 35B (3B active) · 256K context · Agentic 35.4 · [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)

Memory (q8 KV): ~24 GB loaded · ~27 GB at 256K

MIT alternative with strong official scores: SWE-bench Verified 79, SWE-bench Pro 59.6, Terminal-Bench 2.1 67.8 on Terminus-2 and 68.5 on Claude Code, MCP-Atlas 70.2. Fewer independent tests than Qwen4 or Inkling. Fits 12 GB VRAM and 96 GB RAM with `-cmoe` at 32K context. It can run on 8 GB VRAM and 32 GB RAM with CPU experts, but leaves little room.

## Other candidates

| Model | Notes |
| --- | --- |
| [Flint 1.1](https://huggingface.co/unsloth/flint-v1.1-GGUF) | 39.8B MoE with about 2.5B active, Apache 2.0, 262K context. Coding-focused with early positive Mac reports, but thin llama.cpp test data. |
| [LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF) | 24B MoE with 2.45B active, LFM Open 1.0, 131K context. For 16 GB unified memory at short context, covered in the [16 GB tier](../tiers/16gb-unified.md). |
| [Nemotron 3.5 Lightning 30B-A3B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4) | 30B MoE with 3B active, Mamba-2 and attention layers, up to 1M context, OpenMDW 1.1 license. Fits with expert offload, few matched tests. |

---
title: 16 GB unified memory
updated: 2026-12-30
status: draft
tags: [tier, 16gb, unified]
---

# 16 GB unified memory

Macs and AMD laptops share 16 GB between the processor and graphics chip. Keep the model and desktop under about 15 GB, and close the browser for long chats. Small MoE models are faster here because they read fewer weights per word than dense models.

## Quick choice

| Need | Model | Size |
| --- | --- | ---: |
| Everyday default | MiniCPM5-15B-A2.5B | ~9 GB |
| Higher scores, slower | Nanbeige4.3-3B | ~2.8 GB |
| Stretch for math | LFM2.5-24B-A2B | ~13.6 GB |
| Tiny separate app | Neutrino-2 | 4.8 GB |

## MiniCPM5-15B-A2.5B

~9 GB · Apache 2.0 · MoE, 15B total and 2.5B active · AA 264 / Agentic 26.1 · [card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) · [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)

Start here. It leaves enough room for 32K context and runs faster than larger dense models on shared memory. Needs llama.cpp b12847 or newer and `--min-p 0` to avoid repetition loops.

```bash
./build/bin/llama-server -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 32768 --min-p 0
```

More precision: `Q5_K_M` (~11.6 GB) or `Q6_K` (~13.3 GB) from [bartowski](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF). Q6 leaves under 2 GB for KV and runtime, so keep context at 8K to 16K.

## Nanbeige4.3-3B

~2.8 GB · Apache 2.0 · dense, 4.2B total · AA 281 / Agentic 37.0 · [card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) · [GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)

Higher scores and plenty of room for context. Replies are slower than MiniCPM5 because its looped dense layers use more compute. Needs a current build with `nanbeige` support.

```bash
./build/bin/llama-server -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 65536 -ctk q5_1 -ctv q5_1 --temp 0.6 --top-p 0.95 --top-k 20
```

`Q6_K` (~3.7 GB) or `Q8_0` (~4.4 GB) fits if you want more precision. For agent work use `--temp 1.0`. For non-thinking replies add `--chat-template-kwargs '{"enable_thinking": false}'`.

## LFM2.5-24B-A2B

~13.6 GB · LFM Open 1.0 · MoE, 24B total and 2.45B active · Agentic 14.0 preliminary · [card](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B) · [GGUF](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF)

Stretch option for math and instruction following. Use the official QAD-Q4_0 file with 8K context and other apps closed. Coding trails Ornith 1.5 9B. Skip `Q4_K_M` (~14.5 GB), which leaves no room for KV and runtime.

```bash
./build/bin/llama-server -hf LiquidAI/LFM2.5-24B-A2B-GGUF --hf-file LFM2.5-24B-A2B-QAD-Q4_0.gguf --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 8192
```

## Neutrino-2

4.8 GB · separate runtime · [vendor details](https://www.fermionresearch.com/research/neutrino-2/) · [license notes](../notes/community-builds.md#neutrino-2)

Small reasoning model for 16 GB Macs. Vendor figures: 102 tok/s on a fanless M5 Air with the draft head, and 131K context in 6.3 GB with Fermion-KV. Free for personal and small-company use under license limits.

```bash
pip install -U fermion-research && fermion chat neutrino-2
```

## Other options

| Model | Size | Notes |
| --- | ---: | --- |
| [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) | ~5.8 GB | Dense coding model. SWE-bench Verified 70.6. Preliminary Agentic 23.6. Slower than MiniCPM5. |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF) | ~5.4 GB | Fallback with 128K context. AA 215 / Agentic 11.5. |

## Over budget

| Model | Why it misses 15 GB |
| --- | --- |
| Muse Glimmer 1.5 30B | 4-bit weights alone exceed 15 GB. |
| Qwen4-35B-A3B | Needs 21 GB to 25 GB total memory with the n-gram table on SSD. |
| Inkling 2 Mini | 4-bit needs 17 GB to 18 GB total memory. |
| Mistral 5 Nano Preview | 4-bit needs about 64 GB total memory. |

See [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) for the larger models.

## Related

[Small models](../models/small-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [8 GB VRAM and 32 GB RAM](8gb-vram-32gb-ram.md) · [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) · [community builds](../notes/community-builds.md) · [reading benchmarks](../notes/reading-benchmarks.md)

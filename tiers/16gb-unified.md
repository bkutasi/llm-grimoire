---
title: 16 GB unified memory
updated: 2026-12-30
status: draft
tags: [tier, 16gb, unified]
---

# 16 GB unified memory

Macs and AMD laptops share 16 GB between the processor and graphics chip. Keep the model and desktop under about 15 GB, and close the browser for long chats. Small MoE models are faster here because they read fewer weights per word than dense models.

## Quick choice

| Need | Model | Loaded |
| --- | --- | ---: |
| Everyday default | MiniCPM5-15B-A2.5B | ~11 GB |
| Higher scores, slower | Nanbeige4.3-3B | ~4 GB |
| Stretch for math | LFM2.5-24B-A2B | ~15 GB |
| Tiny separate app | Neutrino-2 | ~5 GB |

## [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)

Apache 2.0 · MoE 15B (2.5B active) · 524K context · AA 264 / Agentic 26.1 · [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)

Memory (q8 KV): ~11 GB loaded · ~15 GB at 256K

Start here. It runs faster than larger dense models on shared memory. Needs llama.cpp b12847 or newer and `--min-p 0` to avoid repetition loops.

```bash
./build/bin/llama-server -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 32768 --min-p 0
```

More precision: `Q5_K_M` (~11.6 GB) or `Q6_K` (~13.3 GB) from [bartowski](https://huggingface.co/bartowski/MiniCPM5-15B-A2.5B-GGUF). Q6 leaves under 2 GB for KV and runtime, so keep context at 8K to 16K.

## [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)

Apache 2.0 · looped dense 4.2B · 524K context · AA 281 / Agentic 37.0 · [GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)

Memory (q8 KV): ~4 GB loaded · ~29 GB at 256K

Higher scores. Replies are slower than MiniCPM5 because its looped dense layers use more compute. Needs a current build with `nanbeige` support.

```bash
./build/bin/llama-server -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 65536 -ctk q5_1 -ctv q5_1 --temp 0.6 --top-p 0.95 --top-k 20
```

`Q6_K` (~3.7 GB) or `Q8_0` (~4.4 GB) fits if you want more precision. For agent work use `--temp 1.0`. For non-thinking replies add `--chat-template-kwargs '{"enable_thinking": false}'`.

## [LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B)

LFM Open 1.0 · MoE 24B (2.45B active) · 131K context · Agentic 14.0 preliminary · [GGUF](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF)

Memory (q8 KV): ~15 GB loaded · ~17 GB at 128K

Stretch option for math and instruction following. Use the official QAD-Q4_0 file with 8K context and other apps closed. Coding trails Ornith 1.5 9B. The `Q4_K_M` file is too large for 16 GB.

```bash
./build/bin/llama-server -hf LiquidAI/LFM2.5-24B-A2B-GGUF --hf-file LFM2.5-24B-A2B-QAD-Q4_0.gguf --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 8192
```

## [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)

Separate runtime · [vendor details](https://www.fermionresearch.com/research/neutrino-2/) · [license notes](../notes/community-builds.md#neutrino-2)

Memory (vendor): 4.8 GB checkpoint · 6.3 GB at 131K with Fermion-KV

Small reasoning model for 16 GB Macs. Vendor figures: 102 tok/s on a fanless M5 Air with the draft head. Free for personal and small-company use under license limits.

```bash
pip install -U fermion-research && fermion chat neutrino-2
```

## Other options

| Model | Loaded | Notes |
| --- | ---: | --- |
| [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B) | ~7 GB | Dense coding model. SWE-bench Verified 70.6. Preliminary Agentic 23.6. Slower than MiniCPM5. At 256K it needs ~12 GB. |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b-GGUF) | ~7 GB | Fallback. 64K fits at ~12 GB, 128K needs ~18 GB. AA 215 / Agentic 11.5. |

## Over budget

| Model | Why it misses 15 GB |
| --- | --- |
| Muse Glimmer 1.5 30B | Loads at ~17 GB. |
| Qwen4-35B-A3B | Loads at ~25 GB with its n-gram table on SSD. |
| Inkling 2 Mini | Loads at ~18 GB. |
| Mistral 5 Nano Preview | Loads at ~59 GB. |

See [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) for the larger models.

## Related

[Small models](../models/small-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [8 GB VRAM and 32 GB RAM](8gb-vram-32gb-ram.md) · [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) · [community builds](../notes/community-builds.md) · [reading benchmarks](../notes/reading-benchmarks.md)

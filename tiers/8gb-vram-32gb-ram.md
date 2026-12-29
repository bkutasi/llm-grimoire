---
title: 8 GB VRAM and 32 GB RAM
updated: 2026-12-30
status: draft
tags: [tier, 8gb-vram, 32gb-ram]
---

# 8 GB VRAM and 32 GB RAM

Dense models run fastest when they fit fully in the 8 GB card. MoE models can keep attention on the card and spill experts to RAM with `-cmoe`. Start at 8K to 16K context.

## Quick choice

| Need | Model | Loaded |
| --- | --- | ---: |
| Coding | Ornith 1.5 9B | ~7 GB |
| Assistant and tools | Nanbeige4.3-3B | ~4 GB |
| More capability, slower | MiniCPM5-15B-A2.5B | ~11 GB |
| Tiny separate app | Neutrino-2 | ~5 GB |

## [Ornith 1.5 9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B)

MIT · dense 9B · 262K context · Agentic 23.6 preliminary · [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF)

Memory (q8 KV): ~7 GB loaded · ~12 GB at 256K

Fits fully in VRAM at short context. On an 8 GB RX 7600M XT under Vulkan, an [independent test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith) measured about 928 tok/s prompt and 40.7 tok/s decode at short context. At 28.5K context with Q8 KV in RAM, decode fell to about 7 tok/s. Keep 8K to 16K context.

```bash
./build/bin/llama-server -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja -ngl 99 -c 16384 -fa on --cache-type-k q8_0 --cache-type-v q8_0
```

## [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)

Apache 2.0 · looped dense 4.2B · 524K context · AA 281 / Agentic 37.0 · [GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)

Memory (q8 KV): ~4 GB loaded · ~29 GB at 256K

Fits fully in VRAM. A 32K context brings total memory to about 7 GB. No independent 8 GB GPU speed test yet. `Q6_K` is an optional precision bump.

```bash
./build/bin/llama-server -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 32768 -ctk q5_1 -ctv q5_1 --temp 0.6 --top-p 0.95 --top-k 20
```

## [MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)

Apache 2.0 · MoE 15B (2.5B active) · 524K context · AA 264 / Agentic 26.1 · [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)

Memory (q8 KV): ~11 GB loaded · ~15 GB at 256K

Slightly larger than VRAM, so `-cmoe` sends experts to RAM and `--moe-cache-fit` keeps hot ones in spare VRAM. Slower than a dense model fully in VRAM because tokens cross PCIe. Needs llama.cpp b12847 or newer and `--min-p 0`.

```bash
./build/bin/llama-server -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -cmoe --moe-cache-fit -c 8192 -fa on --min-p 0
```

`Q5_K_M` works with the same command if 32 GB RAM has room and 8K context is enough.

## [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)

Separate runtime · [vendor details](https://www.fermionresearch.com/research/neutrino-2/) · [license notes](../notes/community-builds.md#neutrino-2)

Memory (vendor): 4.8 GB checkpoint · 6.3 GB at 131K with Fermion-KV

Vendor figures: 6 GB NVIDIA cards keep experts in RAM, 8 GB cards run at full speed, and 8 GB uses 32K context with Fermion-KV. Separate runtime and license.

```bash
pip install -U fermion-research && fermion chat neutrino-2
```

## [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

Apache 2.0 · MoE 35B (3B active) · 1M context · AA 305 / Agentic 58.1

Memory (q8 KV): ~25 GB loaded · ~29 GB at 256K · ~39 GB at 1M

This is a stretch experiment at 32 GB. Use 8K context and close other apps. If it fails, `UD-Q3_K_XL` is lighter but falls below the Q4 baseline. Inkling 2 Mini 4-bit loads at ~18 GB and leaves little headroom, and decode is slow. See [large models](../models/large-models.md).

```bash
./build/bin/llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU -ngl 99 -cmoe --moe-cache-fit -c 8192
```

## Leave out

- Mistral 5 Nano Preview loads at ~59 GB. Its smallest 2-bit file is 26.8 GB and drops to 81.84% top-token agreement.
- Muse Glimmer 1.5 is dense and loads at ~17 GB. Layers split across PCIe and decode is slow.
- Qwen4's n-gram table adds 11.52 GB if loaded into RAM, which exceeds this machine's headroom.

## Related

[Small models](../models/small-models.md) · [large models](../models/large-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [16 GB unified memory](16gb-unified.md) · [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) · [community builds](../notes/community-builds.md) · [reading benchmarks](../notes/reading-benchmarks.md)

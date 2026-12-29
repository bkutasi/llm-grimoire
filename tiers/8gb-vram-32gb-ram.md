---
title: 8 GB VRAM and 32 GB RAM
updated: 2026-12-30
status: draft
tags: [tier, 8gb-vram, 32gb-ram]
---

# 8 GB VRAM and 32 GB RAM

Dense models run fastest when they fit fully in the 8 GB card. MoE models can keep attention on the card and spill experts to RAM with `-cmoe`. Start at 8K to 16K context.

## Quick choice

| Need | Model | Size |
| --- | --- | ---: |
| Coding | Ornith 1.5 9B | ~5.8 GB |
| Assistant and tools | Nanbeige4.3-3B | ~2.8 GB |
| More capability, slower | MiniCPM5-15B-A2.5B | ~9 GB |
| Tiny separate app | Neutrino-2 | 4.8 GB |

## Ornith 1.5 9B

~5.8 GB · MIT · dense 9B · [card](https://huggingface.co/ornith-ai/Ornith-1.5-9B) · [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF) · Agentic 23.6 preliminary

Fits fully in VRAM. On an 8 GB RX 7600M XT under Vulkan, an [independent test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith) measured about 928 tok/s prompt and 40.7 tok/s decode at short context. At 28.5K context with Q8 KV in RAM, decode fell to about 7 tok/s. Keep 8K to 16K context.

```bash
./build/bin/llama-server -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja -ngl 99 -c 16384 -fa on --cache-type-k q8_0 --cache-type-v q8_0
```

## Nanbeige4.3-3B

~2.8 GB · Apache 2.0 · dense 4.2B · AA 281 / Agentic 37.0 · [card](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) · [GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF)

Fits fully in VRAM with over 5 GB left for context and runtime. No independent 8 GB GPU speed test yet. `Q6_K` (~3.7 GB) is an optional precision bump.

```bash
./build/bin/llama-server -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 32768 -ctk q5_1 -ctv q5_1 --temp 0.6 --top-p 0.95 --top-k 20
```

## MiniCPM5-15B-A2.5B

~9 GB · Apache 2.0 · MoE, 15B total and 2.5B active · AA 264 / Agentic 26.1 · [card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) · [GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)

Slightly larger than VRAM, so `-cmoe` sends experts to RAM and `--moe-cache-fit` keeps hot ones in spare VRAM. Slower than a dense model fully in VRAM because tokens cross PCIe. Needs llama.cpp b12847 or newer and `--min-p 0`.

```bash
./build/bin/llama-server -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -cmoe --moe-cache-fit -c 8192 -fa on --min-p 0
```

`Q5_K_M` (~11.6 GB) works with the same command if 32 GB RAM has room and 8K context is enough.

## Neutrino-2

4.8 GB · separate runtime · [notes](../notes/community-builds.md#neutrino-2)

Vendor figures: 6 GB NVIDIA cards keep experts in RAM, 8 GB cards run at full speed, and 8 GB uses 32K context with Fermion-KV. Separate runtime and license.

```bash
pip install -U fermion-research && fermion chat neutrino-2
```

## Stretch: Qwen4-35B-A3B

Apache 2.0 · MoE, 3B active · AA 305 / Agentic 58.1 · [card](https://huggingface.co/Qwen/Qwen4-35B-A3B)

Needs 21 GB to 25 GB total memory with its n-gram table on SSD. Use 8K context and close other apps. If it fails, `UD-Q3_K_XL` is lighter but falls below the Q4 baseline. Inkling 2 Mini 4-bit fits with `-cmoe` and fewer cached experts, but its 17 GB to 18 GB total memory leaves little headroom and decode is slow. See [large models](../models/large-models.md).

```bash
./build/bin/llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU -ngl 99 -cmoe --moe-cache-fit -c 8192
```

## Leave out

- Mistral 5 Nano Preview needs about 64 GB total memory at 4-bit. Its smallest 2-bit file is 26.8 GB and drops to 81.84% top-token agreement.
- Muse Glimmer 1.5 is dense and needs about 18 GB total at 4-bit. Layers split across PCIe and decode is slow.
- Qwen4's n-gram table adds 11.52 GB if loaded into RAM, which exceeds this machine's headroom.

## Related

[Small models](../models/small-models.md) · [large models](../models/large-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [16 GB unified memory](16gb-unified.md) · [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md) · [community builds](../notes/community-builds.md) · [reading benchmarks](../notes/reading-benchmarks.md)

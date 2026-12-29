---
title: 12 GB VRAM and 96 GB RAM
updated: 2026-12-30
status: draft
tags: [tier, 12gb-vram, 96gb-ram]
---

# 12 GB VRAM and 96 GB RAM

96 GB of RAM holds large experts and weights. The 12 GB card holds attention, shared weights, KV cache, and hot experts. Dense 30B models split layers and run slowly. Q4_K_M is the baseline. Leave room for the OS and other applications.

## Quick choice

| Need | Model | Loaded | Why |
| --- | --- | ---: | --- |
| Everyday coding and agents | Qwen4-35B-A3B | ~25 GB | Fastest of the large models |
| Hard debugging and security | Inkling 2 Mini | ~18 GB | Wins accuracy suites |
| Best quality and vision | Muse Glimmer 1.5 30B | ~17 GB | Highest scores, slow |
| MIT license | Ornith 1.5 35B-A3B | ~24 GB | Strong official scores, fewer independent tests |

## [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

Apache 2.0 · MoE 35B (3B active), text, image, video input · 1M context · AA 305 / Agentic 58.1

Memory (q8 KV): ~25 GB loaded · ~29 GB at 256K · ~39 GB at 1M

The default. In an independent same-machine llama.cpp test it decoded about four times faster than Inkling 2 Mini and finished solved cases about three times sooner. `UD-Q4_K_M` is the baseline, and `UD-Q4_K_XL` is an optional larger 4-bit build for hard tasks. Keep the 11.52 GB n-gram table on CPU and SSD as shown. If loading fails, lower `-c` to 16384 or drop `--moe-cache-fit`.

```bash
./build/bin/llama-server -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU -ngl 99 -cmoe --moe-cache-fit -c 32768 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

The card lists 35B language parameters plus a 20B n-gram table and 2B MTP module. A roster that counts every module lists 56.8B total.

## [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)

Apache 2.0 · looped MoE 26.4B (5.4B active), text and image input · 1M context · AA 300 / Agentic 46.7

Memory (q8 KV): ~18 GB loaded · ~23 GB at 256K · ~37 GB at 1M

Use for hard debugging, security, or any task you will read carefully once. It won all three accuracy suites in the comparison above but decoded slower than Qwen4. `UD-Q4_K_M` fits 32K context. `UD-Q4_K_XL` is optional, and a 0.4 GB DSpark draft can speed it up. Lower-bit files exist but fall below the Q4 baseline.

```bash
pip install -U huggingface_hub
hf download unsloth/Inkling-2-Mini-GGUF Inkling-2-Mini-UD-Q4_K_M.gguf --local-dir models/inkling
./build/bin/llama-server -m models/inkling/Inkling-2-Mini-UD-Q4_K_M.gguf --host 127.0.0.1 --port 8080 --no-mmproj --jinja -ngl 99 -cmoe --moe-cache-fit -c 32768
```

## [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)

Apache 2.0 · dense 29.6B, text, image, video input · 1M+ context · AA 324 / Agentic 69.8

Memory (q8 KV): ~17 GB loaded · ~19 GB at 256K · ~25 GB at 1M

Best scores here. Use `UD-Q4_K_XL`, the 4-bit build from Meta's INT4 QAT weights. Dense layers split between the 12 GB card and RAM, so replies are slow. Closed-book knowledge is weak, so add search or documents for factual work. Drop `--no-mmproj` for images or video.

```bash
./build/bin/llama-server -hf unsloth/Muse-Glimmer-1.5-30B-GGUF:UD-Q4_K_XL --host 127.0.0.1 --port 8080 --no-mmproj --jinja -c 16384 --reasoning-effort high --temp 1.0 --top-p 0.95 --top-k 64
```

## [Ornith 1.5 35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B)

MIT · MoE 35B (3B active) · 256K context · Agentic 35.4 · [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)

Memory (q8 KV): ~24 GB loaded · ~27 GB at 256K

MIT alternative. Vendor scores: SWE-bench Verified 79, SWE-bench Pro 59.6, Terminal-Bench 2.1 67.8 on Terminus-2 and 68.5 on Claude Code, MCP-Atlas 70.2. Fewer independent tests than Qwen4 or Inkling.

```bash
./build/bin/llama-server -hf ornith-ai/Ornith-1.5-35B-A3B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --no-mmproj --jinja -ngl 99 -cmoe --moe-cache-fit -c 32768
```

## Other options

- Mistral 5 Nano Preview: loads at ~59 GB. Slower preview with 6.7B active. Check the license and chat template in [large models](../models/large-models.md#mistral-5-nano-preview-nemochonk).
- Fast fallback: Neutrino-2 (4.8 GB, separate runtime) or Nanbeige4.3-3B, Granite 4.2 8B, Ornith 1.5 9B, and MiniCPM5-15B-A2.5B, which fit fully or mostly in the 12 GB card.
- Trimmed-thinking builds: [community builds](../notes/community-builds.md) covers Swift-Qwen4 and Swift-Inkling.

## Related

[Large models](../models/large-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [8 GB VRAM and 32 GB RAM](8gb-vram-32gb-ram.md) · [16 GB unified memory](16gb-unified.md) · [community builds](../notes/community-builds.md) · [reading benchmarks](../notes/reading-benchmarks.md)

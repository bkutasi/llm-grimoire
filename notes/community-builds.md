---
title: Community builds and runtimes
updated: 2026-12-30
status: draft
tags: [models, quants, runtime]
---

# Community builds and runtimes

Vendor-run fine-tunes, a separate runtime, and draft models. Check each card before treating one build as a default.

## ukisai Swift builds

Reasoning-trimmed fine-tunes on Unsloth dynamic GGUFs. The changes are Apache 2.0 while base licenses vary. Cards call them experimental. Fewer thinking tokens help most on slow machines.

| Build | Evidence | Fit |
| --- | --- | --- |
| [Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF) | Vendor: 54% fewer median thinking tokens on Terminal-Bench 2.1 and higher coding, math, and agent scores. HenchBench: 4-bit scored 92.1 vs stock Qwen4 at 81.6, with 19 of 26 strict passes. | Same as Qwen4. Other quants: Q3_K_XL, IQ3_XXS, IQ2_S. |
| [Swift-Inkling-2-Mini](https://huggingface.co/ukisai/Swift-Inkling-2-Mini-GGUF) | Vendor: 58.6% fewer median thinking tokens on MMLU-Pro and up to 2.4x faster. GPQA-Diamond 85.15 vs 85.45 for base, with fewer completion tokens. | 12 GB VRAM and 96 GB RAM. Needs llama.cpp b12600 or newer and `--reasoning-effort max`. Lower-bit files exist. |
| [Swift-1.5-Ornith-9B](https://huggingface.co/ukisai/Swift-1.5-Ornith-9B-GGUF) | Vendor: 33% fewer thinking tokens on GPQA-Diamond, 84.51 vs 83.00 for base, but lower AIME 2026, IFBench, and LiveCodeBench scores. | 8 GB VRAM and 16 GB unified memory. Base Ornith is MIT, changes are Apache 2.0. |
| [Swift-Bonsai-2](https://huggingface.co/ukisai/Swift-Bonsai-2-GGUF) | 27B ternary model in a 2-bit file. Needs the PrismML llama.cpp fork. Tool use and coding are uneven. | 8 GB on paper. Keep it for experiments. |

HenchBench ran its 26 scenarios on one M3 Max with 128 GB unified memory, MLX, and a 180-second limit per scenario. It reported quality, completion, and speed separately.

## Neutrino-2

Fermion Research · 4.8 GB · separate runtime · [card](https://huggingface.co/FermionResearch/Neutrino-2) · [research post](https://www.fermionresearch.com/research/neutrino-2/)

Fermion compressed Thinking Machines' 26.4B Inkling 2 Mini into a 4.8 GB checkpoint, about 10.9x smaller than 16-bit weights. It runs in the `fermion-research` runtime, not llama.cpp. The weights use the Fermion Community License 1.1: free for research, education, personal use, and companies under $1M revenue and funding after registration. Larger companies need a commercial license. The Collider CLI is Apache 2.0.

Vendor results: 86.97% average across nine tasks vs 88.01% for Inkling 2 Mini, retaining 98.8%. On a fanless 16 GB M5 Air it reached 102.1 tok/s with the 131 MB draft head, 44.4 without, and 17.3 CPU only. Fermion-KV fits 131K context in 6.3 GB. On NVIDIA, 6 GB cards keep experts in RAM with 16K context, 8 GB cards run at full speed with 32K, and 16 GB or more holds 131K. It also runs on Apple silicon, Vulkan, and CPU.

```bash
pip install -U fermion-research
fermion chat neutrino-2
fermion serve neutrino-2 --kv auto
```

`fermion serve` exposes an OpenAI-compatible API on port 8000. Figures are vendor-run. Use it on 16 GB Macs, 8 GB NVIDIA cards, or as a fast fallback on larger machines.

## Draft models

Speculative decoding adds a small draft model to a target model. It costs memory and helps only when enough draft tokens are accepted. Test it on your prompts.

- [Ornith 1.5 9B DFlash](https://huggingface.co/audreyt/Ornith-1.5-9B-DFlash-GGUF): target-specific draft for Ornith 1.5 9B. Pair it with a DFlash-capable runtime.
- [MiniCPM5 DSpark](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF): official draft. The card starts with `--spec-type draft-dspark --spec-draft-n-max 7 --spec-draft-p-min 0` and recommends lowering the draft count if acceptance drops.
- Inkling 2 Mini DSpark: Unsloth's [Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini) includes a 0.4 GB draft. Mainline builds use `dspark-Inkling-2-Mini-Q8_0.gguf` with `--spec-draft-n-max 3`. Skip it if memory is tight.

## Related

[Small models](../models/small-models.md) · [large models](../models/large-models.md) · [llama.cpp guide](../docs/llama-cpp.md) · [reading benchmarks](reading-benchmarks.md)

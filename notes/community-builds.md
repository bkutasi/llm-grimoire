---
title: Community builds and runtimes
updated: 2026-12-30
status: draft
tags: [models, quants, runtime]
---

# Community builds and runtimes

Upstream cards describe the base models. This note covers trimmed-thinking fine-tunes, a separate compressed runtime, and draft models. Figures are vendor-run unless marked. Each release has its own card and fixes, so check the exact files before treating one build as canonical.

## ukisai Swift variants

ukisai publishes reasoning-trimmed fine-tunes on top of Unsloth dynamic GGUFs. The changes are Apache 2.0 while the base model licenses vary. The cards call the releases experimental. Fewer thinking tokens help most on slow hardware because decode time scales with generated tokens. Check per-benchmark regressions and use the build and flags named on each card.

| Variant | Quant sizes | Evidence | Fit |
| --- | --- | --- | --- |
| [Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B-GGUF) | Q4_K_M 35.18 GB (23.66 GB model plus 11.52 GB n-gram table), Q3_K_XL 30.88 GB, IQ3_XXS 28.73 GB, IQ2_S 25.54 GB | Vendor: 54.2% fewer median thinking tokens on Terminal-Bench 2.1, 48.2% fewer mean tokens, and higher coding, math, instruction-following, and agentic scores. Independent HenchBench: the 4-bit build at 31.56 GB scored 92.1 against stock Qwen4 at 81.6, a 10.5 point gain, with 19 of 26 strict passes. | Same fit as Qwen4. On 12 GB VRAM plus 96 GB RAM, keep the n-gram table on the CPU with `-ot per_layer_token_embd=CPU` and use `-cmoe`. On 8 GB VRAM plus 32 GB RAM, only with the table on SSD. |
| [Swift-Inkling-2-Mini](https://huggingface.co/ukisai/Swift-Inkling-2-Mini-GGUF) | Q4_K_M 18.7 GB, Q4_K_S 16.9 GB, IQ4_XS 15.1 GB, Q3_K_M 14.6 GB, IQ3_XXS 13.3 GB, Q2_K 11.9 GB | Vendor: 58.6% fewer median thinking tokens on MMLU-Pro with a near-identical score, and a 2.4x speedup on several tasks. On Q4_K_M GPQA-Diamond, 85.15% against 85.45% for the base, with fewer completion tokens. | The card asks for llama.cpp b12600 or newer and recommends `--jinja --reasoning-effort max`. On 12 GB VRAM plus 96 GB RAM use with `-cmoe`. Also fits 8 GB VRAM plus 32 GB RAM with CPU experts. Compare with the newer Unsloth mainline quants. |
| [Swift-1.5-Ornith-9B](https://huggingface.co/ukisai/Swift-1.5-Ornith-9B-GGUF) | Q4_K_M 5.78 GB | Vendor: 33.1% fewer median thinking tokens on GPQA-Diamond, 84.51% against 83.00% for the base, but lower scores on AIME 2026, IFBench, and LiveCodeBench. | Fits 8 GB VRAM and 16 GB unified memory. Base Ornith is MIT, ukisai's changes are Apache 2.0. Experimental. |
| [Swift-Bonsai-2](https://huggingface.co/ukisai/Swift-Bonsai-2-GGUF) | PQ2_0 7.21 GB | A 27B ternary model in a 2-bit file. It needs the PrismML llama.cpp fork. The authors call tool use and coding uneven. | Fits 8 GB on paper. Keep it for experiments. |

HenchBench's 26-scenario run took place on one M3 Max with 128 GB of unified memory using MLX and a 180-second limit per scenario. It measured speed and completion as well as quality, and the trimmed build moved up.

## Neutrino-2

Fermion Research compressed Thinking Machines' 26.4B Inkling 2 Mini into a 4.80 GB looped checkpoint (4,795,427,584 bytes). It is 10.87x smaller than the 16-bit weights and 4.07x smaller than the 19.53 GB official release. It runs in the `fermion-research` runtime, not llama.cpp, and its weights are not GGUF. The weights use the Fermion Community License 1.1. Research, education, and personal use are free. Companies under $1M annual revenue and under $1M funding are free after registration. Larger companies need a commercial license. The Collider CLI is Apache 2.0 ([card](https://huggingface.co/FermionResearch/Neutrino-2), [research post](https://www.fermionresearch.com/research/neutrino-2/)).

Vendor results: 86.97% average across nine benchmarks against 88.01% for official Inkling 2 Mini, which is 98.8% retention, matching or beating it on 4 of 9. On a fanless 16 GB M5 MacBook Air it reached 102.1 tok/s with its 131 MB draft head, 44.4 tok/s without the draft head, and 17.3 tok/s on CPU alone. With Fermion-KV compact mode, 131,072 tokens of context fit in 6.3 GB of RAM. On NVIDIA it supports Turing or newer, 6 GB cards keep some experts in system RAM with 16K context, 8 GB cards run at full speed with 32K context, and 16 GB or more holds the full 131K. It also runs on Apple silicon, Vulkan, and CPU.

```bash
pip install -U fermion-research
fermion chat neutrino-2
fermion serve neutrino-2 --kv auto
```

The server exposes an OpenAI-compatible API on port 8000. Defaults are medium reasoning effort, 32K context, and a 16K reply budget. All figures are vendor-run and have not been independently reproduced in these notes.

Use it as the tiny reasoning option on a 16 GB Mac, an 8 GB NVIDIA machine, or as a fast fallback on the 12 GB plus 96 GB machine. It uses Fermion's own runtime and license, so it cannot replace Inkling 2 Mini inside a llama.cpp stack.

## Draft models

Speculative decoding pairs a small draft model with a target model. It adds memory and helps only when enough draft tokens are accepted to beat the draft cost. Test it on your prompts, not on a demo.

- Ornith 1.5 9B DFlash: [audreyt/Ornith-1.5-9B-DFlash-GGUF](https://huggingface.co/audreyt/Ornith-1.5-9B-DFlash-GGUF) is a target-specific draft that needs Ornith 1.5 9B. Pair it with a runtime that supports DFlash.
- MiniCPM5 DSpark: [openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF) is the official draft. The MiniCPM5 card starts with `--spec-type draft-dspark --spec-draft-n-max 7 --spec-draft-p-min 0` and suggests lowering the draft count if acceptance drops with a quantized target.
- Inkling 2 Mini DSpark: Unsloth's [Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini) includes a 0.4 GB draft. Mainline builds pair `dspark-Inkling-2-Mini-Q8_0.gguf` with `--spec-draft-n-max 3`, while its prebuilt uses a different file and depth. Skip the draft if memory is tight.

## Related

[Small models](../models/small-models.md), [large models](../models/large-models.md), [llama.cpp guide](../docs/llama-cpp.md), [reading benchmarks](reading-benchmarks.md).

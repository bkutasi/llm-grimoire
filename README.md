---
title: llm-grimoire
updated: 2026-12-30
status: draft
tags: [index, local-llm]
---

# llm-grimoire

Run local AI chat models on your own computer. No programming or machine learning background needed.

VRAM is your graphics card memory. RAM is your computer's main memory. Unified memory is one pool shared by the processor and graphics chip.

## Pick your memory

| Computer | Start with | Guide |
| --- | --- | --- |
| 16 GB unified memory | MiniCPM5-15B-A2.5B | [16 GB unified memory](tiers/16gb-unified.md) |
| 8 GB VRAM and 32 GB RAM | Ornith 1.5 9B for coding, MiniCPM5-15B-A2.5B for other tasks | [8 GB VRAM and 32 GB RAM](tiers/8gb-vram-32gb-ram.md) |
| 12 GB VRAM and 96 GB RAM | Qwen4-35B-A3B, Inkling 2 Mini for hard tasks | [12 GB VRAM and 96 GB RAM](tiers/12gb-vram-96gb-ram.md) |

## Before you start

[llama.cpp](docs/llama-cpp.md) is the free program that loads these models and opens a chat page in your browser. Install it once, then copy the commands from your memory tier.

## Words you will see

| Word | Meaning |
| --- | --- |
| Model | The file containing the AI. Bigger models usually answer better and use more memory. |
| Quant | A compressed copy of a model. Start with the 4-bit file, usually Q4_K_M or the closest 4-bit build offered. Q5 and Q6 files are larger. |
| Unified memory | One memory pool shared by the processor and graphics chip on recent Macs and some laptops. Keep a 16 GB machine under about 15 GB total at runtime. |
| Mixture of experts (MoE) | A model that uses only part of itself for each word. It can answer faster on shared memory than a dense model of the same size. |
| Context | How much text the model can keep in view at once. Longer context uses more memory. |

## Scores and limits

Scores come from Artificial Analysis, AI-Leaderboard.dev, and model cards. Compare numbers within one source, and check whether a result is independent or vendor-run. A model file is only part of memory use: MiniCPM5-15B-A2.5B loads at about 11 GB and reaches about 15 GB at 256K context before desktop apps. Commands here have not been run on every machine. If loading fails, lower context or use a smaller quant.

## More notes

- [Small models](models/small-models.md) and [large models](models/large-models.md): details and sources.
- [Community builds and runtimes](notes/community-builds.md): trimmed-thinking builds, Neutrino-2, and draft models.
- [Reading benchmarks](notes/reading-benchmarks.md): how scores are made and compared.

---
title: llm-grimoire
updated: 2026-12-30
status: draft
tags: [index, local-llm]
---

# llm-grimoire

This guide helps you run AI chat models on your own computer without sending every request to a cloud service. You do not need a programming or machine learning background. Find the section below that matches your computer: unified memory on Macs and some laptops, or video memory (VRAM) and main memory (RAM) on a PC. Then open the linked guide for the exact download and command.

## Find your computer

### 16 GB unified memory

When the processor and graphics chip share one pool of 16 GB, start with MiniCPM5-15B-A2.5B, an approximately 9 GB download built to stay responsive on shared-memory machines. Nanbeige4.3-3B at about 3 GB leaves more room for long documents and other apps. The [16 GB unified memory guide](tiers/16gb-unified.md) has the full details and commands.

### 8 GB VRAM and 32 GB RAM

Ornith 1.5 9B fits fully in 8 GB of VRAM and is a good first choice for coding questions. For everyday chat and tasks, try MiniCPM5-15B-A2.5B or Nanbeige4.3-3B, which can keep part of the model in RAM. The [8 GB VRAM and 32 GB RAM guide](tiers/8gb-vram-32gb-ram.md) explains which settings to change.

### 12 GB VRAM and 96 GB RAM

Qwen4-35B-A3B is a strong everyday choice because the large memory pool holds a capable model while the graphics card handles the parts that need speed. Use Inkling 2 Mini for hard debugging or security work, and Muse Glimmer 1.5 when answer quality matters more than speed. The [12 GB VRAM and 96 GB RAM guide](tiers/12gb-vram-96gb-ram.md) covers those options.

## Before you start

Open [llama.cpp on NVIDIA and macOS](docs/llama-cpp.md) first. It is the free program that loads these models and gives you a small chat page in your browser. The guide walks through installing it on a Mac or an NVIDIA PC and copying a few commands into the terminal. Leave at least 55 GB of free disk space if you want to try the largest models, though most need far less, and AMD laptop users should check the [16 GB guide](tiers/16gb-unified.md) for what to expect.

## Words you will see

| Word or phrase | What it means |
| --- | --- |
| Model | The downloaded file that contains the AI. Bigger models usually answer better and use more memory and disk space. |
| Quant | A compressed copy of a model. These notes start with a 4-bit file, usually Q4_K_M or the closest version the publisher offers. Q5 and Q6 files are larger and can help on hard tasks. |
| Unified memory | Memory shared by the processor and graphics chip on most recent Macs. On a 16 GB machine, keep the running model under about 15 GB. |
| Mixture of experts (MoE) | A model with many parts where only a few are used for each word. This can make it feel faster on shared-memory machines than a dense model of the same total size. |
| Context | How much of the conversation, document, or code the model can keep in view. Longer context uses more memory. |

## Scores and limits

The detailed notes quote scores from Artificial Analysis and AI-Leaderboard.dev. The sites test different things, so compare scores only within one site, and check whether a number comes from an independent test or the company that made the model.

Download size is only part of memory use. The conversation, the program, and the rest of your desktop need room too, so a 9 GB file may need closer to 12 GB once it runs. The commands in these notes have not been run on every machine. Watch the startup message the first time you load a model, and lower the quant or context if memory runs out.

## More detail

The [small models](models/small-models.md) and [large models](models/large-models.md) notes cover the remaining options, including licenses and memory needs. [Community builds and runtimes](notes/community-builds.md) explains modified versions and Neutrino-2, and [reading benchmarks](notes/reading-benchmarks.md) shows where published scores come from and how to judge them.

---
title: 12 GB VRAM and 96 GB RAM
updated: 2026-12-30
status: draft
tags: [tier, 12gb-vram, 96gb-ram]
---

# 12 GB VRAM and 96 GB RAM

The 96 GB of RAM holds large weights and CPU experts. The 12 GB card holds attention, shared weights, KV cache, and a MoE expert cache. Dense models up to about 9B run fully on the card. A dense 30B model splits layers and runs slower. These commands target an RTX 3080 Ti class card. Q4_K_M is the baseline. Unsloth's Muse Glimmer 1.5 ships only UD-Q4_K_XL in this range, and larger XL builds are optional upgrades for tasks that benefit.

## Recommended models

| Role | Model | Fit and evidence |
| --- | --- | --- |
| Daily coding and agents | Qwen4-35B-A3B UD-Q4_K_M, 35.18 GB on disk | 35B language-model parameters with 3B active, plus a 20B n-gram table and 2B MTP module, 1M context, Apache 2.0. The 11.52 GB n-gram table stays out of VRAM with `-ot per_layer_token_embd=CPU`. [AA Progress Index v1 305](https://artificialanalysis.ai/models/qwen4-35b-a3b) and [AI-Leaderboard Agentic 58.1](https://www.ai-leaderboard.dev/agentic_coding_index). In an independent same-machine llama.cpp test it decoded about four times faster than Inkling 2 Mini and finished solved cases about three times sooner. |
| Hard debugging, security, max accuracy | Inkling 2 Mini UD-Q4_K_M, 16.61 GB | 26.4B looped MoE, 5.4B effective active, Apache 2.0, 1M context. [AA 300](https://artificialanalysis.ai/models/inkling-2-mini) and Agentic 46.7. Won all three held-out suites in the same comparison, 144/42/146 against Qwen4's 142/38/109. Ranked second of 22 on HenchBench's 4-bit MLX run. Slower than Qwen4. |
| Quality-first coding, agents, vision | Muse Glimmer 1.5 30B UD-Q4_K_XL, 15.69 GB | Apache 2.0, dense, text/image/video input, 1M+ context. [AA 324](https://artificialanalysis.ai/models/muse-glimmer-1-5) and Agentic 69.8, the highest in this table. Dense layers split across GPU and CPU, so decode is slow. Closed-book knowledge is weak, so pair factual work with retrieval. |
| MIT alternative | Ornith 1.5 35B-A3B Q4_K_M, 21.71 GB | MIT, 35B total, 3B active, 256K context. No AA page. AI-Leaderboard Agentic 35.4. Vendor: SWE-bench Verified 79, Terminal-Bench 2.1 67.8 on Terminus-2 and 68.5 on Claude Code. Fits with CPU experts. Fewer independent matched tests than Qwen4 or Inkling. |

## Start with Qwen4

```bash
./build/bin/llama-server \
  -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
  --host 127.0.0.1 --port 8080 --no-mmproj --jinja \
  --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
  -ngl 99 -cmoe --moe-cache-fit -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
```

The n-gram table stays on the CPU and reads from disk through mmap. The 96 GB of RAM also lets you disable lazy mode if you prefer the table warm in page cache. `--moe-cache-fit` fills spare VRAM with hot experts. If loading fails, lower `-c` to 16384 or remove `--moe-cache-fit`. 32K is the local target. The advertised 1M context is far beyond this card.

Unsloth lists 4-bit total memory for Qwen4 at 21 GB to 25 GB with the table on SSD, so UD-Q4_K_M fits comfortably on this machine. UD-Q4_K_M is 35.18 GB on disk against 36.62 GB for UD-Q4_K_XL. The larger XL build is worth a try for a hard task if you want the extra precision. It needs the same settings and slightly more disk.

## Hard tasks: Inkling 2 Mini

```bash
pip install -U huggingface_hub
hf download unsloth/Inkling-2-Mini-GGUF \
  Inkling-2-Mini-UD-Q4_K_M.gguf --local-dir models/inkling

./build/bin/llama-server \
  -m models/inkling/Inkling-2-Mini-UD-Q4_K_M.gguf \
  --host 127.0.0.1 --port 8080 --no-mmproj --jinja \
  -ngl 99 -cmoe --moe-cache-fit -c 32768
```

Use Inkling 2 Mini for hard debugging, security work, or a task you will read carefully once, and keep Qwen4 for interactive daily work. Unsloth lists 4-bit total memory at 17 GB to 18 GB, which this machine covers. UD-Q4_K_XL is 17.63 GB and is worth trying when you want the larger 4-bit build. An optional 0.4 GB DSpark draft model can speed Inkling up. Unsloth's prebuilt build also claims faster decode than mainline on some GPUs, so compare both if speed matters.

## Quality-first: Muse Glimmer 1.5

```bash
./build/bin/llama-server \
  -hf unsloth/Muse-Glimmer-1.5-30B-GGUF:UD-Q4_K_XL \
  --host 127.0.0.1 --port 8080 --no-mmproj --jinja \
  -c 16384 --reasoning-effort high \
  --temp 1.0 --top-p 0.95 --top-k 64
```

Muse has no plain Q4_K_M file. Unsloth's UD-Q4_K_XL is 15.69 GB, converted from Meta's INT4 QAT weights and close to lossless for that source. It is the 4-bit K quant to use. `-ngl` stays on its `auto` default, so llama.cpp fits what it can in 12 GB. Check the startup log for the layer split. If loading fails, lower `-c` or set `-ngl N` from the log. Dense layers spill to system RAM, and every token waits on both sides. Drop `--no-mmproj` only when you need image or video input. Use it when answer quality matters more than speed, and add retrieval for factual questions.

## Other options

- Mistral 5 Nano Preview: UD-Q4_K_XL is 53.38 GB and fits with CPU experts on this machine. It activates 6.7B parameters, so decode runs slower than Qwen4 and Inkling. The release is a preview under the Mistral 5 Ecosystem Open-Weight License, with a history of chat-template fixes. Read the [large model notes](../models/large-models.md) before loading it.
- Ornith 1.5 35B-A3B: use `-hf ornith-ai/Ornith-1.5-35B-A3B-GGUF:Q4_K_M` with the same `-ngl 99 -cmoe --moe-cache-fit -c 32768` pattern.
- Neutrino-2: 4.8 GB in Fermion's runtime, a fast fallback on 8 GB or more NVIDIA memory. See [community builds](../notes/community-builds.md).
- Instant replies: Nanbeige4.3-3B Q4_K_M (2.79 GB, AA 281, Agentic 37.0), Granite 4.2 8B Q4_K_M, Ornith 1.5 9B Q4_K_M, or MiniCPM5-15B-A2.5B Q4_K_M fit fully or mostly in 12 GB VRAM. Higher quants of MiniCPM5 and Nanbeige also fit here if you want more precision.
- Qwen4 Swift variant: [community builds](../notes/community-builds.md) covers the trimmed-thinking build, which gained 10.5 points over stock Qwen4 in HenchBench.

## Limits

- Large MoE models need `-cmoe` or partial expert offload on a 12 GB card. Without it, experts overflow VRAM and loading fails.
- Qwen4's n-gram table must stay on the CPU or disk. Putting it in VRAM consumes the whole card before experts load.
- Dense 30B models cannot use `-cmoe`. Their layer split is slower than a small dense model in VRAM.
- Leave room for Linux and other applications. The host has 96 GB, so large CPU-resident sets fit, but context, compute buffers, and page cache still count.

## Related

[Large models](../models/large-models.md), [llama.cpp guide](../docs/llama-cpp.md), [8 GB VRAM and 32 GB RAM](8gb-vram-32gb-ram.md), [16 GB unified memory](16gb-unified.md), [community builds and runtimes](../notes/community-builds.md), [reading benchmarks](../notes/reading-benchmarks.md).

Sources: [Qwen4 card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [Unsloth Qwen4 guide](https://unsloth.ai/docs/models/qwen4), [Inkling card](https://huggingface.co/thinkingmachines/Inkling-2-Mini), [Unsloth Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini), [Muse Glimmer card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), [Unsloth Muse guide](https://unsloth.ai/docs/models/muse-glimmer), [Artificial Analysis on Muse Glimmer 1.5](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5), [AI-Leaderboard Agentic Coding Index](https://www.ai-leaderboard.dev/agentic_coding_index), [Qwen4 vs Inkling comparison](https://joshuawarren.com/blog/inkling-vs-qwen4-harness-and-hardware-guide/), [HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work), [Ornith 35B card](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B).

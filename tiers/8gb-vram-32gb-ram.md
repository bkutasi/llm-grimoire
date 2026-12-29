---
title: 8 GB VRAM and 32 GB RAM
updated: 2026-12-30
status: draft
tags: [tier, 8gb-vram, 32gb-ram]
---

# 8 GB VRAM and 32 GB RAM

The 8 GB card is the fast pool. The 32 GB of RAM holds experts and anything that does not fit in VRAM. Dense models run fastest fully on the card. MoE models keep attention, shared weights, and KV on the card, and put experts in RAM with `-cmoe`. Q4_K_M is the baseline quant here.

## Recommended models

| Role | Model | Fit and evidence |
| --- | --- | --- |
| Coding in VRAM | Ornith 1.5 9B Q4_K_M, 5.78 GB | MIT. On an 8 GB RX 7600M XT under Vulkan, an [independent llama.cpp test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith) measured about 928 tok/s prompt and 40.7 tok/s decode at short context. At about 28.5K context with Q8 KV in system RAM, decode fell to about 7 tok/s. Artificial Analysis has no entry. AI-Leaderboard marks it preliminary at 23.6. Keep 8K to 16K context. |
| Assistant and tools in VRAM | [Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) Q4_K_M, [2.79 GB](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF) | [AA Progress Index v1 281](https://artificialanalysis.ai/models/nanbeige4-3-3b), [AI-Leaderboard 37.0](https://www.ai-leaderboard.dev/agentic_coding_index), Apache 2.0. Fits fully in VRAM and leaves over 5 GB for KV and runtime. Q6_K at 3.72 GB is an optional precision bump. No independent 8 GB GPU speed test yet. Granite 4.2 8B Q4_K_M at 5.35 GB is the fallback with [HenchBench](https://gremlinlabs.com/blog/henchbench-testing-20-local-models-agentic-assistant-work) evidence. |
| More capable MoE, experts in RAM | MiniCPM5-15B-A2.5B Q4_K_M, 9.12 GB | [AA 264](https://artificialanalysis.ai/models/minicpm5-15b-a2-5b), [Agentic 26.1](https://www.ai-leaderboard.dev/agentic_coding_index). 15B total, 2.5B active. The file is slightly larger than VRAM, so `-cmoe` sends experts to RAM. Q5_K_M at 11.63 GB is an optional precision upgrade while 32 GB system RAM has room. Needs llama.cpp b12847 or newer and `--min-p 0`. Each token crosses PCIe, so expect slower replies than dense models fully in VRAM. |
| Tiny reasoning, separate runtime | Neutrino-2, 4.8 GB | Vendor: NVIDIA Turing or newer, 6 GB cards supported, 8 GB cards at full speed, 32K context on 8 GB with Fermion-KV. Separate runtime and license. |

## Dense model in VRAM

```bash
./build/bin/llama-server \
  -hf ornith-ai/Ornith-1.5-9B-GGUF:Q4_K_M \
  --host 127.0.0.1 --port 8080 --no-mmproj --jinja \
  -ngl 99 -c 16384 -fa on \
  --cache-type-k q8_0 --cache-type-v q8_0
```

For assistant and tool work, switch to `Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M` with `-ctk q5_1 -ctv q5_1` and start at 32K context. For Granite, use `ibm-granite/granite-4.2-8b-GGUF:Q4_K_M`. Check the startup log to confirm KV is on the GPU. If KV spills to RAM and decode drops, lower `-c` to 8192. Drop the Q8 KV flags to test default precision.

## MoE with experts in RAM

```bash
./build/bin/llama-server \
  -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M \
  --host 127.0.0.1 --port 8080 --jinja \
  -ngl 99 -cmoe --moe-cache-fit \
  -c 8192 -fa on --min-p 0
```

`-cmoe` keeps experts in system RAM. `--moe-cache-fit` uses spare VRAM for hot experts. If loading fails, lower `-c` or remove `--moe-cache-fit`. To try the optional higher-precision file, swap the repo for `bartowski/MiniCPM5-15B-A2.5B-GGUF:Q5_K_M` and keep the same command. The same pattern works for larger MoE models, with slower decode as more active parameters run on the CPU.

## Stretch options

Both stretch models fit across 8 GB VRAM and 32 GB RAM at 4-bit. Keep them for hard tasks with other apps closed and context low.

- Qwen4-35B-A3B UD-Q4_K_M: 35.18 GB on disk, including the 11.52 GB n-gram table. Unsloth lists 4-bit total memory at 21 GB to 25 GB with the table on SSD. Start with 8K context:

```bash
./build/bin/llama-server \
  -hf unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M \
  --host 127.0.0.1 --port 8080 --no-mmproj --jinja \
  --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU \
  -ngl 99 -cmoe --moe-cache-fit -c 8192
```

- Inkling 2 Mini UD-Q4_K_M: 16.61 GB. Unsloth lists 4-bit total memory at 17 GB to 18 GB, so it fits with `-cmoe` and fewer cached experts. Expect slower decode than Ornith or Granite.

If Qwen4 4-bit fails to load, the 3-bit UD-Q3_K_XL is 30.88 GB on disk and 17 GB to 19 GB total. It falls below the Q4 baseline used in these notes, so treat it as a last resort.

## Models that miss this tier

- Mistral 5 Nano Preview: the smallest 2-bit file is 26.76 GB and drops to 81.84% top-token agreement. That leaves no room for a useful context or the vision projector.
- Muse Glimmer 1.5: dense UD-Q4_K_XL is 15.69 GB and splits layers across PCIe. The 2-bit file still needs dense offload and loses quality. It needs a larger GPU or the 12 GB plus 96 GB setup.
- Qwen4's n-gram table in RAM: the 4-bit shard plus the 11.52 GB table exceeds this machine's headroom. Keep the table on SSD with `--load-mode mmap --lazy-mode on`.

## Related

[Small models](../models/small-models.md), [large models](../models/large-models.md), [llama.cpp guide](../docs/llama-cpp.md), [16 GB unified memory](16gb-unified.md), [12 GB VRAM and 96 GB RAM](12gb-vram-96gb-ram.md), [community builds and runtimes](../notes/community-builds.md), [reading benchmarks](../notes/reading-benchmarks.md).

Sources: [Ornith 9B card](https://huggingface.co/ornith-ai/Ornith-1.5-9B), [Ornith 8 GB test](https://www.shaylinchetty.com/posts/2026-09-being-cheap-with-ornith), [AI-Leaderboard Agentic Coding Index](https://www.ai-leaderboard.dev/agentic_coding_index), [Granite card](https://huggingface.co/ibm-granite/granite-4.2-8b), [Nanbeige4.3-3B GGUF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF), [MiniCPM5 card](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B), [Neutrino-2 post](https://www.fermionresearch.com/research/neutrino-2/), [Unsloth Qwen4 guide](https://unsloth.ai/docs/models/qwen4), [Unsloth Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini).

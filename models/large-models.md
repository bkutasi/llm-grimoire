---
title: Large models
updated: 2026-12-30
status: draft
tags: [models, moe, dense, large]
---

# Large models

Models that need system RAM for experts or layers. The practical home for most of them is 12 GB VRAM plus 96 GB RAM. All sizes are decimal GB.

## Qwen4-35B-A3B

Alibaba's model, Apache 2.0. It has 35B total parameters, 3B active, roughly 20B more in n-gram embeddings, and 2B for MTP. Native context is 1,048,576 tokens with text, image, and video input ([card](https://huggingface.co/Qwen/Qwen4-35B-A3B)). The n-gram table is real disk and memory, so the download is larger than the 35B name suggests, and a roster that counts every module lists 56.8B total ([TinyLeague](https://tinyleague.org)).

[Unsloth's guide](https://unsloth.ai/docs/models/qwen4) lists `UD-Q4_K_M` at 35.18 GB on disk, including the 11.52 GB n-gram table, and `UD-Q4_K_XL` at 36.62 GB. Memory with that table left on SSD is listed as 10-11 GB for 1-bit, 12-16 GB for 2-bit, 17-19 GB for 3-bit, 21-25 GB for 4-bit, 26-28 GB for 5-bit, and 41 GB for 8-bit. The official llama.cpp recipe keeps the table out of VRAM with `-ot per_layer_token_embd=CPU` and can read it lazily with `--load-mode mmap --lazy-mode on`.

On the index tables, Qwen4 holds 305 on Artificial Analysis Progress Index v1 and 58.1 on [AI-Leaderboard.dev](https://www.ai-leaderboard.dev/agentic_coding_index) Agentic Coding Index. Unsloth's vendor summary gives 61.8 on DeepSWE v1.1 and 21.2 on Terminal-Bench 4.1. In [Joshua Warren's same-machine llama.cpp comparison](https://joshuawarren.com/blog/inkling-vs-qwen4-harness-and-hardware-guide/), Qwen4 decoded about four times faster than Inkling 2 Mini and finished solved cases about three times sooner. On three held-out suites it scored 142/155, 38/50, and 109/150, against Inkling's 144, 42, and 146. The 3-point suite gap is small next to the 4x decode gap.

Fit: default daily driver on 12 GB VRAM plus 96 GB RAM with UD-Q4_K_M, `-cmoe`, the n-gram table outside VRAM, and 32K context. On 16 GB unified memory, even 4-bit needs 21-25 GB total. On 8 GB VRAM plus 32 GB RAM it fits on paper with UD-Q4_K_M, the table on SSD, and low context, but 32 GB leaves little page cache and speed depends on disk and CPU. The Swift-Qwen4 build in [community builds](../notes/community-builds.md) is a trimmed-thinking variant that gained 10.5 points over stock Qwen4 in HenchBench.

## Inkling 2 Mini

Thinking Machines' model, Apache 2.0, 26.4B total in a looped MoE. It activates 3.4B parameters per pass and 5.4B effective because the middle layers run three times. It has 1M context and text plus image input ([card](https://huggingface.co/thinkingmachines/Inkling-2-Mini)).

The official checkpoint is about 20 GB in mixed NVFP4 and MXFP8. [Unsloth's GGUFs](https://unsloth.ai/docs/models/inkling-2-mini) run in mainline llama.cpp: `UD-Q4_K_XL` is 17.63 GB, `UD-Q4_K_M` 16.61 GB, `UD-IQ4_XS` 15.73 GB, `UD-Q3_K_XL` 13.63 GB, `UD-IQ3_XXS` 11.66 GB, `UD-Q2_K_XL` 9.14 GB, and `UD-Q8_K_XL` 22.87 GB. Unsloth lists total memory as 13-15 GB for 3-bit, 17-18 GB for 4-bit, and 24 GB for 8-bit. The vision projector adds 0.64 GB, and an optional DSpark draft model adds 0.4 GB.

Vendor figures are 48.2% on DeepSWE v1.1 and 77.9% on SWE-bench Pro v2 Hard. Independent tests agree that it is the accuracy choice. It won all three suites in the Joshua Warren comparison above. In HenchBench, Inkling 2 Mini 4-bit at 16.10 GB ranked second of 22 with 97.2, 23 of 26 strict passes, and 45.2 tok/s. The 8-bit build ranked first at 97.7, and the BF16 build ranked fourth at 93.9. HenchBench used Apple silicon with MLX, while the llama.cpp rows in the comparison above ran on an NVIDIA DGX Spark GB10. On the indices, Inkling holds 300 on Progress Index v1 and 46.7 on AI-Leaderboard Agentic Coding Index.

Fit: on 12 GB VRAM plus 96 GB RAM run `UD-Q4_K_M` with `-cmoe` at 32K for hard debugging, security work, or when accuracy matters more than time. UD-Q4_K_XL is the larger 4-bit option. On 8 GB VRAM plus 32 GB RAM the 4-bit build fits with CPU experts, but it is slower. On 16 GB unified memory UD-Q4_K_M needs 17 GB to 18 GB total and misses the 14 GB to 15 GB target. UD-Q3_K_XL is 13.63 GB and 13 GB to 15 GB total, below the Q4 baseline. Unsloth's prebuilt llama.cpp claims up to 1.9x faster decode than mainline on some GPUs, so test both if speed matters.

## Muse Glimmer 1.5 30B

Meta Superintelligence Labs, Apache 2.0. A roughly 29.6B dense model including its vision encoder, with text, image, and video input and 1M+ context. The December 18, 2026 update added video. It uses repeating local and global attention layers ([card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), [Unsloth](https://unsloth.ai/docs/models/muse-glimmer)).

Quant options from Unsloth: `UD-Q4_K_XL` is 15.69 GB and converted directly from Meta's INT4 QAT weights, `UD-Q3_K_XL` is 14.12 GB, `UD-Q2_K_XL` is 12.44 GB, and `UD-IQ2_XXS` is 10.74 GB. Meta's own GGUF is 17.4 GB at Q4_K. Unsloth recommends `UD-Q4_K_XL` for 18 GB and up, while its 3-bit quant targets 16 GB and up and the 2-bit quants target 12 GB and 14 GB and up.

Its index scores are 324 on Artificial Analysis Progress Index v1, the highest in this comparison, and 69.8 on [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) Agentic Coding Index. Meta reports 74.1% on DeepSWE. AA flags closed-book knowledge as its main weakness and reports high hallucination or refusal rates on its knowledge evaluation, so pair it with retrieval for factual work.

Fit: a quality-first model on 12 GB VRAM plus 96 GB RAM. It is dense, so `-cmoe` does not apply. Layers split between the 12 GB card and the CPU, and every generated token waits on the slower side. It misses 16 GB at 4-bit, where the 2-bit file is 12.44 GB and leaves too little for KV and apps while losing quality. Expect slower generation than Qwen4 and Inkling alongside higher scores on some hard tasks.

## Mistral 5 Nano Preview (NemoChonk)

Preview release with NVIDIA, 95.2B total and 6.7B active, 1M context, text and image input, and reasoning effort levels low, high, and max with high as default. The license is the Mistral 5 Ecosystem Open-Weight License, with separate commercial terms. Check them before commercial use. The card lists one H100 or H200 at FP8 as required hardware ([card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)).

Unsloth's GGUF table ([guide](https://unsloth.ai/docs/models/mistral-5-nemochonk)): `UD-Q4_K_XL` is 53.38 GB with 98.28% average top-token agreement against its lossless `UD-Q8_K_XL`, `UD-Q3_K_XL` is 49.91 GB at 96.28%, `UD-IQ3_XXS` 41.40 GB, `UD-Q2_K_XL` 38.33 GB, and `UD-IQ2_XXS` 26.76 GB at 81.84% top-token agreement. The last one is for 32 GB setups with short context and visibly lower fidelity. The vision projector adds 3.34-3.38 GB and an optional MTP drafter adds 3.53 GB.

Mistral's card quotes Artificial Analysis Intelligence Index v5.0.2 at 35.6, alongside Inkling 2 Small at 30.7, Qwen3.8 Flash Next at 28.2, and Qwen4-35B-A3B at 24.7. Those are different model sizes and a vendor-chosen table. Unsloth also reports that mainline chat-template issues stripped thinking and depressed DeepSWE scores until fixed, so use a current build and verify the template before judging quality.

Fit: 12 GB VRAM plus 96 GB RAM holds `UD-Q4_K_XL` with CPU experts, within Unsloth's 64 GB total recommendation for that quant. Decode is slower than Qwen4 because 6.7B parameters are active per token instead of 3B. It is a preview and a quality-first experiment. It needs more memory than 16 GB unified or 8 GB plus 32 GB at useful quality.

## Ornith 1.5 35B-A3B

Ornith's MoE, MIT licensed, 35B total and 3B active, with 256K context. The official Q4_K_M GGUF is 21.71 GB ([card](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B), [GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)).

Vendor results on its own harness: SWE-bench Verified 79, Terminal-Bench 2.1 67.8 on Terminus-2 and 68.5 on Claude Code, SWE-bench Pro 59.6, HLE 25.6 without tools and 33.4 with tools, MCP-Atlas 70.2, and ClawEval 72.5. These are vendor-run. Artificial Analysis has no page for it, while [AI-Leaderboard](https://www.ai-leaderboard.dev/agentic_coding_index) gives it Agentic Coding Index 35.4. There are fewer independent matched comparisons than for Qwen4 and Inkling 2 Mini.

Fit: works on 12 GB VRAM plus 96 GB RAM with `-cmoe` and 32K context. It can fit on 8 GB VRAM plus 32 GB RAM with CPU experts, but leaves little room for KV and desktop apps. Choose it if the MIT license matters or Qwen4's behavior does not suit your tasks.

## Other candidates

| Model | Status and fit |
| --- | --- |
| [Flint 1.1](https://huggingface.co/unsloth/flint-v1.1-GGUF) | 39.8B total with about 2.5B active, Apache 2.0, 262K context. Coding-focused and getting positive early Mac results, but llama.cpp support is recent and matched tests on these budgets are thin. A reasonable experiment on 12 GB VRAM plus 96 GB RAM. |
| [LFM2.5-24B-A2B](https://huggingface.co/LiquidAI/LFM2.5-24B-A2B-GGUF) | 24B total with 2.45B active, LFM Open License 1.0, 131K context, released 12 October 2026. QAD-Q4_0 is 13.58 GB and fits a 14 GB to 15 GB budget on 16 GB unified memory at short context. Q4_K_M is 14.53 GB and leaves too little for KV and runtime. AA has no page for this release. AI-Leaderboard marks it preliminary at 14.0 from five vendor scores: GPQA-Diamond 74.42, HLE 7.4, MATH-500 96.04, SciCode 32.71, IFBench 74.69. |
| [NVIDIA Nemotron 3.5 Lightning 30B-A3B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4) | 30B total and 3B active with Mamba-2 and attention layers, up to 1M advertised context with 256K in NVIDIA's single-H100 recipe, OpenMDW 1.1 license. Fits with expert offload, but independent matched tests here are limited. |

---
title: llama.cpp on NVIDIA and macOS
updated: 2026-12-30
status: draft
tags: [llama.cpp, nvidia, macos, memory]
---

# llama.cpp on NVIDIA and macOS

[llama.cpp](https://github.com/ggml-org/llama.cpp) loads local models and serves a chat page in your browser. Commands assume Linux with an NVIDIA card or macOS on Apple silicon. Use a current build when a model needs a new architecture.

## Build

### NVIDIA

Needs a recent driver, CUDA toolkit (`nvcc` on `PATH`), Git, CMake, and a C++ compiler. See the [CUDA build notes](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#cuda).

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j "$(nproc)"
./build/bin/llama-server --list-devices
```

On an RTX 3080 Ti, add `-DCMAKE_CUDA_ARCHITECTURES=86` to the configure command to cut build time.

### macOS

Needs Xcode command line tools, CMake, and Git. See the [install notes](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md).

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build
cmake --build build --config Release -j "$(sysctl -n hw.ncpu)"
./build/bin/llama-server --list-devices
```

Do not add `-DGGML_CUDA=ON` on a Mac. `brew install llama.cpp` gives a packaged build.

## Run

From the `llama.cpp` folder, start MiniCPM5 with one command:

```bash
./build/bin/llama-server -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M --host 127.0.0.1 --port 8080 --jinja -ngl 99 -fa on -c 32768 --min-p 0
```

`-hf` downloads the repository and quant. Add `--no-mmproj` to skip a vision projector. The server default is port 9931, while these notes use 8080. Keep `--host 127.0.0.1` for local use and add authentication plus a firewall before exposing the port.

For local files use `-m model.gguf`. For split files, point `-m` at the `00001-of-00002` file and keep every shard together. Pass a projector with `--mmproj FILE`. See the [server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).

Check the server and send a test request:

```bash
curl -s http://127.0.0.1:8080/v1/models
curl -s http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{"model":"<id from /v1/models>","messages":[{"role":"user","content":"Reply with OK."}],"max_tokens":16}'
```

Use the model id returned by `/v1/models`.

## Flags

| Flag | Effect |
| --- | --- |
| `-ngl auto`, `-ngl all`, `-ngl N` | Layers on GPU. Default is auto. `-ngl 0` is CPU only. Check the startup log for the split. |
| `-c N` | Context size in tokens. Start at 8K to 16K on an 8 GB card and 32K on a 12 GB card. |
| `--fit on`, `--fit off` | Fits unset memory values automatically. On by default. A pinned `-c` or `-ngl` becomes a hard request. |
| `-fa on --cache-type-k q8_0 --cache-type-v q8_0` | Flash attention with 8-bit KV cache. Roughly halves KV memory. Test quality before long work. |
| `-cmoe`, `-ncmoe N` | Keeps all experts, or the first N layers of experts, in RAM. On unified memory this changes placement, not total capacity. |
| `--moe-cache-fit`, `--moe-cache-mib N` | Keeps hot MoE experts in spare VRAM. `--moe-cache-fit` chooses values from free memory. See the [MoE cache guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md). |
| `-ot per_layer_token_embd=CPU` | Keeps Qwen4's n-gram table out of VRAM. |
| `--load-mode mmap --lazy-mode on` | Reads tensors from disk when RAM is tight. |
| `--jinja` | Uses the model's chat template. Keep it for reasoning and tool calling. On by default in current builds. |
| `--reasoning-effort LEVEL` | Sets reasoning effort for templates that support it. Use the level named on the model card. |
| `--no-mmproj` | Skips the vision projector when loading with `-hf`. Saves memory for text-only use. |

## Memory

- Peak memory is weights plus KV cache or recurrent state, compute buffers, any projector or draft head, the server, and your desktop. The quant file is only the first term.
- Dense models are fastest fully in VRAM. Partial offload sends every token through PCIe and RAM.
- MoE models read only the active experts per token. File size sets whether the model fits, while active parameters and memory bandwidth set speed.
- On 16 GB unified memory, keep total use at 14 GB to 15 GB and close heavy apps for long chats. Prefer MoE models with few active parameters. Plan for 8K to 32K context even when a card advertises 1M.
- Model memory lines use q8_0 KV with flash attention, which takes 1.0625 bytes per cached value. They count full attention over the full context, including repeated slots in looped models, sliding-window layers only to their window, and the sparse indexer caches for Qwen4 and Mistral. Loaded estimates add roughly 1.5 GB or 10% for runtime, compute, and recurrent state. Qwen4's 11.5 GB n-gram table stays on SSD and is not counted.
- Those figures are total memory, not VRAM, and omit the desktop and browser. When KV outgrows VRAM, llama.cpp keeps it in RAM at a speed cost.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| CMake cannot find CUDA | Install the CUDA toolkit, put `nvcc` on `PATH`, rerun with `-DGGML_CUDA=ON`, and check `--list-devices`. |
| Loading runs out of memory | Lower `-c`, add `--no-mmproj`, use `-cmoe` or `-ncmoe N`, pick a smaller quant, or enable Q8 KV. A pinned `-ngl` or `-c` may stop `--fit` from adjusting. |
| Replies are slow | Check the log for the CUDA or Metal backend and layer split. Experts in RAM make decode depend on CPU speed and memory bandwidth. |
| Empty reply or long wait | Raise the output limit, lower reasoning effort, or shorten the prompt. |
| Garbled output or template errors | Update llama.cpp, keep `--jinja`, and use the sampling values from the model card. |
| Model does not load | Check the card for a minimum build and required flags. MiniCPM5 needs b12847 or newer, Nanbeige4.3-3B needs `nanbeige` support, Qwen4 needs n-gram embedding support, and Muse Glimmer needs a current build. |

## Measure

Record the exact command, model file, llama.cpp build, backend, GPU and driver, context size, KV precision, active slots, reasoning effort, prompt and output tokens, peak memory, and other GPU jobs. Use at least three varied prompts because repeated prompts hit the prefix cache. See [reading benchmarks](../notes/reading-benchmarks.md) for score comparisons and [llama.cpp performance tips](https://github.com/ggml-org/llama.cpp/blob/master/docs/development/token_generation_performance_tips.md).

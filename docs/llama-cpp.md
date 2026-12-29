---
title: llama.cpp on NVIDIA and macOS
updated: 2026-12-30
status: draft
tags: [llama.cpp, nvidia, macos, memory]
---

# llama.cpp on NVIDIA and macOS

Build from a current checkout when a model card asks for a newer build or a packaged build fails on a new architecture. The commands below assume Linux with an NVIDIA card and macOS on Apple silicon. Read the startup log before trusting fit or speed.

## Prerequisites

For NVIDIA on Linux, install a current driver, the CUDA toolkit with `nvcc` on `PATH`, Git, CMake, and a C++ compiler. The [CUDA section of the build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#cuda) covers toolkit setup.

For macOS, install Xcode command line tools (`xcode-select --install`), CMake, and Git. Metal and Accelerate are on by default. CMake downloads a few dependencies on the first configure.

## Build on NVIDIA

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j "$(nproc)"
./build/bin/llama-server --version
./build/bin/llama-server --list-devices
```

CMake usually chooses the right CUDA architecture. On a known target, add `-DCMAKE_CUDA_ARCHITECTURES=86` for an RTX 3080 Ti to cut build time. The binary still includes the CPU backend.

## Build on macOS

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build
cmake --build build --config Release -j "$(sysctl -n hw.ncpu)"
./build/bin/llama-server --list-devices
```

Do not pass `-DGGML_CUDA=ON` on macOS. `brew install llama.cpp` provides a packaged build, listed in the [install docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md). Compile from source when you need a newer architecture or the newest fixes.

## Serve a model

`-hf` downloads a Hugging Face repository and quant. It also fetches the vision projector when the repository has one, unless you pass `--no-mmproj`. This example runs MiniCPM5-15B-A2.5B, a text-only MoE, at 32K context with Q4_K_M. It needs llama.cpp b12847 or newer:

```bash
./build/bin/llama-server \
  -hf openbmb/MiniCPM5-15B-A2.5B-GGUF:Q4_K_M \
  --host 127.0.0.1 --port 8080 --jinja \
  -ngl 99 -fa on -c 32768 --min-p 0
```

The server defaults to port 9931. The examples use 8080. Keep `--host 127.0.0.1` for local use. Add authentication and a firewall before exposing the port.

With local files, use `-m model.gguf`. For split files, download every shard next to the first and point `-m` at the `00001-of-00002` file. Pass the projector separately with `--mmproj FILE`. The [server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) documents file discovery and flag defaults.

Check the server from another terminal:

```bash
curl -s http://127.0.0.1:8080/v1/models
```

Use the model id returned by `/v1/models` in a request:

```bash
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"<id from /v1/models>","messages":[{"role":"user","content":"Reply with OK."}],"max_tokens":16}'
```

## Flags that matter

| Flag | What it does |
| --- | --- |
| `-ngl auto\|all\|N` | Sets how many layers go to the GPU. The default is `auto`. `-ngl 0` gives a CPU-only baseline. Check the startup log for the actual split. |
| `-c N` | Sets context length in tokens. Start at 8K to 16K on an 8 GB card and 32K on a 12 GB card with 96 GB of RAM. |
| `--fit on\|off` | Adjusts unset memory arguments to fit the device. It is on by default. Pinning `-c` or `-ngl` makes that value a hard request. |
| `-fa on --cache-type-k q8_0 --cache-type-v q8_0` | Enables flash attention and an 8-bit KV cache. This roughly halves KV memory. Test answer quality before relying on it for long work. |
| `-cmoe`, `-ncmoe N` | Keeps all experts, or the first N layers of experts, in system RAM. On unified memory this changes placement, not total capacity. |
| `--moe-cache-fit`, `--moe-cache-mib N` | Keeps hot MoE experts in spare GPU memory. `--moe-cache-fit` chooses the arguments from free memory and CPU count. See the [MoE cache guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md). |
| `-ot per_layer_token_embd=CPU` | Keeps Qwen4's n-gram table in CPU memory instead of pushing it into VRAM. |
| `--load-mode mmap --lazy-mode on` | Maps model files and reads designated tensors such as Qwen4's n-gram table from disk on demand. Useful when RAM is tight. |
| `--jinja` | Uses the model's Jinja chat template. Keep it on for reasoning and tool calling. It is on by default in current builds. |
| `--reasoning-effort LEVEL` | Sets reasoning effort for templates that support it. Use the level named in the model card. |
| `--no-mmproj` | Skips the vision projector when loading with `-hf`. Saves memory for text-only runs. |

`-ngl` controls placement, not a memory cap. Some tensors can still stay on the CPU. MoE cache arguments only help when experts live outside VRAM.

## Memory rules

- Peak memory is weights plus KV cache or recurrent state, compute buffers, any projector or draft head, the server, and the desktop. The quant file size is only the first term.
- KV grows with context, layer count, KV heads, and precision. Hybrid sliding-window and linear-attention layers need less than full attention. Q8 KV with flash attention cuts it further. Test quality after changing precision.
- Dense models run fastest fully in VRAM. Partial offload sends every token through PCIe and system RAM, so small changes in `-ngl` can change speed a lot.
- MoE models read only the active experts per token. Total file size decides whether the model fits. Active parameters and memory bandwidth decide speed when experts sit in RAM. A small GPU expert cache can still help decode.
- On 16 GB unified memory, start with a MoE that has few active parameters. MiniCPM5-15B-A2.5B activates 2.5B of its 15B parameters per token. Dense 7B to 14B models read all weights per token and tend to decode slower on CPU and iGPU paths.
- Unified memory is one pool. On a 16 GB Mac or APU, keep peak use at 14 GB to 15 GB and leave 1 GB to 2 GB for the OS and desktop. Close heavy apps for long-context runs. Plan for 8K to 32K context even when a card advertises 1M.

Representative 4-bit K sizes, decimal GB from the model repositories:

| Model | Weights | Notes |
| --- | ---: | --- |
| Nanbeige4.3-3B | 2.79 | Q4_K_M, Apache 2.0. Q6_K 3.72, Q8_0 4.43, BF16 8.34 |
| Granite 4.2 8B | 5.35 | Dense, Q4_K_M |
| Ornith 1.5 9B | 5.78 | Dense, Q4_K_M. Q8_0 9.79 |
| MiniCPM5-15B-A2.5B | 9.12 | MoE, official Q4_K_M. Q5_K_M 11.63 and Q6_K 13.33 from bartowski |
| Muse Glimmer 1.5 30B | 15.69 | Dense, UD-Q4_K_XL from Meta's INT4 QAT weights |
| Inkling 2 Mini | 16.61 | Looped MoE, UD-Q4_K_M. UD-Q4_K_XL 17.63 |
| Qwen4-35B-A3B | 35.18 | UD-Q4_K_M includes an 11.52 GB n-gram table, so the model shard is 23.66 GB. Unsloth reports 21-25 GB total memory for 4-bit with the table on SSD. Keeping the table in RAM adds 11.52 GB |
| Mistral 5 Nano Preview | 53.38 | MoE, UD-Q4_K_XL |

For dense models, plan 1 GB to 3 GB above weights for runtime and short context, then add KV for your target context. For MoE models and models with a published total-memory table, use that table. A 16 GB unified fit includes weights, KV, runtime, and desktop inside 14 GB to 15 GB.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| CMake cannot find CUDA | Install the CUDA toolkit, put `nvcc` on `PATH`, rerun with `-DGGML_CUDA=ON`, and check `--list-devices`. |
| Allocation fails while loading | Lower `-c`, pass `--no-mmproj`, move experts to CPU with `-cmoe` or `-ncmoe N`, use a smaller quant, or enable Q8 KV. A pinned `-ngl` or `-c` may be keeping `--fit` from adjusting. |
| Generation is slow | Check the log for the CUDA or Metal backend and the layer split. Experts in system RAM make decode depend on CPU speed and memory bandwidth. Remove `--moe-cache-fit` only if it takes memory needed by KV. |
| Empty reply or long wait | Raise the output token limit, lower reasoning effort, or shorten the prompt. |
| Garbled output or template errors | Update llama.cpp, keep `--jinja`, and use the template and sampling values from the model card. |
| Model does not load | Check the model card for a minimum build and required flags. MiniCPM5 needs llama.cpp b12847 or newer. Nanbeige4.3-3B needs `nanbeige` support. Qwen4 needs current n-gram embedding support, and Muse Glimmer needs current upstream support. |

## Measure without fooling yourself

Keep the model hash, quant file, llama.cpp build, backend, GPU and driver, context size, KV precision, active slots, prompt and output lengths, other GPU jobs, and the exact command. Use varied prompts at least three times. Repeated prompts benefit from prefix caching. Speculative decoding trades draft cost for accepted tokens. With unified KV, parallel slots share the context budget. Record peak memory and both prompt and decode speed. The [benchmark notes](../notes/reading-benchmarks.md) cover score comparisons.

## Sources

- [llama.cpp build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)
- [llama.cpp install options](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md)
- [llama.cpp server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
- [MoE cache guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md)
- [Performance tips](https://github.com/ggml-org/llama.cpp/blob/master/docs/development/token_generation_performance_tips.md)
- [Unsloth Qwen4 guide](https://unsloth.ai/docs/models/qwen4), [Unsloth Muse Glimmer guide](https://unsloth.ai/docs/models/muse-glimmer), [Unsloth Inkling guide](https://unsloth.ai/docs/models/inkling-2-mini), [Unsloth Mistral NemoChonk guide](https://unsloth.ai/docs/models/mistral-5-nemochonk)

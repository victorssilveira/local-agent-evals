# 19 — One good run is not the model's speed: 39 tok/s at 60K in the morning, 7.9 in the afternoon, same setup

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (5 Dec) |
| **Setup** | Windows 11, 16 GB AMD GPU, 32 GB RAM. Ollama 0.40.19 (a test instance, separate from production) with its Vulkan backend. Qwen3-Coder-30B-A3B, a mixture-of-experts coding model, 3-bit dynamic quantization (13.8 GB file). 8-bit KV cache, 65,536 tokens of context allocated, one request at a time |
| **Sample** | Two measurements of the same configuration, about eight hours apart: in the morning one cold call and three warm calls per prompt length; in the afternoon one cold and one warm call per cache fill level |
| **Confidence** | `directional`: two runs, and the cause of the difference was not isolated |

## The question

The coding model had just passed the speed bar for a second agent model (35 tokens/s with a ~60K prompt) on one runtime path.
Is that its speed on this machine?

## Context

The model's file plus its KV cache at 64K is slightly larger than the GPU's free memory.
On this path the runtime reports the model as "100% on GPU", and the GPU driver places what does not fit in shared system memory.
Other models measured the same day, on the same runtime and backend, were stable between morning and afternoon (the primary model gave 74 / 68 / 57 tokens/s in the morning and 74 / 64 / 58 in the afternoon).

## How it was tested

The morning number came from a pre-registered speed matrix (short, ~17K and ~60K prompts).
The afternoon number came from a second pre-registered test, a ladder of context sizes and KV cache types, which included this model at the same settings: generation measured with a short prompt, with the cache about 45% full (~29K tokens) and about 88% full (~58K).
Both runs logged the runtime's own memory-fit line, and the afternoon run also sampled the GPU's dedicated and shared memory and the server process's RAM every 10 seconds.

## Result

| Run | Short | ~29K / ~17K | ~58K / ~60K | GPU memory |
|---|---|---|---|---|
| Morning | 68 | 53 (17K) | **39** (60K) | not sampled per call |
| Afternoon | 53 | 14 (29K) | **7.9** (58K) | 11.4 GB dedicated, 4–5 GB in shared memory; the server process at ~20 GB of RAM |

The runtime's fit line was the same in both runs: 49 layers, 9 of them "overflowing", about 14.0 GiB used and about 1 GiB free.
In the afternoon, the memory guard of the test stopped the queue when free RAM dropped to 1.8 GB.

## What changed

The model was reclassified from "passes the speed bar on this path" to "no stable path on this machine", and dropped from the candidates for production.
The morning's 39 tokens/s stayed in the record as the favorable case, not as the model's speed.

## What it teaches

When a model sits at the edge of GPU memory, one good measurement shows how the memory happened to be placed on that load, not what the model does on that machine.
Measure it again on a different load and at a different time, and sample shared memory and the server's RAM while it runs.
A runtime that says "100% on GPU" can still be serving part of the model from system memory.

## Limits

- Two measurements; the afternoon fill points (29K and 58K) are not the morning's (17K and 60K), although 58K and 60K are close.
- The cause was not isolated: the driver's placement on each load, what else had run on the GPU that day, and memory fragmentation are all candidates.
- One runtime version and one backend; the model's other paths (a standalone `llama-server` with part of the experts on the CPU) gave a stable but lower 17 tokens/s at 60K.

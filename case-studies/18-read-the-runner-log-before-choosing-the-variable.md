# 18 — Read the runner's log before choosing the variable: the flash-attention switch changed nothing, and the 60K slowdown may have followed GPU memory

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (2–3 Dec comparison, 4 Dec follow-up); October 2026 baseline from [case 12](12-rocm-vs-vulkan-depends.md) |
| **Setup** | Windows 11, 16 GB AMD GPU (driver 26.11.2), Ryzen 5 CPU, 32 GB RAM, models on an SSD. Ollama 0.34.2 (production) on ROCm and on Vulkan; in the first round also Ollama 0.40.19, LM Studio 0.4.29 (ROCm and Vulkan runtimes) and `llama-server` b12931 on Vulkan. Context 65,536, 8-bit KV cache, one request at a time, text only. Models: `gpt-oss:20b` (the agent's primary), Gemma 4 26B-A4B (4-bit QAT) and a dense 27B Qwen3 variant (4-bit), the same file in every server |
| **Sample** | Per cell: one cold call (discarded) and three warm calls at short, ~17K and ~60K prompt length; a short reference measured at the start and the end of each window; two 200-call stability runs on the primary model in the follow-up |
| **Confidence** | `medium` for the server comparison and for Vulkan vs ROCm on the primary model (pre-registered criteria, valid reference, tight ranges, one day); `directional` for the memory explanation (found after the data); the flash-attention question was **not answered** by its own test |

## The question

Which local inference server gets the most out of this GPU for the three models the agent uses?
Then, after the first round measured the primary model at 1.7 tokens/s with a 60K prompt, against about 32 in October on the same runtime: was it the forced flash-attention setting, or the new GPU driver?

## Context

Production runs Ollama 0.34.2 on ROCm with an 8-bit KV cache and the runtime's default flash-attention setting (`auto`).
The agent's fixed prompt is about 17K tokens, and long sessions reach 60K.
The first round compared servers with one common configuration for every arm, which forced flash attention `on`.
In October, the same runtime version with the same cache type had generated about 32 tokens/s at 60K.

## How it was tested

Both rounds were pre-registered: plan, criteria and predictions written and hashed before the first model call, with every later analysis labeled exploratory.
Speed was measured client-side by streaming, the same way in every server: time to first token for prefill, and tokens after the first divided by the time after the first for generation.
Each call used a new prompt, so no server could reuse a cached prefix.

The follow-up asked two questions on the same day and driver:
- **Q1:** the production server with flash attention `auto` (production) and `on` (the first round's setting). If `auto` gave about 32 and `on` about 1.7, the forced setting was the cause; if both stayed slow, the driver was.
- **Q2:** the same server on Vulkan, which in October had been the fastest backend for the primary model and was never adopted. It passed only if, against ROCm `auto` in the same window, it was at least 15% faster at 60K with separated ranges, no slower on short prompts, no more than 25% slower on the 17K prefill, as good at tool calling, fully on the GPU and without errors beyond the known noise.

Each cell recorded the server's own command line and the runner's log lines for flash attention, KV type and GPU library.

## Result

**First round, common configuration (median of three warm calls, tokens/s at ~60K):**

| Server | `gpt-oss:20b` | Gemma 26B | Qwen 27B |
|---|---|---|---|
| Ollama 0.34 (production) | **1.7** | 7.7 | 2.6 |
| Ollama 0.40 | 1.5 | 7.8 | 1.8 |
| LM Studio, ROCm | does not load | 7.7 | 11.0 |
| `llama-server`, Vulkan | does not load | **30.9** | 5.5 |

The Ollama update was declined by its criterion (11 to 40% slower on two models, no disk cost).
`gpt-oss:20b` loaded only in Ollama: its model file declares an architecture the other servers' builds did not recognize.

**Follow-up, Q1: the switch did not switch anything.**

| Production server, ROCm | `gpt-oss`, 60K | runner log |
|---|---|---|
| flash attention `auto` | 32.2 | `enabling flash_attn since it is required for quantized V cache` |
| flash attention `on` | 32.9 | flash attention enabled |

With an 8-bit KV cache, the runner turns flash attention on by itself, because the quantized V cache requires it.
Both arms ran the same effective configuration.
The pre-registered criterion reads "neither hypothesis: the slowdown does not reproduce", but the honest reading is narrower: **the test could not separate the two explanations it was built for.**
The first round could not have shown this: it forced the setting on, so its log only says flash attention was enabled.
One short load with the production setting, before the plan was written, would have.
What the data does show: with flash attention on and the new driver, the primary model generated about 32 tokens/s at 60K, so neither the forced setting nor the driver is enough to produce the 1.7.

**Q2: Vulkan passed every condition.**

| `gpt-oss:20b`, same window | ROCm `auto` | Vulkan |
|---|---|---|
| short | 64.1 | **74.6** |
| ~17K prefill | 10.4 s | **7.9 s** |
| ~60K generation | 32.2 | **57.6** (1.8×, ranges separated) |
| tool calling | — | 5 of 6 |

The short reference gave 64.0 at the start of the window and 65.2 at the end, inside the expected 57–70.
Gemma also generated fast on Vulkan (59 tokens/s at 60K) but did not fit entirely in VRAM (96%), so it was not a candidate.

**Stability: the error was not specific to one backend.**
In 200 calls (half short, half ~17K), Vulkan returned 9 HTTP 500 errors (4.5%), failing the 1% criterion.
A control on ROCm, run right after and labeled exploratory, returned 10 (5.0%).
Over the ~17K prompts alone, those rates are 9 of 101 (8.9%) and 10 of 101 (9.9%).
All 19 errors hit ~17K prompts and all lasted 19.0 to 19.1 seconds.
Reading the runtime's source showed where: before generating anything, it asks its runner to tokenize the prompt (to decide whether to truncate it), and that local HTTP call was reset.
The runtime's client has no timeout, so the fixed 19 seconds came from somewhere else; the runner does not log tokenize calls, so its log could not tell whether the request arrived ([case 20](20-the-http-500-was-the-network-stack.md) followed it to the local network path).

**Exploratory: the slow cells followed GPU memory.**
The monitor logged dedicated and shared GPU memory every 5 seconds.
Fast cells used 0.2–0.3 GB of shared memory; the slow ones (Gemma at 8 tokens/s, Qwen and the Vulkan `llama-server` hitting the 300-second limit) used 0.6–1.3 GB.
Gemma and Qwen at 65K take about 14.8 GB of a 16 GB card, and the desktop and a browser held 1.5 GB more: the driver was serving part of the model from system RAM, while the runtime still reported the model as 100% on the GPU.
The primary model, at about 14 GB, stayed out of that zone.
The first round did not log shared memory, so this cannot be confirmed for the 1.7 retroactively.

**Predictions:** of eleven in the follow-up, 2 were confirmed (both about Vulkan), 5 refuted and 4 could not be tested.
The two most confident ones (75% and 65%) failed for the same reason: they assumed `auto` would turn flash attention off.

## What changed

- Nothing changed in production: there was no flash-attention fix to apply.
- Vulkan became the leading candidate for the primary model, but switching still required a repeat on another day, an agent-level test and the owner's decision. The agent-level test ran on 10–11 Dec and held the switch back ([case 12](12-rocm-vs-vulkan-depends.md)).
- The stability criterion was left waiting for the 500 error, which hit both backends at about the same rate that day.
- The 500 error got a signature (17K prompt, 19 seconds, failing in the tokenize call before generation) and its own plan.
- The next speed tests record shared GPU memory per cell and discard any cell that spills, and the cache-type comparison of the first round is treated as confounded by memory pressure.

## What it teaches

Before pre-registering a test that toggles a setting, load the model once with each value, read the runtime's log and confirm the setting actually reaches the engine.
Here one line of the runner's log (the quantized cache forces flash attention on) made the main question untestable, and two confident predictions failed for that reason alone.
The same habit catches the second trap: a runtime's "100% on the GPU" can coexist with the driver serving memory from system RAM, so "fits in VRAM" is a measurement of shared memory during the run, not a flag at load time.

## Limits

- One machine and one day for the follow-up; Vulkan's speed swung between days in October ([case 12](12-rocm-vs-vulkan-depends.md)), which is why a repeat is required.
- The memory explanation was found after the data; the cache-type and memory-placement test that would confirm it has not run.
- The owner used the computer (browser and video) during the window, by agreement; that is what pushed memory over the edge for the larger models, and the affected cells were not repeated.
- The server comparison at 60K for Gemma and Qwen (the repeat of the first round's best candidate) has no answer: it stopped on a clean-window guard and its cells spilled memory.
- One person wrote the plans, the predictions and the analysis.
- The owner read the 12 Portuguese answers from the first round (18 Dec): all 12 were legible and none switched language. Server and model names were visible, so the reading was not blind.

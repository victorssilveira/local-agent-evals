# 18 — The comparison's common setting was not production's: same runtime, same cache type, 32 tok/s in October and 1.7 in December

> **Draft, not for release yet.**
> The cause is being separated in a follow-up run (flash attention `auto` vs `on`, same day, same driver).
> Sections marked **TODO (after F1)** change with that result; the title may change too.

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (2–3 Dec); October 2026 baseline from [case 12](12-rocm-vs-vulkan-depends.md) |
| **Setup** | Windows 11, 16 GB AMD GPU (driver 26.11.2, Windows build 32.0.32029.2010), Ryzen 5 CPU, 32 GB RAM, models on an SSD. Five server configurations: Ollama 0.34.2 (production) and 0.40.19 on ROCm; LM Studio 0.4.29 with its ROCm and Vulkan runtimes (llama.cpp 2.84.0); `llama-server` b12931 on Vulkan (a ROCm build of the same release found no device and left the matrix). Context 65,536, 8-bit KV cache, flash attention forced on, one request at a time, text only. Models: `gpt-oss:20b`, Gemma 4 26B-A4B (4-bit QAT) and a dense 27B Qwen3 variant (4-bit), the same file in every server |
| **Sample** | Per cell: one cold call (discarded) and three warm calls at short, ~17K and ~60K prompt length; 200-call stability runs on finalists; one run per realistic agent scenario |
| **Confidence** | `medium` for the comparison between servers (pre-registered criteria, a reference measured at the start and the end of the window, three warm calls with tight ranges); `directional` for the cause of the slowdown (found after the data, not yet tested) |

## The question

Which local inference server gets the most out of this GPU for the three models the agent uses?
And is updating the runtime from 0.34 to 0.40 worth it, counting the disk space its model conversion might need?

## Context

Production runs Ollama 0.34.2 on ROCm.
In October, on the same runtime version and the same 8-bit KV cache, the primary model generated about 32 tokens/s with a 60K prompt ([case 12](12-rocm-vs-vulkan-depends.md)).
The agent's fixed prompt is about 17K tokens, and long sessions reach 60K.

## How it was tested

The plan was written and hashed before the first model call: two questions, five arms in order of increasing risk, criteria for "switch", "keep" and "update", and ten predictions with probabilities.
To compare servers on equal terms, the plan fixed one **common configuration** for every arm: context 65,536, 8-bit KV cache, flash attention on, everything on the GPU.
Every change to the harness after the first call was recorded as a hashed addendum (twelve in the end), and every analysis decided after seeing data is labeled exploratory.

Speed was measured client-side by streaming, the same way in every server: time to first token for prefill, and tokens after the first divided by the time after the first for generation.
Each call used a new prompt, so no server could reuse a cached prefix.
Reasoning was matched across servers (low for `gpt-oss`, off for the others), and each server's real command line was read back from its own process to confirm the KV type and flash attention.
The production model files were hashed before and after each stage.

## Result

**Speed with the common configuration (median of three warm calls, tokens/s):**

| Server | Model | Short | ~17K | ~60K |
|---|---|---|---|---|
| Ollama 0.34 (production) | `gpt-oss:20b` | 61.7 | 16.1 | **1.7** |
| Ollama 0.34 | Gemma 26B | 45.5 | 18.2 | 7.7 |
| Ollama 0.34 | Qwen 27B | 16.6 | 9.7 | 2.6 |
| Ollama 0.40 | `gpt-oss:20b` | 64.7 | 10.0 | 1.5 |
| LM Studio, ROCm | Gemma / Qwen | 49.9 / 25.0 | 18.4 / 18.7 | 7.7 / 11.0 |
| LM Studio, Vulkan | Gemma / Qwen | 35.3 / 11.3 | 31.8 / 10.6 | over the 300 s limit / 8.6 |
| `llama-server`, Vulkan | Gemma / Qwen | 36.1 / 9.2 | 34.0 / 7.7 | **30.9** / 5.5 |

The short-context reference (`gpt-oss`, production server) gave 61.8 at the start of the window and 61.6 at the end, inside the expected 57–70: the machine did not drift.

**The primary model dropped from 61.7 to 1.7 tokens/s between a short prompt and a 60K one.**
It was not heat: three calls with a 13% lower clock and a 93–96 °C hotspot gave 1.73, 1.73 and 1.74.
Switching the KV cache to 16-bit raised it to 12.2, still far from October's 32.

**Then the October number was compared with its setup.**
October used the same runtime version, the same backend, the same context and the same 8-bit KV cache.
Two things were different:

| | October | December |
|---|---|---|
| Flash attention | runtime default, `auto` (the production setting, then and now) | **forced `on`** by the plan's common configuration |
| GPU driver | 26.9.2 | 26.11.2 |

So the 1.7 tokens/s describes the common configuration of the comparison, and not necessarily the production server.
**TODO (after F1):** result of the same-day test with `auto` and `on`; which of the two explanations held.

**Other results that do not depend on that cause:**
- `gpt-oss:20b` loaded only in Ollama: its model file declares an architecture that this build of `llama-server` and LM Studio's runtime did not recognize.
- The Ollama update was not worth it: 0.40 converted nothing (disk cost about zero) but generated 11 to 40% slower on two of the three models, with the same tool-calling scores and the same HTTP 500 rate (3 in 200).
- With the same Vulkan engine, LM Studio read Gemma's 17K prompt in 94 s and `llama-server` in 20 s: the same library is not the same server.
- Stability: `llama-server` on Vulkan answered 200 of 200 calls without an error on two models; both Ollama versions returned 3 HTTP 500 errors in 200 on the primary model (and 2 in 200 on Gemma).
- With the prompt the agent really sends (a fixed ~17K prefix and a new question), only the first call paid the prefill (11 to 65 s); the next ones started answering in 0.3 to 2.8 s on every server.
- At temperature 0, answers with a single correct value matched across all servers; open answers diverged in wording within the first 0–95 characters and kept the same content. The groups followed the server, not the GPU backend.

**Predictions:** of the ten, 3 were confirmed, 4 refuted and 3 mixed.
The most confident refuted one was the October speed for the production server at 60K.

## What changed

- The runtime update was declined, by the pre-registered criterion.
- No server switch was made: the fastest candidate for two of the models still lacks a repeat on another day and a human reading of its Portuguese, which the plan required.
- A recommendation that came out of the data, moving production to a 16-bit KV cache, was **withdrawn** once the October comparison showed that production does not force flash attention. A follow-up plan was written, with criteria and predictions fixed before running, to test the cause first.
- **TODO (after F1):** the production setting that changed or did not, and whether the repeat ran against the real production configuration.

## What it teaches

A common configuration makes a comparison fair, and it also takes the comparison away from production.
Every arm here ran with the same forced setting, so the ranking between servers holds, but the baseline was no longer the system the decision is about.
Before a pre-registered comparison, diff its common configuration against production setting by setting, and either measure production as it really runs as an extra arm, or write down which settings differ and why.
And when a number contradicts a recorded one from the same version, compare the setups line by line before blaming the version, the hardware or the heat.

## Limits

- The cause of the slowdown is a hypothesis built after the data; the test that separates flash attention from the driver had not run when this was written.
- One machine, one driver build per period, these quantizations; flash attention and the driver changed together between October and December.
- Agent scenarios ran once each; 200-call stability runs cover only the finalists.
- The ROCm build of `llama-server` found no device, so ROCm was compared only through Ollama and LM Studio.
- One person wrote the plan, the predictions and the analysis; the human reading of the Portuguese answers is still pending.

---

<!--
Pitfall candidates for method/pitfalls.md (move before the PR; numbering continues after 100):

Environment validity:
- **The common configuration was not production's** | A comparison forced flash attention on in every arm; production used the default (`auto`), and the baseline arm ran 18x slower at 60K than production had in October. | Diff the common configuration against production; add production as it really runs as one more arm. | 18

Instrument validity:
- **GPU memory counters split the same allocation differently per backend** | Three successive "fits in VRAM" criteria failed: one engine reported the KV cache as dedicated memory, another as shared, and the adapter-wide counter moved with unrelated processes. | Use the runtime's own report where it exists (`size_vram`), otherwise the per-process sum of dedicated and shared memory, and read the KV buffer lines from a verbose log. | 16

Safety and operations (check overlap with 89, 91 and 96):
- **A subprocess timeout silently dropped a cell** | A stability run that takes about three hours on the dense model ran under a one-hour subprocess limit and was cut with no error in the summary. | Size the limit from the slowest cell and make the summary list cells that did not finish. | 18
- **An automatic restart after a safety stop** | A supervisor that relaunched the queue after a thermal stop was written before the owner agreed to it. | Ask for pre-approval of each automatic recovery, with its limit (here: wait 20 minutes, at most twice). | 18
-->

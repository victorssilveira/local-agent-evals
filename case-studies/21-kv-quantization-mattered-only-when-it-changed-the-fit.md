# 21 — Quantizing the KV cache only mattered when it changed what fit in GPU memory

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (5 Dec) |
| **Setup** | Windows 11, 16 GB AMD GPU, 32 GB RAM. Each model on its fastest path that the agent can use: Ollama 0.34.2 on Vulkan for `gpt-oss:20b`, Gemma 4 26B-A4B (4-bit QAT) and a dense 27B Qwen3 variant (3-bit); a standalone `llama-server` (b12931, Vulkan) for a 26B mixture-of-experts model with a hybrid attention design. KV cache in 16-bit, 8-bit and 4-bit; 16K, 32K and 64K tokens of context allocated (128K on the hybrid model and, on 8 Dec, on `gpt-oss:20b`) |
| **Sample** | 31 of 43 planned cells; per cell one cold call that calibrates the prompt size and one warm call at each of three cache fill levels; memory sampled every 10 s |
| **Confidence** | `medium`: pre-registered plan and predictions, consistent pattern across four models; one warm call per point |

## The question

Does a smaller KV cache type (8-bit or 4-bit instead of 16-bit) make generation faster, or does it only save memory?
And how much does each model slow down as the cache fills?

## Context

The KV cache grows with the context the runtime allocates, not with the prompt actually sent.
On this GPU the large models leave little room: model plus cache at 64K is close to the 16 GB.
What does not fit goes to shared system memory, which the GPU reads over the PCIe bus.

## How it was tested

For each model, cache type and allocated context, the server started fresh, the loaded model was photographed with an empty cache (GPU dedicated and shared memory, server RAM), and generation was measured with a short prompt and with the cache about 45% and 88% full.
The plan fixed the matrix, the stop conditions (free RAM under 2 GB or committed memory over 95%) and six predictions before the first call.

## Result

Generation in tokens/s with 64K allocated, short prompt / ~29K / ~58K in the cache:

| Model and path | 8-bit KV | 16-bit KV | 4-bit KV | Shared memory with 8-bit, cache full |
|---|---|---|---|---|
| `gpt-oss:20b`, Ollama Vulkan | 74 / 64 / 58 | 73 / 31 / 20 | 74 / 65 / (call failed) | 0.2 GB |
| Gemma 26B, Ollama Vulkan | 62 / 53 / 48 | 71 / 29 / over 300 s | 53 / 48 / 45 | ~1 GB |
| 26B hybrid MoE, `llama-server` | 52 / 45 / 41 | 51 / 25 / 17 | 52 / 46 / 42 (8 Dec) | 1.3 GB |
| Dense 27B, Ollama Vulkan | 9.6 / 7.1 / 5.7 | 7.7 / 4.3 / 2.9 | not run | 3.2 GB |

- At 16K and 32K, 16-bit was as fast as 8-bit or somewhat faster (for example Gemma at 32K: 68 / 59 / 58 in 8-bit and 79 / 68 / 65 in 16-bit).
- At 64K on 5 Dec, 16-bit spilled on every model, and generation with a full cache fell to between a third and a half of the 8-bit speed.
  For the primary model this did not reproduce on 8 Dec (see Limits).
- 4-bit never beat 8-bit where 8-bit already fit.
- With a short prompt the cache types were much closer (within about 25%): the large gap only shows as the cache fills.
- Allocating 128K on the hybrid model cut its speed in half already at ~58K in the cache: allocation alone costs memory.
- A follow-up on 8 Dec ran the hybrid model with a 4-bit cache: at 128K it generated 52 / 42 / 37 tokens/s (short / ~58K / ~114K), about 2.2 times the 17 of the 8-bit cache, while still spilling about 1.2 GB into system memory.
  So the effect tracks how much spills, not a clean fit/no-fit switch.
- 4-bit was not free: reading a ~57K prompt took 50 s against 41 s with the 8-bit cache, on the same model and context.
- The test stopped four times on its memory guard, each time on a cell that spilled several gigabytes into system memory.

Predictions: of six, one was confirmed, three refuted, one mixed and one not measured. The most confident refuted one assumed the primary model fit in all three cache types at 64K.

## What changed

- 8-bit KV stayed the cache type for production, now with a measured reason: at 64K it avoids the slowdown seen with 16-bit, and 4-bit brings no further gain.
- 16-bit KV at 64K was ruled out on this GPU (for the primary model, on the 5 Dec result that later did not reproduce), and 4-bit was not adopted (no gain where 8-bit fits).
- The same ladder showed that the Vulkan backend keeps Gemma usable at 64K (48 tokens/s with a full cache, against 8.9 on the ROCm production path the night before), which fed the backend decision in [case 12](12-rocm-vs-vulkan-depends.md).

## What it teaches

Choose the KV cache type by what fits at the context you actually allocate, and measure speed with the cache full, not empty: a short-prompt benchmark shows the cache types close together and hides the cliff.
"Quantizing the cache makes it faster" is true only when it moves you from spilling to fitting.

## Limits

- One warm call per point; the patterns are consistent across models, the individual numbers are not repeated.
- On Vulkan, the shared-memory counter does not map to slowdown as cleanly as on ROCm (Gemma showed ~1 GB at every size and stayed fast).
- Two runtime versions were involved for the models not in the production runtime; 128K was measured on two models only.
- The 4-bit cell of the primary model lost its full-cache call to a network fault unrelated to the cache ([case 20](20-the-http-500-was-the-network-stack.md)).
- The 16-bit cliff of the primary model did not reproduce on 8 Dec: with 128K allocated, 16-bit gave 55 / 45 / 37 tokens/s with little spill, where the 5 Dec ladder had 20 at ~58K with 64K allocated.
  The logs show one difference. On 5 Dec the runtime judged that everything fit, changed nothing, and about 1.2 GB went to shared memory with the cache full. On 8 Dec it judged that the model did not fit, kept part of it (about 3.5 GB) in system RAM by its own choice, and only about 0.3 GB went to shared memory.
  That suggests a planned offload can cost less than an unplanned spill, but it was not tested. Flash attention was enabled in both runs, so it does not explain the difference.
  The 16-bit spill is therefore solid for the other three models and an open question for this one.
- The 8 Dec numbers come from another day; compare them with the 5 Dec table as a direction, not to the decimal.

## Follow-up (12 Dec): did quantizing the cache make the model forget?

Speed was only half the question; the other half was whether a 4-bit or 8-bit cache loses facts in the middle of a long context.
The hybrid model was given a haystack filling 85% of the allocated context, with 12 questions planted in it: 8 literal facts at depths from 5% to 95%, 3 chained ones (a vault points to a room, the room to the color of its door), and 1 fact corrected later in the text, where only the correction counts.
Reasoning effort `low`, temperature 0, 1,024 output tokens per answer.

| Context | 16-bit | 8-bit | 4-bit |
|---|---|---|---|
| 8K (control) | 12 / 12 | — | — |
| 32K | 10 / 12 | 12 / 12 | 12 / 12 |
| 64K | 12 / 12 | 12 / 12 | 12 / 12 |
| 128K | 12 / 12 | 11 / 12 | 11 / 12 |

- **No miss was a wrong or stale fact.** All four were empty answers: the reasoning used the whole output budget (about 2,000–2,800 characters) before answering. None followed the cache type, and two were in a 16-bit cell ([pitfall 109](../method/pitfalls.md)).
- **The corrected fact was always given in its corrected form** whenever the model answered.
- **256K was not run.** The speed ladder on the same day put generation under 35 tokens/s above about half of a 256K context with a 4-bit cache (and below that from the start with 8-bit), outside the speed the agent needs, so recall there would not change the decision.
- Prompt reading at 128K ran at 138–150 tokens/s in this test against about 460 in the speed ladder for the same configuration, with more of the cache spilled into system memory (1.1–1.2 GB against 0.45). The cause was not isolated.

- **The four empty answers were retried** with 4,096 and then 8,192 output tokens. Three came back correct using 124 to 385 tokens, less than the original cap: the same question at temperature 0 sometimes reasons at length and sometimes answers at once. The fourth never answered and filled the context.

Within the range where the model is fast enough to use, quantizing the cache did not cost recall; the open problem is a reasoning run-away that a larger output budget does not reliably fix.

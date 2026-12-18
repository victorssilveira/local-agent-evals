# 12 — ROCm vs Vulkan: it depends on the model and the context, and Vulkan's speed swung sixfold between days

| | |
|---|---|
| **Track** | Inference |
| **When** | October 2026 (19–22 Oct); a 2×2 re-test on 8 Nov 2026 |
| **Setup** | Ollama 0.34.2 on a 16 GB AMD GPU (driver 26.9.2, Windows build 32.0.32015.2008, in October; the 8 November re-test ran on build 32.0.32015.7029, whose marketing version was not recorded): ROCm backend vs a second instance of the same binary forced to Vulkan, context 65,536, 8-bit KV cache; `gpt-oss:20b` and Gemma 4 26B-A4B (4-bit); then, on a 4 GB NVIDIA server, CUDA vs Vulkan with a small Gemma 4 E4B |
| **Sample** | Two or three repeats per speed measurement; one run per realistic agent scenario |
| **Confidence** | `medium` for the model and context dependence (same session, repeated); `directional` for the agent scenarios (one run); the day-to-day swing is an observation without a cause |

## The question

Ollama can use Vulkan instead of ROCm or CUDA.
Is Vulkan faster for the models that matter, in the conditions the agent actually runs in: a fixed prompt of about 17K tokens, context up to 60K?

## Context

Days earlier, a report had measured only about 32 tokens/s at 60K context for the primary model, below the 35 tokens/s requirement, and had attributed it to the card and to the backend in general.
Its conclusion about Vulkan had not been tested on the same engine and with the full agent.

## How it was tested

The same binary and the same models, one instance per backend, with the backend forced in the process environment only; the startup log confirmed which library was in use.
Speed was measured for generation and for prompt processing (prefill) at short and at 60K contexts.
Then a coding agent from another machine ran six realistic tasks (pull a branch, reorganize folders, update a handoff, fix a bind address and port, and similar), with success checked on disk state, and a five-task suite with unit tests.

## Result

**For `gpt-oss:20b`, Vulkan was better by a lot, and the 32 tokens/s was the ROCm runner, not the card.**

| Model | Measure | ROCm | Vulkan |
|---|---|---|---|
| `gpt-oss:20b` | Generation, short context | 63–64 tok/s | **74 tok/s** (+16%) |
| `gpt-oss:20b` | Generation at 60K | 31.6 tok/s | **56.4 tok/s** (+78%) |
| `gpt-oss:20b` | Prefill at 60K | 1,150 tok/s | 1,312–1,360 tok/s (+15%) |
| Gemma 26B | Generation, short context | 48–50 tok/s | **64 tok/s** (+30%) |
| Gemma 26B | Generation at 60K | 33 tok/s | 41–42 tok/s (+26%) |
| Gemma 26B | **Prefill at 60K** | **815 tok/s** (about 78 s per prompt) | **105 tok/s** (about 570 s per prompt) |
| Gemma 26B | Share of the model on the GPU | 93% | 88% |

**For the 26B model, Vulkan generated faster and read the prompt eight times slower.**
With the agent's fixed prompt of about 17K tokens, that is about 160 s of reading per call against about 21 s: unusable.
The probable cause is the 12% of the model left out of the GPU; it was not investigated.

On the **small server GPU** with the small Gemma, the sign changed again: CUDA was slightly better for short prompts (31.8 vs 30.1 tok/s generation, prefill 470 vs 320), and Vulkan better with about 24K tokens (generation 20.1 vs about 17, prefill about 165 vs 110).
In the realistic coding-agent runs, answers did not change between engines for the large models (the same 5 of 6 and 5 of 5), while on the small server GPU the agent scored 5 of 5 on Vulkan and 4 of 5 on CUDA.

## The day-to-day swing

The same primary model under Vulkan, short context, measured:

| Date | Vulkan | ROCm | Notes |
|---|---|---|---|
| 4 October (cited again on 7 October) | about 36 tok/s | 63 (7 October) | same Ollama version; a server started from a shell with the Vulkan device forced through environment variables; a load test with two workers at 16K context for 45 minutes |
| 21 October | **74 tok/s** | 63–64 | a second instance with the Vulkan library forced; one request at a time; driver updated on 19 October |
| 22 October | **12 tok/s** (8.6 at 60K) | not re-measured | Vulkan made the default of the machine; same Ollama version and, per the logs, the same configuration |

ROCm gave 63–65 tok/s on every day it was measured (it was not re-measured on 22 October).
Vulkan went from 36 to 74 to 12.
During the slow measurement on 22 October the GPU ran with a lower memory clock (1,907 against 2,485 MHz), lower core power (47 against 75 W) and a slower fan (670–740 against 1,100–1,400 RPM).
The log confirmed the model was 100% on the Vulkan device.
The cause was **not found**: a power or fan setting changed in the vendor's control panel between days, or another use of the GPU during the measurement, are hypotheses nobody tested.
What the data does support: on this machine, the Vulkan numbers of any single day cannot be assumed on another, while the ROCm numbers held on the days they were measured.

**A 2×2 on 8 November tested the "it was the method" explanation: on the same day both methods gave about the same speed (about 74 tok/s on Vulkan), so the method did not reproduce the difference.**
The same day, back to back, both methods (the 4 October load test and the 21 October single-request run) under both backends, three visits per cell, the backend confirmed in each server log:

| | ROCm | Vulkan |
|---|---|---|
| 4 October method (16K context, two clients) | 64.7 tok/s | **73.8 tok/s** |
| 21 October method (65K context, one request) | 63.3 tok/s | **73.7 tok/s** |

The spread between visits was under 1.5% in every cell.
The 36 tok/s of 4 October did not come back with the method that produced it.
What this does not separate: the driver (it was updated between 4 and 21 October, and the 8 November re-test ran on a newer build than the October measurements), the length of the load (45 minutes then, about a minute per cell now) and the temperature (the hotspot peaked at 94 °C, one degree under the abort limit).
So "the machine's state" remains the explanation by elimination, not an identified cause.

## What changed

- The earlier conclusion about Vulkan was marked **superseded**, in a new record rather than by editing the old one.
- On the day of the comparison, Vulkan was the best path for the primary model and the 26B model stayed on ROCm. The next day, making Vulkan the default on that machine did not hold up (see "The day-to-day swing" above), and the default went back to ROCm.
- Changing the engine that serves the always-on agent was left as an explicit decision of the owner, not applied by the test.
  On the server it was later applied, with a backup and a revert path.
- A first call at 60K after warmup returned HTTP 500 on both engines; recorded as an open item, not attributed to either.

## What it teaches

A setting that is "faster" is faster for a model, for a prompt length, on a given day and driver.
Report per model and per length.
Write down which build and engine produced a number, because a conclusion from a few days earlier did not hold for the engine actually in use.
And when a result contradicts a recorded limit (here, "the card cannot reach 35 tokens/s"), re-measure before accepting either.

## Limits

- Specific to these two driver builds, this Ollama version and these quantizations; none of them was varied on purpose, so none was isolated.
- The day-to-day swing above was observed, not isolated: the driver, the way Vulkan was forced, the workload and the GPU's power state all differed between the measurements, and no test varied one of them while holding the others.
- Agent scenarios are one run each: the 4-of-5 vs 5-of-5 difference on the server is a direction.
- The reason the 26B model prefill collapses under Vulkan was not isolated.
- In October, temperatures were measured in other sessions; the 8 November 2×2 logged the hotspot (94 °C peak) but did not vary it.

## Update (December 2026)

A cache-size ladder on 5 Dec, on the production runtime version with the Vulkan backend forced only in the test process, closed the question this case left open for long contexts ([case 21](21-kv-quantization-mattered-only-when-it-changed-the-fit.md)).
With an 8-bit KV cache and 64K allocated, the primary model generated 74 / 64 / 58 tokens/s (short prompt / ~29K / ~58K in the cache) and the 26B model 62 / 53 / 48; on ROCm the night before, the 26B model gave 8.9 tokens/s at 60K.
On the agent's own path, a first reading was that the Vulkan backend failed less often with HTTP 500 (3 in 100 against 7 in 40 on ROCm), but those were measured on different days.
A same-day control on 4 Dec showed a tie (9 of 101 on Vulkan, 10 of 101 on ROCm; see [case 20](20-the-http-500-was-the-network-stack.md)), so that reading was withdrawn.
The production runtime still runs on ROCm: the switch was left to the owner as a recorded decision, with a few days of real use before it.

### Agent behavior on both backends (10–11 Dec)

A pre-registered behavior window ran `gpt-oss:20b` on the same runtime version with Vulkan and with ROCm, on the agent-limits suite, the coding bench and the decision bench.
Speed did not decide it; behavior did, and it went the other way from the throughput numbers above:
- On the agent-limits suite, the Vulkan arm hit HTTP 500 in 9, 10 and 13 of 24 tasks in its three rounds (10 Dec), against 1 and 5 in the two ROCm rounds (11 Dec; the second ran with video playing on the PC), and took 23–28 minutes per round against 15 and 17.
  Per chat-completion request in the server's log, 141 of 311 failed on Vulkan (45%) against 9 of 82 (11%) and 17 of 87 (20%) on ROCm.
  The two backends ran on different days, so backend and day are confounded; [case 20](20-the-http-500-was-the-network-stack.md) found no detectable difference on a single day.
- On the coding bench, the Vulkan arm looped on one shell challenge for the full 30-minute budget in both rounds at temperature 0 (47 of 52 checks in 32 minutes), while ROCm solved it in 14 seconds (51 of 52 in 3 minutes).
- On the decision bench the two tied (precision 0.919 on the destructive-command gate).

By the criterion fixed before the run (Vulkan must not lose on any axis), the switch was not proposed without a confirmation round.

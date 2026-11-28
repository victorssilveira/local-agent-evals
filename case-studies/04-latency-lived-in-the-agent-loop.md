# 04 — Voice latency lived in the agent loop, not in the model

| | |
|---|---|
| **Track** | Inference / Agent |
| **When** | September 2026 |
| **Setup** | Voice assistant routing to Hermes Agent in one-shot mode; `gpt-oss:20b` fully in VRAM (12.8 GB, no spill) on the 16 GB AMD GPU, warm; always-on laptop running the agent |
| **Sample** | Single runs of each phase, a few repeats of the end-to-end call; one timeline sampled during one 11-second call |
| **Confidence** | `medium` — the controlling measurements were repeated and one of them was a deliberate control; the decomposition of the missing seconds is `directional` |

## The question

Voice commands that fall through to the language model took 6–9 s.
The assumption was that the fallback path was slow because it ran on the small fallback model, and that a faster model or a better GPU would fix it.

## Context

The voice path has two layers.
A first layer maps common requests (lights, timers, simple questions) to fixed intents and answers in milliseconds.
Anything else goes to the agent, called as a command-line one-shot.
The question was where the seconds of the second layer go.

## How it was tested

1. A first measurement of "how much does starting the CLI cost" using the `--version` flag.
2. A **control** to check the conclusion of the first measurement (disable the work it blamed and see if the real path changed).
3. A breakdown of the real one-shot path into phases: process start, first connection to the model server, model response with the real system prompt.
4. A timeline of open connections to the model server during a call, sampled every iteration, to see *when* the agent first talks to the model.
5. The decisive test: three prompts with answers of very different length.

## Result

**The first measurement was wrong.**
`--version` reported 10.6 s against 0.6 s for the model, which read as "98% of the time is the CLI starting".
But `--version` is a special case: it **waits** for an update check (several `git` subprocesses, about 10 s of the 10.7 s in the profiler).
On the real one-shot path the same check runs in a background thread and blocks nothing.
The control confirmed it: killing the network step of that check did **not** change the one-shot time (8.45 / 8.04 / 7.33 s).

The honest breakdown of the real path:

| Phase | Time |
|---|---|
| Imports and argument parsing | ~0.45 s |
| Start until the connection to the model server opens | ~1.55 s |
| Model answering with the real system prompt (1,355 tokens, warm) | ~0.62 s |
| **End to end** | **6–9 s** |

About 2.2 s explained, 4–7 s not — and with a spread of 5.7–9.0 s in the same configuration, so not a fixed startup cost.

The connection timeline showed three things:

1. The first request to the model came only **about 3.1 s** in.
2. Three connections opened in a burst, and an independent count found **two separate rounds** with the model for a trivial question.
3. About **8 s** passed after the last connection opened, with the model itself needing 0.6 s.

The test that closes the case:

| Prompt | Answer length | Time |
|---|---|---|
| `ok` | 31 chars | 13.8 s |
| "Reply only: ok" | **2 chars** | **9.7 s** |
| "Explain in 3 sentences what Docker is" | **383 chars** | **11.0 s** |

An answer 190 times longer costs about the same.
If generation were the bottleneck, the third row would be far worse than the second.
**The cost is fixed per call, not proportional to the model's work.**
It sits in the agent loop — several rounds, context assembly, tools — not in inference.

The model server itself was healthy: six consecutive calls took 0.46–0.79 s with no load time.
One isolated 9.6 s reading never reproduced and was attributed to momentary GPU contention.

## What changed

- The idea of speeding up the voice path with a smaller or faster model or a bigger GPU was dropped, **by measurement**: with the primary model fully in VRAM the end-to-end time barely moved from the fallback's.
- The difference that matters in daily use is **intent (milliseconds) vs. agent (6–9 s)**.
  That strengthened an earlier decision to turn a lookup into a fixed intent instead of a tool the agent must call.
- One cheap gain surfaced on the way: the system prompt of the voice profile cost 1.45 s of prompt processing on the first call and 0.02 s afterwards (prefix cache), so keeping the model warm saves about 1.4 s per new conversation.

## What it teaches

Measuring the path that looks like yours is not measuring yours.
`--version` and the one-shot mode share a binary and almost no behavior, and the wrong number was convincing because it was big and round.
Two habits caught it: a control that disables the suspected cause, and a test whose result is independent of the thing you are guessing about — here, answers of very different length.
If cost does not move with output, stop optimizing the model.

## Limits

- Single machine, single voice profile, a handful of repeats per phase.
- The 4–7 s that remained unexplained after the breakdown were located (the agent loop) but not decomposed further: the burst of connections and the two rounds are observed, their cause is not.
- The agent ran on a low-power always-on laptop, so the fixed cost was measured there; on faster hardware it may shrink.
- Measured with one agent version; the agent's one-shot path may have changed since.

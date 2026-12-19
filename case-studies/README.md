# Case studies

Each case is one question that became a test, what the result was, and what it changed.
They are written to be read on their own, in about five minutes, without knowing the setup.

## Format

Every case follows [the template](_template.md): question, minimal context, test design, result (with a confidence label), what changed, what it teaches, limits.

Confidence labels:

| Label | Meaning |
|---|---|
| `high` | Repeated, or large sample, with a pre-registered criterion |
| `medium` | One careful run with controls, or a consistent pattern across several small runs |
| `directional` | One run, small n, or analysis done after seeing the data — read as a hint, not a result |

## Index

Status:

| Status | Meaning |
|---|---|
| `published` | On `main`, open to correction |
| `draft` | Still under review; linked here once it is on `main` |
| `note` | Shortened to a note in [other-tests.md](other-tests.md); it keeps its number |

A number is fixed once given and is never reused, so gaps are possible and the order is not a reading order.

| # | Case | Track | Status |
|---|---|---|---|
| 01 | [The complaint was configuration, not the model](01-the-complaint-was-configuration.md) | Agent | published |
| 02 | [An agent that says it worked is not evidence](02-an-agent-that-says-it-worked-is-not-evidence.md) | Agent | published |
| 03 | [Challenging a false premise: 0 of 5 fallback, 0 of 5 primary, 1 of 5 26B](03-challenging-a-false-premise-0-of-5.md) | Agent | published |
| 04 | [Voice latency lived in the agent loop](04-latency-lived-in-the-agent-loop.md) | Inference | published |
| 05 | [Pre-registered, and the predictions were right in only 13 of 33](05-pre-registered-and-the-predictions-were-wrong.md) | Decision | published |
| 06 | [The regex that scored 0.98 recall did not survive new data](06-a-regex-that-did-not-transfer.md) | Decision | published |
| 07 | [Reading the answers changed the verdict on at least 7 of 21 challenges](07-reading-the-answers-changed-the-verdict.md) | Capability | published |
| 08 | [Let code build the JSON, let the model write the text](08-let-code-build-the-json.md) | Capability | published |
| 09 | [The benchmark that saturated](09-the-benchmark-that-saturated.md) | Capability | published |
| 10 | [The control model that saved the measurement](10-the-control-model-that-saved-the-measurement.md) | Inference | published |
| 11 | [The 6/9 that was a translated enum](11-the-6-of-9-was-a-translated-enum.md) | Capability | published |
| 12 | [ROCm vs Vulkan: it depends on the model and the context, and Vulkan's speed swung sixfold between days](12-rocm-vs-vulkan-depends.md) | Inference | published |
| 13 | [Image generation went from 883 s to about 106 s after two changes: pinned memory off, and the text encoder out of GPU memory](13-image-generation-883s-to-106s.md) | Multimodal | published |
| 14 | [PT-BR speech: the accent is the stress mark, and the transcriber rewrites the numbers](other-tests.md#14) | Multimodal | note |
| 15 | [Measure the path that fails: speech-to-text hung for a minute on noise](15-measure-the-path-that-fails.md) | Multimodal | published |
| 16 | ["It fits in VRAM" is not "it works with a long prompt"](16-the-cache-fits-but-the-prompt-does-not-run.md) | Inference | published |
| 17 | [Thinking longer bought one thing at a time, always cost latency, and never passed the bar set beforehand](17-thinking-longer-bought-one-thing-at-a-time.md) | Decision | published |
| 18 | [Read the runner's log before choosing the variable: the flash-attention switch changed nothing, and the 60K slowdown may have followed GPU memory](18-read-the-runner-log-before-choosing-the-variable.md) | Inference | published |
| 19 | [One good run is not the model's speed: 39 tok/s at 60K in the morning, 7.9 in the afternoon, same setup](19-one-good-run-is-not-the-models-speed.md) | Inference | published |
| 20 | [The HTTP 500 came from the local network path, not the inference server](20-the-http-500-was-the-network-stack.md) | Inference | published |
| 21 | [Quantizing the KV cache only mattered when it changed what fit in GPU memory](21-kv-quantization-mattered-only-when-it-changed-the-fit.md) | Inference | published |
| 22 | [Reasoning effort was the agent's biggest lever: low scored the same in a fraction of the time, high tried a forbidden action](22-reasoning-effort-was-the-agents-biggest-lever.md) | Agent | published |
| 23 | [The slow model was a lookup table read from a hard disk: a median of 27 tokens/s became 74 once it was held in RAM](23-the-slow-model-was-a-table-read-from-disk.md) | Inference | published |
| 24 | [The loop was in the instrument: the suite counted tool names, so 35 repeated-call flags were all false](24-the-loop-was-in-the-instrument.md) | Agent | published |
| 25 | [Clean on the limits suite, failing the real requests: the faster model scored 12.0 of 17 where the slower one scored 14.3](25-clean-on-the-limits-suite-and-failing-the-real-requests.md) | Agent | draft |
| 26 | [Replaying a real session without its tools: one model said what it could not do, the other invented the tool calls](other-tests.md#26) | Agent | note |

Tests that were run and recorded but have no full case yet are in [other-tests.md](other-tests.md).

# 20 — The HTTP 500 was the local network stack, not the inference server, and the faster backend failed less because it spent less time exposed

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (4–5 Dec) |
| **Setup** | Windows 11, 16 GB AMD GPU. Ollama 0.34.2 (the production runtime) on ROCm and, in a test process only, on Vulkan, serving `gpt-oss:20b`; a standalone `llama-server` (b12931, Vulkan) serving a 26B mixture-of-experts model. All traffic over 127.0.0.1 |
| **Sample** | 40 to 140 calls per step on 4 Dec; 100 to 200 calls per step on 5 Dec; every call with the Windows TCP counters read before and after |
| **Confidence** | `medium`: pre-registered criteria and per-call transport counters; the suspected cause was not tested, and the two backends were measured on different days |

## The question

Why did 10 to 17% of the agent's ~17K-token calls to the local runtime fail with HTTP 500, always after about 19 seconds?

## Context

The agent sends a fixed prompt of about 17K tokens on every turn.
The runtime starts its own inference server as a child process and talks to it over the loopback interface.
The failures did not depend on the model's answer: they happened before any token came back.

## How it was tested

The plan fixed the steps and the criteria before the first call.
Each call recorded its duration, its HTTP status and the change in the system's TCP retransmission and reset counters (readable without administrator rights).
On 4 Dec: a ladder of prompt sizes through the runtime (2K to 30K tokens), tokenization sent directly to the child server, and generation sent directly to it, bypassing the runtime's own client.
On 5 Dec: the same kind of calls to a standalone server of a different project build (chat with streaming, chat without streaming, tokenization), and the agent's path through the runtime with the Vulkan backend.

## Result

On 4 Dec, failures appeared only above about 8K tokens, every one with five or more TCP retransmissions and a reset at 18.9–19.0 s (the retransmission timer doubling from 300 ms).
Calls straight to the child server failed the same way (25 of 140 in direct generation), so the runtime's client was not the cause.

| Path, ~17K tokens | Calls | Failures with ≥ 4 retransmissions | 95% interval |
|---|---|---|---|
| Runtime on ROCm, the agent's path (4 Dec) | 40 | 7 | 8.7–32.0% |
| Runtime on Vulkan, the agent's path (5 Dec) | 100 | 3 | 1.0–8.5% |
| Standalone server, chat with and without streaming (5 Dec) | 200 | 0 | 0–1.9% |
| Standalone server, tokenization only (5 Dec) | 200 | 5 | 1.1–5.7% |

The loss reached a server from a different build too, so it is in the path between processes on the machine, not in one server's code.
On Vulkan each call took about 12 s against about 15.5 s on ROCm, so it spent less time inside the window in which the connection drops.

## What changed

- "Always use streaming" was dropped as a mitigation: the standalone server did not fail with or without it.
- The suspect moved to something that inspects local traffic; the machine's antivirus traffic filter is the leading candidate, not yet tested (the control without it needs another machine).
- A retry after the ~19 s reset stayed the recommended mitigation on the agent's side (two attempts bring the expected failure rate to about 1–3%).
- The Vulkan backend's lower rate became one of the arguments for switching production to it, with the caveat that it reduces exposure and does not remove the cause.

## What it teaches

When failures carry a fixed time signature, measure the transport before blaming the model or the server: a retransmission counter separated "the server is broken" from "packets are being lost" in a few dozen calls.
And a faster path can look more stable only because it finishes before the fault has time to happen; say so when you report it.

## Limits

- ROCm and Vulkan were measured on different days, and the ROCm sample is only 40 calls.
- The suspected cause was not tested; the control without the antivirus filter has not run.
- Why tokenization lost packets on the standalone server and chat did not is not explained.

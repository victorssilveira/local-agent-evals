# 20 — The HTTP 500 came from the local network path, not the inference server

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (4–5 Dec; agent runs 10–11 Dec) |
| **Setup** | Windows 11, 16 GB AMD GPU. Ollama 0.34.2 (the production runtime) on ROCm and, in a test process only, on Vulkan, serving `gpt-oss:20b`; a standalone `llama-server` (b12931, Vulkan) serving a 26B mixture-of-experts model. All 4–5 Dec traffic over 127.0.0.1; in the 10–11 Dec runs the agent called the runtime from another machine |
| **Sample** | 40 to 140 calls per step on 4 Dec; 100 to 200 calls per step on 5 Dec; the Windows TCP counters read before and after every call, except in the two 4 Dec same-day stability runs (about 200 calls each), which recorded only duration and status |
| **Confidence** | `medium` for "the loss is in the local path" (pre-registered criteria and per-call transport counters); an effect of the backend on the failure rate is **not established**; the suspected cause was not tested |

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

**Same-day comparison of the backends (4 Dec, no TCP counters).**
The same afternoon, the stability runs of `gpt-oss:20b` on the production runtime ran Vulkan first and ROCm right after.

| Calls | Vulkan | ROCm |
|---|---|---|
| ~17K prompts | 9 of 101 failed (8.9%, 95% interval 4.8–16.1) | 10 of 101 failed (9.9%, 5.5–17.3) |
| Short prompts | 0 of 100 | 0 of 100 |

Fisher's exact test on the ~17K calls gives p = 1.0.
All 19 failures lasted 19.0–19.1 s, the same duration signature as above, but these runs did not record the TCP counters.
The median successful ~17K call took 11.7 s on Vulkan and 15.2 s on ROCm.

The first reading of the retransmission table was that Vulkan failed less because it spent less time inside the window in which the connection drops.
The same-day control does not support it: the faster backend failed as often.
The Vulkan rate also ranged from 3% (5 Dec) to 9% (4 Dec) between days; with these samples that could be chance (p = 0.13), but it shows how far a different-day comparison can move without any change of backend.
An effect of the backend on the failure rate is **not established**.
That does not show the backends are equal: the samples are small.

The agent-limits runs of 10–11 Dec ([case 12](12-rocm-vs-vulkan-depends.md)) showed far more failures on Vulkan: tasks with an HTTP 500 were 9, 10 and 13 of 24 in three rounds, against 1 and 5 in two ROCm rounds.
Per chat-completion request in the server's log, 141 of 311 failed on Vulkan (45%) against 9 of 82 (11%) and 17 of 87 (20%) on ROCm.
Practically all lasted about 19–20 s.
The backends ran on different days (the second ROCm round with video playing on the PC), so backend and day are confounded.
A standalone server answering non-streaming chat took about 28.6 s per call and had no failures in 100: longer calls, no failures.

## What changed

- "Always use streaming" was dropped as a mitigation: the standalone server did not fail with or without it.
- The suspect moved to something that inspects local traffic; the machine's antivirus traffic filter is the leading candidate, not yet tested (the control without it needs another machine).
- A retry after the ~19 s reset stayed the recommended mitigation on the agent's side. The agent's transcripts show it already retries a failed call, up to 3 attempts.
- The earlier estimate that two attempts bring the failure rate to about 1–3% assumed independent failures at 10–17% per attempt. It would not hold at the 45% per request seen on 10 Dec, and independence was not tested.
- The Vulkan backend's lower rate had been used as an argument for switching production to it. That argument was withdrawn: the same-day control does not show a lower rate.

## What it teaches

When failures carry a fixed time signature, measure the transport before blaming the model or the server: a retransmission counter separated "the server is broken" from "packets are being lost" in a few dozen calls.
And before explaining a difference between two arms measured on different days, look for a same-day control.
Here one existed, and it contradicted the explanation that had already been written down.

## Limits

- The first ROCm and Vulkan numbers (the table) were measured on different days, and the ROCm sample is only 40 calls. The same-day comparison is 101 calls per arm, without TCP counters, so it ties on duration signature only.
- The 10–11 Dec agent runs also had the backends on different days, so they cannot separate backend from day.
- The suspected cause was not tested; the control without the antivirus filter has not run.
- Why tokenization lost packets on the standalone server and chat did not is not explained.

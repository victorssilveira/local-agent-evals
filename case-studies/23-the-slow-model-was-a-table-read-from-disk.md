# 23 — The slow model was a lookup table read from a hard disk: 19–61 tokens/s became 73–84 once it was held in RAM

| | |
|---|---|
| **Track** | Inference |
| **When** | December 2026 (12 Dec) |
| **Setup** | Windows 11, 16 GB AMD GPU, 32 GB RAM. A 35B-A3B Qwen model at 2.6 bits (23.4 GB in two files, kept on a hard disk for lack of SSD space) on a standalone `llama-server` (b13132, Vulkan), 64K context, 8-bit KV cache, reasoning effort `low`, serving the home agent on another machine |
| **Sample** | Two agent-limits rounds and part of a third with the table read from disk (about 35 tasks, a few hundred calls); the first calls of the run with the table in RAM. Speeds read from the server's own per-request timing lines |
| **Confidence** | `medium` for the cause (load log plus a before/after with nothing else changed); `directional` for the exact after-speed (first calls of one run) |

## The question

Why was the model that had been the fastest in [case 22](22-reasoning-effort-was-the-agents-biggest-lever.md) now too slow to finish an agent suite inside its time limit?

## Context

The agent-limits suite gives each round 60 minutes.
Two days earlier the same model had generated at 75–80 tokens/s.
This time each round ran out of time with 13 and 21 of 24 tasks done, generation logged at 19–61 tokens/s, and prompt reading as slow as 22–58 tokens/s on new text, while text already seen was read at over 1,100 tokens/s.
In one test the GPU sat at about 1 W and the CPU was idle: the server was waiting on something.

## How it was tested

The first diagnosis was wrong.
The model is a mixture of experts and is larger than the GPU, so the obvious reading was "the automatic fit put expert weights on the CPU, memory-mapped from the hard disk, and the OS keeps re-reading them".
Two new loading modes were added to the benchmark on that assumption (force every layer onto the GPU; disable memory mapping).

The load log said something else:

- all 42 layers were on the GPU (10.5 GB in the GPU buffer);
- the 11 GB left on the CPU side was one tensor, `per_layer_token_embd`, a per-layer embedding table indexed by token;
- that build reads tensors of this kind on demand, row by row, straight from the file (`--lazy-mode auto`: on for tensors above 4 GiB).

So every token the model had not seen before cost random reads on a hard disk.
That explains both numbers: new text was slow to read and repeated text was fast, and generation slowed whenever it produced tokens outside the cached rows.

The fix was to keep the table resident: `--load-mode none --lazy-mode off`.
The `--no-mmap` flag used for the same purpose on an older build is rejected by this one ("invalid argument"), which cost one failed start.

## Result

| | Generation | Prompt reading (3.6K–19.6K tokens) |
|---|---|---|
| Table read lazily from the hard disk | 19–61 tokens/s | 22–58 tokens/s on new text |
| Table held in RAM | **73–84 tokens/s** | **1,240–1,500 tokens/s** |

A 19.6K-token prompt, the size of the agent's fixed context, went from minutes to 13 s.

The price is memory: 11 GB more of system RAM.
The first attempt to load it was stopped by the run's own memory guard at 97% of the Windows commit limit with 14 GB of RAM still free; the page file was set to grow, and the guard was measuring against its current size, not the size it could reach.
With the page file's initial size raised from 8 to 16 GB, the load peaked at 81%.

## What changed

- The model is served with the table resident; the earlier rounds of the day were kept, labeled as the "table on disk" scenario, and used only for behavior, not speed.
- A model that had been written off as "no use in this setup" went back into the comparison, now as the faster of the two candidates.
- Every model load now records the buffer sizes from the load log, so "what is on the CPU" is read, not guessed.

## What it teaches

When a model is slow, read the load log before choosing the variable, again (the lesson of [case 18](18-read-the-runner-log-before-choosing-the-variable.md)).
"Part of the model is on the CPU" can mean very different things: here it was not compute at all but a lookup table, and the bottleneck was the disk it was read from.
A symptom worth recognizing: prompt reading that is slow on new text and fast on repeated text points at something cached per token, not at the GPU.

## Limits

- The after-speed comes from the first calls of one run at 64K; the context sweep for the same configuration was still pending when this was written.
- The hard disk is specific to this machine; on an SSD the lazy read would cost much less, and the trade-off between RAM and speed would need its own measurement.
- The behavior of `--lazy-mode` and `--load-mode` is from one build of the inference server and may change.

# 13 — Image generation went from 883 s to about 106 s after two changes: pinned memory off, and the text encoder out of GPU memory

| | |
|---|---|
| **Track** | Multimodal |
| **When** | October 2026 |
| **Setup** | Qwen-Image 2.1, DiT in `Q8_0` GGUF (about 14 GB on disk, a bf16 variant tested at 14.2 GB), run in ComfyUI with a GGUF node on Windows; 16 GB AMD GPU (RX 9060 XT) and ROCm; 1024×1024, 25 steps |
| **Sample** | About 18 scenarios, mostly one run each; the winning setup repeated three times |
| **Confidence** | `medium` — one criterion for all hypotheses (at least 20% improvement), though some hypotheses were added along the way; the final setup was repeated but on one machine |

## The question

The first image came out correct after **883 seconds**: about 2.5 minutes loading and about 12 minutes sampling.
The goal was under 3 minutes per image.
What was the bottleneck?

## Context

The obvious suspects were VRAM and the text encoder.
The step time had a saw-tooth pattern: the first step took 76 to 163 s and later steps about 32 s.

## How it was tested

Twelve hypotheses were written down, under one criterion: an improvement of at least 20% on median step time to count as an effect.
The first ones came before the runs; pinned memory was tested on its own only after the first round, when the obvious suspects had been tried.
The tests changed one variable at a time: where the key-value cache lives, the text encoder on CPU or GPU, a smaller resolution as a diagnostic, how much VRAM to reserve for the OS, asynchronous offload, an INT8 attention kernel, bf16 instead of `Q8_0`, and disabling pinned memory.
Each run recorded first-step time, median step time, GPU compute, shared memory used and load time.

## Result

| What was changed | Median step | Verdict |
|---|---|---|
| Baseline (`Q8_0`, cache in RAM) | 31.9 s | — |
| Cache on GPU, or none | 32.2 s / 27.7 s | Not the bottleneck (−13% at best) |
| Text encoder on CPU | 2.4 s | Step −92%, but load rises to 751 s |
| Reserve VRAM for the OS | 32.8 s | No effect |
| Asynchronous offload off | 8.4 s* | No difference |
| INT8 attention | 7.8 s* | −5%, below the criterion |
| bf16 instead of `Q8_0` | 2.1 s* | −12%, leaves 1.9 GB VRAM free instead of 7.1 GB; stay with `Q8_0` |
| **Pinned memory disabled** | **8.2 s** | **Step −74%, load 50 s, GPU from ~50% to 85%** |

\* On top of the pinned-memory change.

The key-value cache was not the bottleneck, and reserving VRAM for the OS did nothing.
**Two things were**, and each one alone cut the step by more than 70%:

- **Pinned memory.** The runtime reserved 13 GB of it. With it disabled, the median step fell from about 32 s to 8 s, and the first step from 76–163 s to 9 s.
- **The text encoder staying in GPU memory while sampling.** With the encoder on the CPU, the step fell to 2.4 s even with pinned memory still on.

The winning setup handles both: pinned memory off, and the text encoder in two phases (encode on the GPU, free it, then sample).
That gets the 2.4 s step without the 526-second load of the CPU encoder.

**Final:** about 106 s per image (64 s sampling plus 43 s encoding) against 883 s, with the target at 180 s.
Two repeats gave the same sampling time; one repeat took **214 s** in the encoder phase because the disk cache was cold after a boot, against 34 s warm.
The 883 s came from a first, cold generation, so part of the gap is loading; the step time (31.9 s to 2.4 s) is the cleaner comparison.

## What changed

- The configuration was recorded as the reference setup: pinned memory off plus two-phase encoder.
- `Q8_0` stayed; bf16 and an INT8 attention kernel did not pay for themselves.
- Two flags that ask for more committed memory than the machine has were left unanswered, not proven useless: the server crashed or the memory guard stopped the run.
  What first looked like running out of RAM was read twice (as RAM, then as a flag bug) and both readings were incomplete.

## What it teaches

When a run is slow and a number looks like the obvious culprit, write the hypotheses down with a criterion and test them one at a time.
Three of the twelve held (the encoder in GPU memory, pinned memory, and the two-phase encoder); the others fell or could not be tested.
The encoder was a suspect from the start; pinned memory on its own was not.
And record whether the disk cache was warm: the same step took 214 s or 34 s depending on it.

## Limits

- One GPU model, one driver and one operating system; ROCm on Windows is a moving target.
- About one run per scenario: effects near the 20% line (INT8 attention, bf16) are not settled.
- Image quality was compared by eye among runs of the same composition, not scored; the 25-step images were sharp with correct text, the 4-step ones were blurry and not usable, and were compared only among themselves. The owner looked at six of them again on 18 December, with the settings visible: the three 25-step images, including the first and the final setup, looked equally good, and the three 4-step ones equally bad.
- Two scenarios (dynamic VRAM off) could not run on this machine, so those hypotheses stay open.
- 106 s was the best of this round, not the best since. In a December test on the same machine, the same model with an 8-step add-on took about 31–35 s per image, and a smaller model (Z-Image-Turbo) about 17 s. Those change the number of steps or the model, so they do not compare with the 25-step figure.

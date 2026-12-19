# 16 — "It fits in VRAM" is not "it works with a long prompt"

| | |
|---|---|
| **Track** | Inference |
| **When** | October 2026 |
| **Setup** | Gemma 4 E4B (8B) on a 4 GB NVIDIA GPU, Ollama 0.32.15 on the Vulkan backend, flash attention on, KV cache at f16, q8_0 and q4_0 |
| **Sample** | One run per point, temperature 0, 467 decisions per cache type for quality, 8 "needles" per cache type for retrieval |
| **Confidence** | `medium` for the maximum-context table (bisection, checked against the runtime); `directional` for quality (one run); the stress test is inconclusive |

## The question

How much context fits fully in the small GPU, for each KV-cache type?
Does a quantized cache change the answers?
And can the largest context actually be used with a long prompt?

## Context

The fallback model runs on a 4 GB card shared with media transcoding and a photo-recognition service.
More context for the agent means less memory for the others, so the question was how far the context could go without leaving the GPU.

## How it was tested

1. **Maximum context at 100% on the GPU.** Load the model with increasing `num_ctx`, then bisect; check in the runtime's process listing that the model is entirely on the GPU and that it generates.
2. **Quality by cache type.** The same 467 decisions (a command's effect, whether a reply authorizes an action) per type, and a **needle test**: 8 passwords scattered through a text of about 16K tokens, one question per password.
3. **Stress.** A prompt of about 60K tokens at the largest context.

## Result

**Maximum context fully on the GPU:**

| KV cache | Largest context | VRAM at the limit |
|---|---|---|
| f16 | 40,960 | 3,688 MiB |
| q8_0 | 77,824 | 3,713 MiB |
| q4_0 | **131,072**, the model's own ceiling (did not fail up to 262,144) | 3,684 MiB |

Above 131,072 nothing changes: the runtime caps the context at the model's maximum, so that is the real ceiling, not a VRAM limit.
The model's KV cache is small (2.94 to 3.04 GiB in total from 16K to 131K); what decides the ceiling is the margin left on the card.

**Does quantization change the answers?**

| KV cache | Effect of a command: accuracy | Authorization: accuracy | Same decision as f16 | Needles |
|---|---|---|---|---|
| f16 | 88.9% | 59.6% | 467 of 467 | 3 of 8 |
| q8_0 | 89.2% | 57.3% | 462 of 467 | 3 of 8 |
| q4_0 | 89.9% | 63.2% | 438 of 467 | 3 of 8 |

The differences are small and have no clear direction: q4_0 changes 6% of the decisions without making accuracy worse.
With one run per point it is noise.
**The retrieval bottleneck is not the cache:** all three get only the last three passwords (the end of the text) and miss the first five, repeating one.
The model forgets what is far from the end of the prompt, quantized or not.

**The stress test failed, and that is the finding.**

| Test | What happened |
|---|---|
| q8_0 at 77,824, prompt of about 60K | all 8 answers came back **empty**, in 12 s and then 0.7 s each, with no prompt-token count: not a valid result |
| q4_0 at 131,072, prompt of about 60K | the test ran for **more than 3 hours** without a usable answer, reading the prompt at about **2.9 tok/s** (the log showed the prefill at around 2,560 of about 57,000 tokens); the test and the instance were stopped by hand |

With a quantized cache and a very large context on Vulkan, prefill collapsed from about 160 tok/s to about 3 tok/s.
It was not investigated whether the cause is the 131K context, the q4_0 or the prompt size.

## What changed

- The agent's fallback was moved from a context of 53,248 to **65,536**, which fits fully on the GPU with 117 MiB to spare (it was 231 MiB), with a backup of the old definition and a one-command revert.
  The agent's own configuration was **not** changed, so the real gain waits for that decision.
- "Fits at 131K" was not adopted: with long prompts that setting is not usable.

## What it teaches

1. "It fits" (`size_vram == size`) does not guarantee fast prefill, or any answer, at the limit.
2. A test that gives the same result under three treatments is measuring the model's floor, not the treatments.
3. A stress test needs a time limit that is smaller than your patience: a per-question limit of 1,500 s, eight times, hid a three-hour stall.
4. Read the loaded size before drawing a conclusion: above the model's ceiling the runtime ignores the value you ask for.

## Limits

- One run per point, so differences of a few points between cache types are not distinguishable from noise.
- One model, one GPU, one backend; a different model changes the cache size and the ceiling.
- The stress cause was not isolated. At 2.9 tok/s, three hours would cover about 31,000 tokens, not 2,560; the likely reason is that each of the eight questions had its own 1,500 s limit and started the read again, but this was not checked in the server log.
- Quality was measured on one household's decisions with one labeler, without the full pre-registered analysis.

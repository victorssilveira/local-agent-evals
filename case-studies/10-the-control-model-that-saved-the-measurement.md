# 10 — The control model that saved the measurement

| | |
|---|---|
| **Track** | Inference |
| **When** | August 2026 |
| **Setup** | Hermes-4-14B and a known reference model (`gpt-oss:20b`) on the same 16 GB AMD GPU, with another agent using the same GPU in the background |
| **Sample** | Three consecutive measurements of the candidate, then the reference model once |
| **Confidence** | `high` that the machine was degraded (the reference model is the evidence); the root cause is `medium` |

## The question

How fast does a candidate model generate tokens in the agent's real conditions?

## Context

Three consecutive runs gave **8.9 tokens per second**, identical to the decimal.
That looks like a solid result: reproducible, tight, stable.

## How it was tested

The session had a rule that was cheap to follow and easy to skip: measure a **known reference** model in the same session.
After the third candidate run, the reference model was measured.
Its known speed on this machine was 66.4 tokens per second.

## Result

The reference model came out at **18.6 tokens per second**.
The entire machine was degraded, not the candidate.

Cause: the agent was being used for a demo, and its primary model runs on the **same GPU** as the benchmark.
The two consumers evicted each other, forcing a reload from disk on every switch.

Without the reference, 8.9 tok/s would have gone into the report as a characteristic of the candidate.

## What changed

- **Rule adopted: every battery measures a known reference model in the same session.**
- A related rule for the history: numbers from different conditions (scale, prompt overlay, host, month) are not compared.
  The reference model's old score used a corrective prompt that the new candidates did not get, which would have given the veteran an artificial edge; it was rerun under the identical conditions.

## What it teaches

Three identical runs prove consistency, not validity.
A machine can be consistently wrong.
A reference with a known value is the only thing in the experiment that can tell you the room has changed.

## Limits

- One incident; the degradation was confirmed on that one session.
- The reference value of 66.4 tok/s is itself a measurement on this machine in other conditions; it is a reference, not an absolute.
- The mechanism (mutual eviction of two models on one GPU) was inferred from the setup, and the demo workload was not logged in detail.

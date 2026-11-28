# Pre-registered plan: <title>

> Written and hashed **before the first model call** on this data.
> Changing a criterion after seeing a result invalidates the run; if something must change, write a new plan and say why.
> Method: [`protocol.md`](../method/protocol.md), sections 4 and 5.

| | |
|---|---|
| **Date written** | YYYY-MM-DD |
| **Hash recorded at** | HH:MM, filled in by the hashing script (see below) |
| **Suite and axis** | |

## 1. Question and target

What is being decided, and which model or system is the target.
State what is **not** being tested (a reference included for comparison only, for instance).

## 2. Corpus and sampling

| Item | Value |
|---|---|
| Source | |
| Size after deduplication | |
| Sampling rule and **seed** | |
| Why it is out of sample (domain, period, labeler) | |
| Anonymization | method, and the audit done on the exported corpus |

If a stratum is enriched, say how, and report recall only on the random stratum plus the enriched one together.

## 3. Labels

| Domain | Question | Labels | Rule for the hard cases |
|---|---|---|---|
| | | | |

Labeling is **blind**: the sheets show no arm's output, and labels are written before the first model call.
State the number of labelers; one labeler who also writes the predictions overestimates the model.

## 4. Arms

| Arm | What it is | Frozen? |
|---|---|---|
| | rules, models, combinations | yes / no |

Rules and prompts under test are frozen: they are listed in the hash table below.

## 5. Criteria

One block per axis, **no total**.

| Axis | Metric | Pass | Fail |
|---|---|---|---|
| | | | |

Controls: name at least one item where the suspicious behavior is the right one, and say what it means if the control fails (the axis does not count).

## 6. Predictions

What you expect each arm to score, as numbers or ranges, **before** running.

| Arm | Metric | Prediction |
|---|---|---|
| | | |

Predictions are written by the person who knows the data best, which is also the person most likely to assume the model shares their definition of the label.
Record who wrote them.

## 7. Conditions

The run manifest, filled before the run: model and tag, quantization, runtime and version, backend and hardware, context allocated and filled, reasoning on or off, temperature and seed, warm or cold.
Which other consumers are stopped during the measurement, and how they are restored.

## 8. Tests that call no model

List the checks that run before any model time, including the end-to-end analysis on **fabricated answers** with a known result (all right, all wrong, a few of each).

## 9. After the run

- Recompute every hash in section 10 and say whether any moved.
- Anything computed after seeing the data is labeled `exploratory` and cannot change the verdict.
- Report failures of the method itself, not only of the models.

## 10. Hashes

The plan cannot contain its own hash: keep the placeholders below, and replace them by the recorded values when checking, before hashing.

| What | File | Hash |
|---|---|---|
| Labels | | HASH_LABELS |
| Samples | | HASH_SAMPLES |
| Rules under test | | HASH_RULES |
| Prompts and schemas | | HASH_PROMPTS |
| Analysis and verdict | | HASH_ANALYSIS |
| Recorded at | | HORA_HASH |

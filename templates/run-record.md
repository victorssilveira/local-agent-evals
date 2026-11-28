# Run record: <what was measured>, <date>

> A record is written once and not edited afterwards.
> If something turns out to be wrong, write a new record that says so and link the old one.

| | |
|---|---|
| **Date and duration** | |
| **Plan** | link to the pre-registered plan, if there was one |
| **Result in one line** | |
| **Confidence** | `high` / `medium` / `directional` |

## 1. Summary in one screen

Five to eight lines: what ran, what the answer is, the number that matters, what it changes, what remains open.

## 2. What ran

| Item | Value |
|---|---|
| Models (exact tag and quantization) | |
| Runtime and version | |
| Backend and hardware | |
| Context allocated / filled | |
| Reasoning, temperature, seed | |
| Cold or warm | |
| Concurrent consumers during the run, and how they were handled | |
| Calls made, and how many returned a valid answer | |

Health check before the run: link or paste its result.
A run on a half-broken system measures the breakage.

## 3. Results

One table per axis. No total.
Each number with its denominator, and a confidence interval where n is small.

## 4. Predictions versus results

| Prediction | Result | Right / wrong / mixed |
|---|---|---|
| | | |

## 5. Hash check

Did every frozen file keep its hash? (yes or no, and the command that checked.)

## 6. What failed in the method

The honest part. Anything that cost time or produced a wrong number before it was caught: a wrong environment, a harness default, a script that measured itself, a metric computed on the wrong denominator.
For each: what happened, how it was found, what was done.

## 7. Exploratory analyses

Everything done after seeing the data, labeled as such.

## 8. What changed

The decision, configuration or belief that moved because of this — or the one that did not, and why.

## 9. Limits and next step

Sample size, labelers, domain, what was not measured, and what would be run next.

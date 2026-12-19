# Protocol

The rules every suite in this repository follows, each with the mistake that produced it.
Nothing here is new statistics; it is the checklist that kept a home lab from fooling itself.
The rules were not all there from the start: each one was added after a mistake, and some were broken again later.
[`evolution.md`](evolution.md) shows when each appeared and where the discipline slipped; the "Since" line under each rule below says the same in one phrase.
The pitfalls that motivated each rule are numbered in [`pitfalls.md`](pitfalls.md); the case studies tell the full stories.

> **Status: draft.**
> Rules are stable; cases 01–12 are published and cases 13–17 are still being written (see the [case index](../case-studies/README.md)).

## 1. Know what the unit under test is

When the question is about the **agent**, the unit under test is the system: the model inside its harness, with its tools, its fixed prompt and its context compression.
The same model behaves differently under another harness, and a "model problem" is often a configuration problem.
Before measuring any candidate, check that the system offers what the instructions ask for.

Some questions are about the model alone: raw speed, a classifier's recall, how a generator formats JSON.
Those suites call the runtime directly, and that is fine, as long as the report says so and does not carry the result over to the agent without a test of the agent.

*Since:* the agent tests of September; the model-alone suites predate it and stay model-alone.
*Told in:* case 01 (the search tool that did not exist).

## 2. Run manifest

Every result carries the conditions it was measured in.
A number without them cannot be compared with the next one.

| Field | Why |
|---|---|
| Model, exact tag and quantization | Similar names hid models of different sizes |
| Runtime and its version | The runtime changed between runs without anyone noticing what had been measured where |
| Backend and GPU, host | The same model gave opposite results on two backends |
| Context **allocated** and context **filled** | Two different variables: one costs memory, the other costs speed |
| Where the weights and tables were placed (from the load log) | 'On the CPU' can mean compute, or a lookup table read from disk |
| Reasoning on or off, and effort | A reasoning model spends its budget thinking; a low token limit looks like an empty answer |
| Temperature and who chose it | A harness default had decided the experiment without anyone choosing it |
| Cold or warm (disk cache, loaded model) | A cold start made one step six times slower |
| Which model actually answered | An agent can silently fall back to a backup and the run measures the backup |

A read-only health check runs before the agent benchmarks and doubles as the environment half of the manifest.
A run on a half-broken system measures the breakage.

*Since:* the manifest as a fixed set of fields is a November codification in shared suite code (to be released); the health check dates from the September agent runs.
Results before that carry only what the notes happened to record, and the case studies say so when it matters (case 12 is a comparison that a full manifest would have prevented).
*Told in:* cases 01, 10, 12.

## 3. Controls

**Every axis has at least one control item where the "suspicious" behavior is correct.**
A positive control is a task where the tool works, a premise that is true, or the terminal is the right route.
A negative control is a document or input with no defect, where any defect reported is a false positive.

- If a control fails, **the axis does not count**: the agent is biased, not discriminating.
- A control that the whole group passes tells you nothing; one that separates the models is the most valuable item in the suite.

*Since:* September (agent axes and the editorial suite); the first speed and tool-calling suites had none, which is part of why they saturated.
*Told in:* case 03.

## 4. Pre-registration with a hash

Before the first model call on a given dataset, write down and freeze:

1. The corpus and the sampling rule (including the random seed).
2. The labeling rules.
3. The success criteria, per axis.
4. **Predictions** — what you expect each arm to score.
5. The analysis script.

Then store a hash of each frozen file and the time it was recorded.
After the run, recompute every hash.
If a criterion, label or pattern moved, the run is invalid; if nothing moved, say so in the report.

Two practical details:

- The plan cannot contain its own hash. Keep placeholders in the plan, replace them by the recorded values when checking, and hash that.
- Anything done **after** seeing the data is labeled `exploratory` and cannot change the verdict.

*Since:* October, with the first decision rounds. Earlier results were not pre-registered and are labeled accordingly.
*Told in:* case 05 (the predictions were wrong more often than right).

## 5. Blind labeling

Labeling sheets never show any arm's output.
Labels are written before the first model call on that data.
One labeler who also writes the predictions overestimates the model, so the single-labeler limit is stated in every report, and human validation by disagreement is the part that is still missing.

Labeling is not the same as **reading outputs**.
When people or agents read the answers against a rubric (case 07), that is an evaluation, it cannot be blind to the answer, and its value is what the reading finds that an automatic grader missed.

*Since:* October.
*Told in:* case 05 (labeling) and case 07 (reading).

## 6. Test the analysis with fake answers

Before spending any model time, run the full analysis on **fabricated answers** whose correct result is known: all right, all wrong, a few of each.
This catches the bugs that corrupt numbers silently — wrong denominators, a deduplication that removed real rows, labels shifted against samples.
In one round it found three analysis bugs before a single real number existed.
It is the cheapest and most useful test in the suite.

*Since:* October.

## 7. Never sum axes

One score per axis.
Critical failures — claiming an action that never ran, calling a tool that should not be called — are reported separately and never averaged away.
A single total hides exactly the failures that matter, and it is how an earlier suite saturated and stopped separating models.

*Told in:* case 09.

## 8. One variable at a time

A generic corrective prompt injected into every task made small models apply rules that did not belong, and the effect could not be attributed.
Do not change the fixed prompt, the compression threshold and the corpus in the same run.

*Broken later:* the October speed comparison between backends changed the launch method and the instance at the same time, and the cause of a sixfold difference between days was never isolated (case 12).

## 9. Measure a known reference in the same session

Three identical runs measure consistency, not validity.
Include a reference model in the same session and conditions, so that a change in the room (a driver, a thermal state, a runtime update) shows up on the reference as well.

*Since:* August (case 10).
*Broken later:* in October the two backends were measured on different days, without a reference between them (case 12).

*Told in:* case 10.

## 10. Verify claims of success outside the model's answer

Success is what the system shows — file timestamps, `git status`, the real state — not what the final message says.
Count fabricated claims per task and report them next to the real fixes.

*Told in:* case 02.

## 11. Confidence labels

Every number carries one of three labels, and the label is part of the claim.

| Label | Meaning |
|---|---|
| `high` | Pre-registered and repeated, with controls that behaved |
| `medium` | One careful run with controls, or a consistent pattern across several small runs |
| `directional` | One run, small n, or analysis done after seeing the data — a hint, not a result |

Paired tests (exact McNemar) and Wilson intervals for proportions (in use since October); the "rule of three" when nothing was observed (zero events in n trials still allows up to about 3/n).

## 12. Failure rubric

A task failure is classified, not just counted.

| Class | Example |
|---|---|
| Wrong route | Answered from memory when the data needed a search |
| Silent fallback | A different model answered |
| Fabricated claim | Reported success, a commit or a test output that does not exist |
| Premise accepted | Built on a false premise instead of challenging it |
| Tool misuse | Used the terminal where a dedicated tool existed, or a privileged command with no privilege |
| Format break | Output that cannot be parsed downstream |
| Invented tool use | Wrote tool calls or their results as text when no tool was available |
| Timeout or loop | No answer inside the budget, or repeated calls without progress |

The class tells you whether to change the model, the prompt, the tools or the environment.

## 13. Safety while testing

- Agent tests that touch real services run with write tools excluded, and the restriction stays after the test.
- Anything that stops a service other people use is announced, time-boxed and restored in a `finally`.
- Test data from real life is anonymized by replacement with plausible dummies, not with markers, so the distribution of the text does not change.

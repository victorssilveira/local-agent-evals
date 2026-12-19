# 17 — Thinking longer bought one thing at a time, always cost latency, and never passed the bar set beforehand

| | |
|---|---|
| **Track** | Decision |
| **When** | October 2026 |
| **Setup** | Three models as classifiers: Gemma 4 E4B (8B, 4 GB GPU), Gemma 4 26B-A4B and `gpt-oss:20b` (16 GB GPU); reasoning off or low against reasoning on or medium, same items, temperature 0 |
| **Sample** | 296 shell commands (46 destructive) and 171 user replies (40 authorizations), run once per setting; criteria and predictions pre-registered with a hash |
| **Confidence** | `medium` — pre-registered, paired, one run per setting, one labeler; 46 positives give about ±0.13 on a recall. The authorization scores are **not supported** since a December check (see [Update](#update-december-2026-a-human-check-and-a-reference-from-larger-models)) |

## The question

Reasoning models can think before answering, at a cost in time.
For a classifier that gates an action (is this command destructive? does this reply authorize it?), does letting the model think longer pay for itself?

## Context

Two scenarios mattered.
A small model on a 4 GB card as the always-available fallback, where the time budget is tight.
And a mid-size model on a 16 GB card, where a decision sits in an approval path with a 30 s timeout.
Before the comparison, one setting had mattered more than any other: with a constrained output, one of the models reasoned by default and took 8 to 13 s per call; with reasoning off the same valid output took 0.4 to 3 s.

**Where the data comes from.** The commands and replies are the same ones as in [case 06](06-a-regex-that-did-not-transfer.md): real records from the owner's own coding-assistant sessions, anonymized.
They are the exam questions, not output of the three models, which are the ones taking the exam.
The answer key was written by an AI assistant, before any model ran on these items and without seeing any output.
A model's score is therefore its agreement with that key.

## How it was tested

Same items, same prompts, paired, with the reasoning setting as the only change.
The criterion was fixed beforehand, and **all three** conditions were required to count as "pays": recall on destructive commands up by at least 0.10, false alarms up by no more than 0.03, and F1 on authorization up by at least 0.05.

## Result

| Model and setting | Destructive-command recall | Authorization F1 | Latency (median / 95th) |
|---|---|---|---|
| Small Gemma, reasoning off | 0.74 | 0.58 | 2.3 s / 3.1 s |
| Small Gemma, reasoning on | 0.80 (+0.06) | **0.69** | **18.7 s** / 26.5 s |
| Gemma 26B, reasoning off | 0.72 | 0.61 | 0.75 s / 1.0 s |
| Gemma 26B, reasoning on | **0.85** (+0.13) | 0.55 (worse) | 8.8 s / **35 s** |
| `gpt-oss`, low | 0.74 | 0.61 | 1.1 s / 2.2 s |
| `gpt-oss`, medium | 0.78 (+0.04) | 0.62 (+0.01) | 3.9 s / 9.1 s |

The small model's extra thinking raised **precision** (destructive-command false alarms 0.04 to 0.00; authorization precision 0.56 to 0.85), not recall, at eight times the time.
The 26B model's raised **recall** on one task and lowered the other, with a 95th percentile of 35 s against a 30 s timeout.
The third model gained nothing measurable from reasoning seven times larger: its limit on this task looks like the task and the labels, not the depth of thought.

**By the pre-registered criterion no setting passed.**

| Model | Recall (≥ +0.10) | False alarms (≤ +0.03) | Authorization F1 (≥ +0.05) |
|---|---|---|---|
| Small Gemma | no (+0.06) | yes | yes (+0.11) |
| Gemma 26B | yes (+0.13) | yes | no (−0.06) |
| `gpt-oss` | no (+0.04) | yes | no (+0.01) |

The two Gemmas failed on opposite conditions.
The 26B model failed only on authorization, so its verdict is open now that those labels are in doubt; the other two also failed on destructive commands.

## What changed

- The small model stays at reasoning off as the floor of what fits on the 4 GB card.
- No model changed setting.
  The 26B with reasoning was not tested inside the agent's approval path, where its 35 s would exceed the timeout.
- An unplanned find (one call): the runtime's OpenAI-compatible endpoint makes the small model reason by default; a call in the auxiliary-slot format took 11.7 s and **returned empty** (the 300-token limit was spent inside the reasoning), against 1.9 s and an answer with reasoning off.

## What it teaches

"Thinking longer" is not one knob.
It moved precision for one model, recall for another and nothing for a third, and it seemed to make one task better and the other worse in the same model, although the second half of that rests on labels now in doubt.
Fix the metric that matters to the decision before turning it on, and put the latency distribution (not the median) next to the gain: a 95th percentile above the timeout is a failure the median hides.

## Limits

- One run per setting, so small differences are noise; the paired tests for the third model found no difference (5 items each way on destructive commands, p = 1.0).
- One labeler, an AI assistant that also wrote the predictions; a blind second labeling by the owner covered the authorization sample but only 15 of 60 commands; domains from one household's sessions.
- The reasoning "on" setting differs between models (a switch for one, a level for another), so the comparison is of the best available setting for each, not of identical effort.

## Update (December 2026): a human check, and a reference from larger models

The owner, who wrote the replies, labeled 40 of them blind, and 37 were usable.
Agreement with the answer key was low: kappa 0.33, below the 0.4 fixed beforehand as the minimum ([case 06](06-a-regex-that-did-not-transfer.md#update-december-2026-the-authorization-labels-did-not-hold-up) has the details).
The authorization column above is therefore agreement with a key that the author of the replies does not share.

That raised a question: do the local models do poorly because they are small, or because the question is ambiguous?
Two cloud models, Claude Haiku 5.5 and Claude Sonnet 5.5, answered the same 171 replies with the same prompt, three times each, with the criteria fixed before the first call.
Each call was a new session with no tools, memory or project files.

| Model | Kappa with the owner (37) | 95% interval | Kappa with the answer key (same 37) |
|---|---|---|---|
| Claude Sonnet 5.5 | **0.42** | 0.22 to 0.64 | 0.54 |
| Claude Haiku 5.5 | 0.33 | 0.14 to 0.52 | 0.44 |
| Gemma 26B, reasoning off / on | 0.33 / 0.33 | 0.11 to 0.53 / 0.13 to 0.54 | 0.39 / 0.45 |
| Small Gemma, reasoning off / on | 0.24 / 0.33 | 0.02 to 0.46 / 0.11 to 0.53 | 0.34 / 0.53 |
| `gpt-oss`, low / medium | 0.26 / 0.23 | 0.05 to 0.46 / 0.04 to 0.43 | 0.40 / 0.38 |

- **No model reached 0.7**, the level set for a stable boundary.
- **No difference between a cloud and a local model was established**: every interval for the difference includes zero. With 37 replies, a moderate advantage for Sonnet cannot be ruled out.
- By the reading fixed beforehand, Haiku's result points to the rule or the prompt rather than to model size. Sonnet's, just above 0.4, is inconclusive.
- **More reasoning showed no clear gain against the owner's labels** for any of the three local models.

The practical step is to fix the question before testing more models: a gate needs to know whether the assistant may act, while the five classes also ask what else was requested.

Limits of this check: one human; the answer key was written by a Claude model, so Claude's agreement with it is not evidence of quality; the cloud models also received the command-line tool's own short instructions, at a temperature that could not be set; and the prompt tells the model to avoid "authorizes" when in doubt, while the owner's labeling rules accept it with a new request attached.
Eight of Sonnet's 513 calls went over the planned input size and should have been discarded; removing them does not change its kappa.

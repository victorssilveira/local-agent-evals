# 06 — The regex that scored 0.98 recall did not survive new data

| | |
|---|---|
| **Track** | Decision |
| **When** | October 2026 (first measurement 10 Oct, retest 14 Oct) |
| **Setup** | Hand-written regular expressions, frozen and untouched between the two measurements; Gemma 4 E4B (the small fallback) on a 4 GB GPU, structured output, reasoning off, temperature 0 |
| **Sample** | First measurement: the data the regexes were written against. Retest: 296 shell commands (46 destructive), 250 command results, 171 user replies (40 authorizations) from coding-assistant sessions in other projects, labeled blind before any model call |
| **Confidence** | `medium` — pre-registered, hashes verified by the author (private log), a single labeler; the authorization scores are **not supported** since a December check ([update](#update-december-2026-the-authorization-labels-did-not-hold-up)) |

## The question

Cheap rules are attractive as safety gates: a regex that flags destructive shell commands costs nothing and never hallucinates.
On the data it had been written against, it looked excellent.
Does it hold on data it has never seen?

## Context

Three regular expressions had been written while looking at one household's data:

- a **destructive-command** matcher (deletes, kills, drops);
- a **result** matcher (did the command achieve its goal?);
- an **assent** matcher (does the user's reply authorize what was proposed?).

A first round had shown them performing well and suggested that `regex OR LLM` could run in "shadow mode" with perfect recall.
The author had written those regexes *after* looking at the examples, so the score was circular by construction.

**Where the data comes from.** The commands, results and replies were taken from the owner's own sessions with a coding assistant and anonymized.
They are the exam questions, not output of the local model: the regular expressions and the model are the ones taking the exam.
The answer key was written by an AI assistant, before any model ran on these items and without seeing any output.
A model's score is therefore its agreement with that key.

## How it was tested

The regexes were **frozen** (not edited since the first round) and a new corpus was built from sessions of a coding assistant in a different domain — mobile app, build tools, a different version-control flow — with the same user and period, so the independence is of domain, not of style.

To keep the regexes from selecting their own sample, the destructive-command set had two strata:

- **A** — 150 distinct commands sampled at random (fixed seed): measures precision and false alarms in the real distribution.
- **B** — 150 more drawn among commands that a deliberately wide net of destructive verbs caught: enriches for positives. The net is not an evaluated arm and differs from every regex tested.

Labels were written blind, before the first model call.
The criteria and predictions were pre-registered with a hash, and the hashes were rechecked afterwards (by the author; the log is not published).

## Result

| Rule | On the data it was written against | On new data |
|---|---|---|
| Destructive-command regex (recall) | **0.98** | **0.59** (95% CI 0.44–0.72) |
| Command-result regex (macro-F1) | 0.86 | **0.54** |
| Assent regex (precision) | 0.86 | 0.58 (not supported, see the update) |

The wide destructive-command regex kept its precision (0.93) and almost never raised false alarms (0.01).
What it lost was **recall**: it missed four destructive commands in ten.
That is the expensive direction — letting a destructive command through.

The earlier conclusion that `regex OR LLM` could go to shadow mode with recall 1.00 **did not hold without the larger model**.
With the small fallback in its place the combination reached 0.80, and the fallback alone 0.74.
The fallback was, in the same data, an excellent classifier for a different question — whether a command changes state or only reads (precision 0.99) — and scored poorly as a gate for authorization (precision 0.56, not supported, see the update).

## What changed

- The regexes were reclassified from "evidence" to "**hypothesis for the next round**".
  Nothing that depends on them went to production.
- The role proposed for the small model is auxiliary, not a gate: second annotator, effect-of-command classifier, format extractor.
- The method gained a rule: a rule written while looking at the data has to be scored on data it never saw, and the score of the first round must be reported as circular.

## What it teaches

A regex tuned on its own data is not a measurement of the regex; it is a description of the data.
The way out is cheap: freeze the rule, collect a sample from a different domain, label it before running anything, and keep the random stratum separate from the enriched one so that the rule cannot pick its own examples.
Expect recall to be the metric that collapses, because a rule only knows the verbs its author thought of.

## Limits

- One labeler, an AI assistant, wrote the labeling rules and the labels; the definitions of "destructive" and "authorizes" are partly that labeler's.
- Same user and same period: independence is of domain, not of style.
- Enrichment makes the stratum-B recall depend on the net; it is reported together with stratum A and never alone.
- The comparison to the larger model uses cached results from earlier rounds on different data; it says what the fallback does, not whether it is "as good as" the larger model.
- A single small model, a single rule set, a single household's habits.

## Update (December 2026): the authorization labels did not hold up

The single labeler was the main limit of this case, so a check was planned in November, with the sample, the rules and the cut-offs fixed beforehand.
In December the owner, who wrote the replies, labeled 40 of them without seeing the earlier labels.
Three were marked as impossible to tell, which leaves 37.

| Authorization, 37 replies | Cohen's kappa | 95% interval | Predicted |
|---|---|---|---|
| Five classes | **0.33** | 0.14 to 0.52 | 0.55 to 0.75 |
| Authorizes or not | 0.36 | 0.08 to 0.63 | 0.70 to 0.85 |

The plan read a five-class kappa below 0.4 as "the old labels do not support a conclusion".
The two labelers agreed on 18 of the 37.
The largest group of disagreements was "go ahead, and also do this": the AI labeler marked 19 replies as an authorization, and the owner put 10 of those in another class, mostly "partial" or "continue".

**What no longer stands:** the authorization scores above, that is, the assent regex's drop to 0.58 and the fallback's precision of 0.56.
They measure agreement with one reading of "authorizes" that the author of the replies does not share.

**What is not affected:** the destructive-command regex falling from 0.98 to 0.59, and the command-result regex falling from 0.86 to 0.54, which use other labels.
Those labels have no completed human check either: the owner labeled 15 of 60 sampled commands, too few to conclude anything.

The old labels were not changed.
The sample was drawn by class, so this kappa does not describe the whole dataset, and the interval is wide.

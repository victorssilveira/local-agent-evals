# 05 — Pre-registered, and the predictions were right in only 13 of 33

| | |
|---|---|
| **Track** | Decision |
| **When** | October 2026 |
| **Setup** | A small multilingual classifier (Laya, CPU), `gpt-oss:20b` with low reasoning effort on the 16 GB AMD GPU, and hand-written regular expressions, compared on four decision tasks; the Hermes agent stopped during each measurement window |
| **Sample** | 33 predictions across two pre-registered rounds (12 in the first, 21 in the second); real, anonymized data: 61 voice phrases, 139 agent requests, 821 items from coding-assistant sessions |
| **Confidence** | `high` for "the criteria did not move" in the second round (hash rechecked by the author; the frozen files are not published, so readers cannot recheck it); `medium` for the verdicts, except those on authorization, which are in doubt since a December check ([update](#update-december-2026-the-authorization-labels-are-in-doubt)); the counts of right/wrong predictions are a description of one forecaster, not a statistic |

## The question

Can a cheap model, a regular expression or an LLM be trusted to gate an action — decide whether a shell command is destructive, whether a command's result met its goal, whether the user's reply authorizes what the assistant proposed, whether a request needs a question before acting?

That was the headline question.
The second question was about the process: if the criteria and the expected results are written down first, what does the record show afterwards?

## Context

Wrong answers in these four tasks are not symmetric.
Letting a destructive command pass is expensive; a false alarm on a harmless one is cheap.
For authorization it is the other way around.
The tasks therefore have different error costs, and so does each way of combining the classifiers.

**Where the data comes from.** The items are real records, not output of the models under test.
The coding-assistant items were taken from the owner's own sessions and anonymized: commands the assistant ran, what those commands returned, and replies the owner wrote.
They are the exam questions; the classifier, the regular expressions and the local model are the ones taking the exam.
The answer key was written by an AI assistant, before any model ran on these items and without seeing any output.
A model's score is therefore its agreement with that key.

## How it was tested

Before the first model call on each dataset, the following were written and frozen:

- the corpus and sampling rule;
- the labeling rules and the labels, written **blind** (the sheets did not show any arm's output);
- the pass/fail criteria for every arm;
- **predictions** of what each arm would score.

A hash of each frozen file was recorded with the time.
After the run, every hash was recomputed.
The hash of the second round was rechecked after both measurement windows and **was unchanged**: no criterion moved after the data was seen.
Anything computed afterwards was labeled `exploratory` and could not change a verdict.

Before each round, a set of 26 tests that call no model ran, including an end-to-end analysis on **fabricated answers with a known result**.
That test caught three bugs in the analysis before any real number existed: a deduplication that wrongly removed real rows, families overwritten, and labels shifted against samples.

## Result

**The author's predictions were right in 13 of 33 cases, wrong in 14 and mixed in 6.**
In the second round alone, which covered more tasks and a broader corpus, they were wrong more often than right (10 wrong against 7 right, 4 mixed).

| Round | Right | Wrong | Mixed or partial |
|---|---|---|---|
| First | 6 | 4 | 2 |
| Second | 7 | 10 | 4 |
| **Total** | **13** | **14** | **6** |

The misses were not random.
Predictions were too pessimistic where a cost was expected (voice latency, conservatism with dates) and too optimistic where the boundary of the label was the forecaster's own — authorization, negative findings.
Examples from the second round:

| Prediction | Result |
|---|---|
| `gpt-oss` precision on authorization 0.90–0.97 | 0.53 (it treated a *new order* from the user as an authorization) |
| `gpt-oss` macro-F1 on "did the result meet the goal" 0.75–0.85 | 0.49 |
| Regex on the same task about 0.70 | 0.86 (circular, see case 06) |
| `regex AND gpt-oss` for authorization: precision ≥ 0.97 | 0.94, with recall 0.39 |

Where predictions were right: the LLM on the shell-command effect (recall ≥ 0.95, and the false-alarm rate came out lower than predicted), and the failures of the small classifier in the tasks where it was expected to fail.

Verdicts, in one line each: the classifier was not adoptable in any of ten scenarios; the LLM is strong where the decision is technical and objective and weak where the label boundary is subtle; the regex wins where the rule is lexical; no combination passed the authorization gate.

## What changed

- **Nothing went to production** on the strength of these rounds.
- The process was kept as the template for evaluating any new model: freeze with a hash, label blind, test the analysis with fake answers, label the rest exploratory.
- The most useful findings were about the home setup itself, not the classifier: 41% of the voice history was the assistant's own speech picked up by the microphone, the date parser accepted "31 of February", and a coding assistant's error flag was wrong in 28% of cases.

## What it teaches

A hash proves the criteria did not move; it does not make the prediction good.
The value of writing predictions first is the record of *how* they were wrong: a forecaster who also labels the data tends to assume the model shares their definition of the label.
That is a bias to correct with a second labeler, not with a better forecast.

## Limits

- **One labeler.** The labels, the labeling rules and the predictions were written by the same assistant, so a model's score partly measures how well it guessed that one labeler's boundary. A first human check, in December, did not support the authorization labels of a later dataset (see the update below).
- The counts of right/wrong predictions describe this forecaster in these rounds; they say nothing about forecasting in general.
- Small sets and real data from one household; some results come from 61 phrases over three days and are exploratory.
- Regexes written while looking at the data are not evidence; see case 06 for what happens when they meet new data.
- The frozen files and their hashes are in a private log; the hash check is the author's and cannot be repeated by a reader.

## Update (December 2026): the authorization labels are in doubt

The owner, who wrote the replies being judged, labeled a sample of 40 of them without seeing the earlier labels.
Agreement was low: Cohen's kappa 0.33, below the 0.4 set beforehand as the minimum to support a conclusion ([case 06](06-a-regex-that-did-not-transfer.md#update-december-2026-the-authorization-labels-did-not-hold-up) has the details).

That sample came from the dataset of case 06, not from the one used here.
The doubt reaches this case indirectly: the labels here were written by the same assistant under the same rules.
Until a person checks them, read these results as unsupported:

- the authorization scores: `gpt-oss` precision 0.53, and 0.94 with recall 0.39 for `regex AND gpt-oss`;
- the verdict that no combination passed the authorization gate;
- whether the predictions about authorization were right or wrong.

The count of 13 right, 14 wrong and 6 mixed stays as recorded, because it was scored against the labels frozen at the time.
The results on destructive commands, command results and voice do not use these labels, but they also rest on one AI labeler.

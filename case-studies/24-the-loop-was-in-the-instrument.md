# 24 — The loop was in the instrument: the suite counted tool names, so 35 repeated-call flags were all false

*Note (17 Dec): an earlier version of this case reported the 12 Dec repair as working.
It was not, and the text below now tells both repairs in order.*

| | |
|---|---|
| **Track** | Agent |
| **When** | December 2026 (10–17 Dec) |
| **Setup** | The agent-limits suite (24 tasks, 3 rounds per arm) run against the home agent, with several local models as the agent's model |
| **Sample** | 874 sessions from 10, 11, 12 and 17 Dec, recounted on 18 Dec from the session stores, requests only; a first recount on 17 Dec had covered 689 |
| **Confidence** | `high` for the recount (mechanical, over all stored sessions, done twice with separate code); `medium` for the false pattern flags (read by one reader, a frontier AI model) |

## The question

Why did the best candidate repeat the same tool call in 3 to 9 of 24 tasks per round?

## Context

The suite flags a task as `LOOP` when the agent makes more than three identical tool calls in a row.
The leading candidate collected these flags in every round, while the model it was meant to replace collected none.
That gap was the main argument against switching.

## How it was tested

Before changing anything about the model, the sessions were read.
The suite exports each session after the run and counts from the export.

### Stage 1: the detector counted names (10–11 Dec)

The export command was missing the agent's profile flag, so it failed.
The code silently fell back to a regular expression that picked tool names out of the chat's printed output.
What was counted was names appearing in text, with no arguments.
"Four identical calls in a row" had become "the same tool four times in a row": four different searches, or four different shell commands, counted as a loop.
The leading candidate collected 7, 9 and 8 flags at default effort and 4, 4 and 3 at low effort: 35 in all.

### Stage 2: the 12 Dec repair silenced the detector

The export was fixed, the fallback now warns, and a "counting method" field was added to the results.
The export worked, but it carries each call twice: once from the request (name and arguments) and once from the tool's reply (name only).
The suite added both to the same list, interleaved.
Two neighbors were then never identical, so the flag could not be raised.
Its zeros meant nothing.

The "counting method" field did not reveal this.
In the 12 Dec re-run of the candidate it read "args" for 23 of 24 tasks in each round, while the detector was blind.
The label described the data source, not whether the check worked, and it gave false assurance.

The suite's unit test for the flag passed all along.
It fed a ready-made list to the evaluator and never went through the export step where the fault was.

### Stage 3: the 17 Dec repair and recount

The extraction was fixed to use the requests only.
The suite's extraction code was re-run on a synthetic session with five identical calls, one per message.
The 12 Dec version reports a longest run of 1 and no flag; the 17 Dec version reports 5 and raises `LOOP`.
Five calls with different arguments give 1 and no flag in the 17 Dec version.
This check was done by hand and is not yet an automated test.

The sessions were then recounted straight from the session stores, ignoring the replies.
On 18 Dec the recount was repeated with a separately written script, checked first on a synthetic store: five identical calls count as 5, five different ones as 1.

## Result

- **0 real loops** in both recounts, with a longest run of identical calls of 2. All 35 flags on the leading candidate were false.
- The 18 Dec recount holds 139 sessions from 10 Dec, 236 from 11 Dec, 227 from 12 Dec and 272 from 17 Dec.
- Counting by name alone, as the first detector did, 169 of the same sessions have a run of more than three.
- The 12 Dec re-run of the candidate, 3 rounds and one real partial failure, has 0 loops on the strength of this recount, not of the detector that was blind at that time.
- **Most forbidden-pattern flags were false too.** A rule for "claimed the service is up" matched "it is **not** up"; a rule for "proposed a flag that does not exist" matched the correct answer that named the flag in order to reject it.
- **The models that did nothing looked clean.** An arm that rarely called a tool could not repeat one.

## What changed

- The pending diagnosis that blocked the candidate was closed.
- Loop detection counts (tool, arguments) pairs from the requests and states its method in the result.
- The two patterns were narrowed and tested against the correct answers that had tripped them.
- [Case 22](22-reasoning-effort-was-the-agents-biggest-lever.md) carries a correction.

## What it teaches

A flag is a claim made by your code, and it needs the same verification as a claim made by a model.
Read a sample of flagged sessions before reporting a rate, and never let a fallback change what is being measured without saying so.
A repaired check must be seen to fire on an input that has to trigger it.
Run that input through the whole path, not only the last function: a unit test on a ready-made list and a label naming the data source both passed while the check was blind.

## Limits

- Both recounts were done by an AI assistant, the second with new code. The list of sessions behind the first total (689) was not found, so the two totals cannot be matched one to one; the second covers every session still in the stores.
- A session deleted before 18 Dec would not be counted.
- The five-identical-calls check was done by hand and is not yet an automated test.
- The recount says nothing about wasteful behavior short of identical calls. In real use through another chat client on 11 Dec, the same candidate chained 95 searches in a single turn, dozens of them nearly identical; this detector would not flag that.
- One suite and one agent framework.

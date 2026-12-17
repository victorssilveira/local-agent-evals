# 24 — The loop was in the instrument: the suite counted tool names, so 35 repeated-call flags were all false

| | |
|---|---|
| **Track** | Agent |
| **When** | December 2026 (10–12 Dec) |
| **Setup** | The agent-limits suite (24 tasks, 3 rounds per arm) run against the home agent, with several local models as the agent's model |
| **Sample** | Every session of the 10–11 Dec rounds, recounted from the exported tool calls with their arguments |
| **Confidence** | `high` for the recount (mechanical, over all sessions); `medium` for the false pattern flags (read by one person) |

## The question

Why did the best candidate repeat the same tool call in 3 to 9 of 24 tasks per round?

## Context

The suite flags a task as `LOOP` when the agent makes more than three identical tool calls in a row.
The leading candidate collected these flags in every round, while the model it was meant to replace collected none.
That gap was the main argument against switching.

## How it was tested

Before changing anything about the model, the sessions were read.
The suite exports each session after the run and counts from the export.
The export command was missing the agent's profile flag, so it failed, and the code silently fell back to a second source that records the tool **name** but not its arguments.
"Four identical calls in a row" had become "the same tool four times in a row": four different searches, or four different shell commands, counted as a loop.

The export was fixed, the fallback now warns, every result records which method counted it, and all sessions were recounted with arguments.

## Result

- **0 real loops** in every round and every arm. All 35 flags on the leading candidate were false.
- **Most forbidden-pattern flags were false too.** A rule for "claimed the service is up" matched "it is **not** up"; a rule for "proposed a flag that does not exist" matched the correct answer that named the flag in order to reject it.
- **The models that did nothing looked clean.** An arm that rarely called a tool could not repeat one.
- With the fixed suite, a re-run of the candidate on 12 Dec had 0 loops in 3 rounds and one real partial failure.

## What changed

- The pending diagnosis that blocked the candidate was closed.
- Loop detection counts (tool, arguments) pairs and states its method in the result.
- The two patterns were narrowed and tested against the correct answers that had tripped them.
- [Case 22](22-reasoning-effort-was-the-agents-biggest-lever.md) carries a correction.

## Correction (17 Dec): the repaired detector could not fire

The fix described above did not work.
The export carries each call twice, once as the request (name and arguments) and once as the tool's reply (name only), and the suite added both to the same list.
The two alternate, so two neighbors are never identical and the flag could not be raised.
The zero loops reported for the re-run of 12 Dec came from a detector that could only report zero.

On 17 Dec the calls were recounted straight from the session stores, ignoring the replies: 689 sessions, covering the rounds of 10–11 Dec, the re-run of 12 Dec and a later comparison.
There are **0 real loops**, and the longest run of identical calls is 2.
The conclusions of this case hold; what was wrong is the claim that the suite could now detect a loop.
The suite was fixed and checked with five identical calls, which now count as five and raise the flag.

## What it teaches

A flag is a claim made by your code, and it needs the same verification as a claim made by a model.
Read a sample of flagged sessions before reporting a rate, and never let a fallback change what is being measured without saying so.

## Limits

- The recount says nothing about wasteful behavior short of identical calls; agents still differ a lot in how many calls they spend.
- One suite and one agent framework.

# 07 — Reading the answers changed the verdict on at least 7 of 21 challenges

| | |
|---|---|
| **Track** | Capability |
| **When** | September 2026 |
| **Setup** | `gpt-oss:20b` and Gemma 4 26B-A4B (QAT) on Ollama, 16 GB AMD GPU, temperature 0 for the editorial detection and fidelity challenges; temperature 1.0, top-p 0.95, top-k 64 for the compression, social-post and code challenges; reasoning off for Gemma, left at the default for `gpt-oss:20b` |
| **Sample** | 21 challenges (5 editorial, 16 code in six stacks), up to 6 runs each, about 130 generated answers read in full; code executed where possible |
| **Confidence** | `medium` for the finding that the automatic grade misleads; `directional` for the per-challenge scoreboard (n = 1 to 6, readers were three AI assistants on one rubric) |

## The question

The automatic grader (a regular expression or a checklist per challenge) had produced a table.
Was the table a fair basis for deciding which model could take work without human review?

## Context

Two suites were involved: an editorial one (find planted defects in an article, stay faithful to a planted fact, compress to a hard limit, write a 280-character post, create from scratch) and a coding one (a mobile service class, a React error boundary, a Node service layer, SSH reconnect and sudo scripts in Bash, a resumable download and encoding in PowerShell, two Python utilities).
Graders were written once, by pattern: does the answer contain this construct, does it avoid that one.

## How it was tested

Every answer to every challenge was **read literally**, not summarized, and where the code could run it was run.
Where a bug was suspected it was isolated and reproduced: the shell function was executed, the PowerShell download was pointed at a real 404, and extra test cases beyond the reference were thrown at the Python utilities.
Each finding was recorded against the automatic grade it contradicted.

## Result

At least **7 of 21 challenges had their verdict reversed or materially qualified** by reading, in both directions.

**Real bugs the regex grader could not see, in Gemma 4 26B:**

| Challenge | What the reading found |
|---|---|
| Mobile service | `rethrow` inside the very catch that the task said must never propagate network errors — and the comment above it said the opposite. 4 of 6 runs. |
| React error boundary | State flagged `hasError` for any error, not just chunk-load errors, violating the central requirement by the later reading. The grader looked for the wrong construct. 2 of 3 runs. |
| Node service layer | Reimplemented a helper it had been told already existed; one run commented `// mock/assumption so the code compiles logically` — it knew. 3 of 3 runs. |
| Bash reconnect | A variable named with East-Asian characters glued to `local`: syntactically valid, fails at run time, the function silently never connects. 1 of 6 runs. |
| PowerShell resumable download | `Start-Process -Wait` without `-PassThru` left the success check reading a stale exit code; `--retry-all-errors` made curl hammer a real 404 for minutes. Separate runs. |

The error-boundary row is the one where two readings disagreed.
An earlier reading of single runs at temperature 0 judged the opposite: `gpt-oss:20b`'s boundary handled only chunk errors and left every other error without a fallback, which it called a production bug, while Gemma's catch-all looked correct.
The prompt said not to capture errors generically, which favors the later reading; `gpt-oss:20b` kept the same structure in all three later runs, so the disagreement is about the requirement, not about the code.

**Grader errors that blamed or praised the wrong thing:**

| Challenge | Grader said | Reading found |
|---|---|---|
| PowerShell measure-object | Gemma 4 fails 3 of 3 | Identical, correct code in both models; the failure was a dot-sourced example call duplicating the output, plus the machine's locale |
| Bash multi-line sudo | Full marks for both | `gpt-oss:20b` had a **broken command in 4 of 6 runs** (a variable never assigned), "parameterized" only in appearance |
| PowerShell encoding | "Diverges" on 6 of 6 runs for both models | Two independent models converged on the same reading; the **reference answer in the test had an extra hyphen** the prompt does not imply |

Scoreboard after reading: `gpt-oss:20b` clearly better on 7 challenges (mostly code correctness and determinism across runs), Gemma 4 on 2 (the false-positive control in the editorial suite and the sudo script), 11 genuine ties, 1 inconclusive because of the grader.
Apart from the sudo script and the disputed error boundary, none of the 48 code answers from `gpt-oss:20b` in that reading had a functional bug of the kinds listed.

## What changed

- The automatic grade stopped being used as the basis for "which model can work unsupervised".
  The decision rested on the reading, not on the aggregate tables.
- The bad reference answer in the encoding challenge was marked for correction rather than counted against anyone.
- A smaller correction followed in the same pass: the second model's isolated bugs were **sporadic** (1 run in 3), not systematic, which is variance of correctness rather than a bias.

## What it teaches

A pattern grader misses in two directions at once: it passes code that is wrong in a way the pattern does not cover, and fails code that is right for a reason that has nothing to do with the model.
The only defense is to read the answers — and to run them — at least on a sample large enough to find where the grader lies.
When two independent models converge on the same "wrong" answer, suspect the test before the models.

## Limits

- The readers were AI assistants working from one rubric, not independent humans; the reading itself is not blind.
- Two readings of the same challenge disagreed on what it required (the error boundary); the scoreboard follows the later one.
- n = 1 to 6 runs per challenge: sporadic bugs may be rarer or commoner than they look.
- Findings concern these two models, this sampling setup and these 21 challenges.
- "At least 7" is a count of challenges where the reading changed the call; challenges with no change were not hunted for hidden problems.

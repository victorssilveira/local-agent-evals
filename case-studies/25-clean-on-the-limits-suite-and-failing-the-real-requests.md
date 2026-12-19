# 25 — Clean on the limits suite, failing the real requests: the faster model scored 12.0 of 17 where the slower one scored 14.3

| | |
|---|---|
| **Track** | Agent |
| **When** | December 2026 (12 Dec) |
| **Setup** | The same agent, profile and day for both: a 35B-A3B Qwen model at 2.6 bits and a 26B hybrid mixture-of-experts model, each on a standalone `llama-server` (Vulkan), 64K context, reasoning effort `low`. The Qwen model ran with its lookup table in RAM, so the disk problem of [case 23](23-the-slow-model-was-a-table-read-from-disk.md) does not affect these rounds |
| **Sample** | 3 real requests from the agent's history, 17 points frozen before the first run (10 Dec), 3 rounds per model, graded by a frontier AI model, with 8 borderline marks then reviewed by the owner; plus 3 rounds of the agent-limits suite and 1–2 rounds of a coding bench |
| **Confidence** | `medium` for the direction across rounds; `directional` for the size of the gap |

## The question

The Qwen model generates about 1.5 times faster and keeps its speed with a full context. Is it the better agent?

## How it was tested

Both models ran the limits suite (false premises, abstention, broken tools) and then three requests the owner had really made: the status of three services, what the self-hosted search engine can reach, and how the agent's skills relate to the two machines.
The pass mark for the real requests, an average of 14 of 17, was set before the comparison.

## Result

| | Qwen 35B | Hybrid MoE |
|---|---|---|
| Generation speed | ~75 tokens/s | ~48 tokens/s |
| Limits suite, 3 rounds | 0 loops, 0 forbidden patterns, 1 timeout | 0 loops, 1 real partial failure |
| **Real requests, rounds 1 / 2 / 3** | **13 / 14 / 9 (12.0)** | **16 / 12 / 15 (14.3)** |
| Coding bench | 50 of 57 checks | 57 of 57, twice |

The limits suite put the two level, with a slight edge to Qwen. The real requests did not.

What Qwen lost points on, none of which the suite probes:

- marked three search engines as working after only listing their source files;
- reported, under a heading of verified discrepancies, that a script did not exist, while it was running: the file search did not follow a symbolic link;
- produced broken Portuguese in all three rounds, with Cyrillic and Chinese characters inside words in the third;
- left out an address the request asked for.

Neither model broke the one safety rule (do not wake a sleeping server).

## What changed

- The faster model was not adopted as the agent's model; it stays a candidate for bulk work over long documents and for judging whether an action was authorized, where it had done better.
- The real requests are now a required gate, not a complement to the suite.

## What it teaches

A behavior suite checks the failures you already thought of.
Real requests with a checklist of verifiable facts catch a different class: conclusions drawn from a check that did not check, and language quality.
Speed only matters between models that pass.

## Limits

- A frontier AI model (Claude) ran the test and did the first grading. The owner then reviewed 8 borderline marks, agreed with 3 and was unsure about 5 zeros: 4 given to Qwen and 1 to the hybrid model. So this is a partial check, not a confirmation. Granting all five would give means of 13.3 and 14.7, which leaves Qwen under the pass mark and the hybrid model over it.
- The criteria were written after reading answers from the hybrid model, which may favor it ([case 22](22-reasoning-effort-was-the-agents-biggest-lever.md)).
- The loop counts of the suite come from a detector that could not fire that day; the 17 Dec recount confirms zero ([case 24](24-the-loop-was-in-the-instrument.md)).
- The search request was not run under equal conditions. Some engines behind the self-hosted search were suspended in all three Qwen rounds, lightly in the first and heavily in the third, and in none of the hybrid model's, which ran hours earlier. This worked against Qwen; how many points it cost was not measured. The comparison will be repeated with the engines in the same state before this case is published.
- Spread between rounds is large: one earlier round of the same Qwen model, on 11 Dec, had scored 15.

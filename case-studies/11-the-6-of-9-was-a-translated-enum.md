# 11 — The 6/9 that was a translated enum

| | |
|---|---|
| **Track** | Capability |
| **When** | June 2026 |
| **Setup** | Small and mid-size local models (Granite 3B/7B, Gemma 4 E4B/12B, Qwen 3.5 9B, `gpt-oss:20b`) run through a Brazilian-localization benchmark with a fixed system prompt; a nine-scenario tool-calling axis and five code challenges |
| **Sample** | One run per model and challenge; a second round with a corrective prompt |
| **Confidence** | `high` for the finding that several "errors" were artifacts (read at the raw output); `directional` for the model comparison |

## The question

On a table where three of the strongest models scored 6 of 9 on tool calling while weaker ones scored 9 of 9, which models were actually better?

## Context

The benchmark exercised Brazilian Portuguese conventions: dates as `dd/mm`, currency as `R$`, accents, and thousand/decimal separators reversed from the US convention.
The tool-calling axis asked the model to fill fields of a function call, one of which, `type`, was an enumerated value.

## How it was tested

Instead of ranking from the table, the raw responses were read one by one and each "error" was classified:

- **Artifact** of the benchmark (not the model's fault);
- **False negative** (the model was cut off before it finished);
- **Real failure** in localization or engineering;
- **Capability** gap that a prompt cannot fix.

A second round isolated one variable — a corrective system prompt — to see which errors a prompt could repair.

## Result

About half of the "errors" were not errors of the model.

| Symptom in the table | Class | Real cause |
|---|---|---|
| Tool calling 6/9 on three of the strongest models | **Artifact** | They translated the `type` enum into Portuguese (`vacina`, `consulta`, `remédio`). Dates, currency and accents were 100% right. |
| Zeros on a 12B and a 9B model | **False negative** | The 900-second timeout cut slow models off before they finished long answers |
| `1,234.56` from a 3B model | **Real localization error** | US separators, the reverse of the Brazilian convention; fixable by prompt |
| Calendar logic at month end and on 29 February | **Capability** | Only two models mastered it; a prompt does not fix it |

The system prompt had told the models how to format dates and currency, but **never said that `type` is an English enum**.
Fluent Portuguese models "helpfully" translated the value.
The ranking on tool calling inverted: the models that scored 6/9 were, in practice, the best at Brazilian data, since only they got date, currency and accent all right together; the 9/9 models had not translated because they are more literal.
With one line about the enum, the 6/9 became 9/9 for every model.

The second round had a second lesson.
The corrective prompt fixed what it targeted (granite 7B: code challenge 1 from 1 to 6 points, separators from 0 to 4) but **regressed the age-and-plural challenge in 4 of 6 valid models**, one from 5 to 0.
The base prompt was injected into every challenge, so accent and date rules reached a challenge where they were irrelevant, and models up to 8B tried to apply everything: one ran an accent-normalizing function on an ISO date and produced an invalid date.
Irrelevant instruction becomes noise that competes with the task.

## What changed

- The enum rule went into the prompt, and tool calling went to 9/9 across the board.
- The tool-calling axis stopped separating models (see case 09).
- Making the prompt rules **conditional on the challenge** was planned as the fix for the interference, and "one variable at a time" entered the method: a generic corrective prompt injected everywhere makes the effect impossible to attribute.

## What it teaches

Before comparing models, read what each one actually returned and ask whose fault each error is: the model's, the prompt's, the timeout's or the test's.
And when a fix helps, check what it broke: an instruction is not free for the tasks it does not concern.

## Limits

- One run per cell; a single benchmark, in one language pair.
- The models in the "valid" set exclude those that timed out or overthought, so the interference result is on six models, not all.
- The conclusion that the 6/9 models were "the best" is about this axis in this scenario, not an overall ranking.

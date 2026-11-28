# 08 — Let code build the JSON, let the model write the text

| | |
|---|---|
| **Track** | Capability |
| **When** | September 2026 |
| **Setup** | `gpt-oss:20b` and Gemma 4 26B-A4B (QAT) on Ollama, 16 GB AMD GPU; a long editorial prompt generating a pet-health article from a scientific PDF |
| **Sample** | Monolithic version: 3 PDFs × 2 models = 6 runs. Segregated version: 3 *different* PDFs × 2 models = 6 runs |
| **Confidence** | `directional` — six runs per arm, different PDFs between arms, one reader |

## The question

The model was asked to produce one JSON document containing the article, its author data, category, call to action and a footer, following a long list of editorial rules.
Most failures looked mechanical — a broken JSON, a contradictory author line — not editorial.
Would the model do better if it only had to write the text, and code assembled the rest?

## Context

The product's editorial prompt asks, in one call, for content *and* structure: a slug, a title, headings, a "curated by" box, a footer, and the whole thing escaped as JSON.
Whoever consumes the output posts it to an API, so a single unescaped quote is a failed publish.

## How it was tested

**Version 1 — monolithic.** The full prompt, one call, three PDFs of different topic and size, two models.
Each output was checked against the rules by hand, and the JSON was parsed.

**Version 2 — segregated.** The model received a text-only prompt and wrote the body.
A deterministic script then resolved author, category, call to action and footer from data, and assembled the JSON.
Three other PDFs were used on purpose, so that the second version was not simply being tested on the examples that had taught the first one's lesson; the cost is that the arms are not strictly comparable.

Fidelity of the numbers and names to the source was checked by hand against the PDF, and a validator counted headings and bullets.

## Result

| Error category | Monolithic | Segregated |
|---|---|---|
| JSON syntactically invalid | 1 of 6 | **0 of 6** |
| Contradiction about authorship or curation | 3 of 6 | **0 of 6** |
| Title in the wrong language | 2 of 6 | 0 of 6 |
| A forbidden heading level | 1 of 6 | 0 of 6 |
| Too many bullets | 2 of 6 | **4 of 6**, and worse |
| Fabricated factual detail | 1 of 6 | 1 of 6 (same model, same class of error) |
| No real Markdown headings at all | n/a | **6 of 6** |

Code removed the entire class of mechanical errors, because those fields stopped depending on the model remembering a rule.
All six assembled JSONs parsed.

It also introduced a new problem in **every** run, in both models: no real `#`/`##` Markdown headings, in spite of an explicit instruction and an example.
The guess: in the monolithic prompt the model had to close a valid JSON at the end and stayed in "structured mode" the whole time; without that pressure it relaxed the formatting.
Bullets got worse for the same reason.

On fabrication, segregation helped only partly.
On short, simple articles, fidelity was perfect in both models.
On the longest source — a literature review with many authors and about 130 KB of text — one model invented an institution and a sample size, contradicting the correct "info" box it had written two lines earlier; the other model, on the same article, invented nothing and cited the real institutions.
Fabrication looks tied to how hard the source is to summarize rather than to prompt structure.

## What changed

- The segregated prompt and the assembly script were kept as the reference approach for this task, so structured fields are resolved by code.
- The missing-headings problem and the bullet excess were left open: the result does not show a fix, only that a stronger instruction had not worked.
- The study recorded that a dedicated fidelity check (cited numbers and names against the original PDF) is the real need, whichever prompt shape is used.

## What it teaches

Do not ask a language model to do both judgment and bookkeeping in the same breath if the bookkeeping can be computed.
But splitting a task moves the pressure, it does not remove it: the thing the old structure forced on the model for free (a well-formed shape) disappears with it.
Test the new arm for the errors the old one never had.

## Limits

- Six runs per arm; different source documents between arms, so the comparison is suggestive, not paired.
- One reader and one checklist; "fabrication" means a detail not in the source, checked by hand.
- Two models, one prompt family and one language; the results about headings and bullets may not carry to other prompts.
- The effect on cost and latency was not studied here.

# 09 — The benchmark that saturated

| | |
|---|---|
| **Track** | Capability |
| **When** | June to August 2026 |
| **Setup** | A fixed-prompt, single-model benchmark of code, tool calling and Brazilian-localization challenges; a needle-in-a-haystack test at 24K, 46K and 60K tokens; local models on Ollama |
| **Sample** | Eight models on the tool-calling axis; three models on each long-context test, one run each |
| **Confidence** | `high` that the instrument stopped separating models (several independent signs); not a ranking of the models |

## The question

A benchmark built in June to answer "which model is good enough?" kept returning the same answer for different models.
Was that because the models were equally good, or because the instrument had run out of range?

## Context

The suite scored an isolated model on a static prompt: throughput, nine tool-calling scenarios against real tools, code logic (dates, age and plural), Brazilian localization (currency and date formats, accents) and TypeScript conventions.
It was good at filtering out models that were not good enough, and that is exactly what a saturating test is good at.

## How it was tested

The question was answered by measurement, not by impression.
Four signs were collected over two months:

| Evidence | When |
|---|---|
| **Eight models tied at 9 of 9** on tool calling once an enum bug in the test was fixed | June |
| "Code saturates at the top, it does not separate the big ones" | July |
| A simple needle at 24K tokens: **3 of 3 correct** | August |
| A simple needle at 60K tokens: **3 of 3 correct** | August |
| A **multi-fact** needle at 46K — built on purpose to discriminate, requiring two planted facts 46K tokens apart to be combined — **3 of 3 correct** | August |

## Result

The last test was the hardest the author could design for the purpose, and every model passed it.
When the hardest test you can build is passed by everyone, the instrument is finished for that question.

## What changed

- **Tool calling and context capacity stopped being decision axes.**
  What remained were the things the hardware imposes: speed, round-trip latency (warm) and how much context fits in the VRAM.
  That was the priority the owner had set independently, and the data confirmed it.
- The benchmark was **frozen** and kept as a five-minute regression canary, rather than extended, to preserve its historical series.
- A new, separate suite took over for the question "does the *system* behave?", with live tools and per-axis rates instead of a total.
- Two new axes entered the hardware comparison: the highest context that stays fully on the GPU, and end-to-end latency with controlled output.

## What it teaches

A test can stop being useful without ever looking broken: every model passes, the table looks healthy, and the decision it was meant to support has quietly moved elsewhere.
Watch for ties at the ceiling.
When a test designed to be hard is passed by all, stop adding rows to the same table and change the question.

## Limits

- Saturation is a statement about this instrument for these models, not about the models: "all passed the needle" does not say they are equal on harder retrieval.
- Three models on each long-context test is enough to see a ceiling effect and not enough to measure small differences below it.
- The enum bug that inflated the early tool-calling scores shows how easily a test can mislead in the other direction first (see case 11).

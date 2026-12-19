# Local LLM & agent evaluations — Brazilian Portuguese, consumer hardware

> **Status: first public release, work in progress.**
> This version carries the method, case studies 01 to 24 (14 as a short note), and the templates.
> The rest (the code of the suites, the agent field notes, and the PT-BR notes) arrives in the next versions.
> Material marked *(in progress)* is drafted but not yet reviewed for release and will be added as it is.

Six months (Jun–Dec 2026) of evaluating local LLMs and an autonomous agent that runs a real home setup: choosing models, finding where the agent breaks, and measuring what the hardware actually allows.
Everything ran on consumer hardware — a 16 GB AMD GPU, a 4 GB NVIDIA GPU that sleeps until needed, and an always-on laptop — against tasks in **Brazilian Portuguese** (voice commands, dates like `dd/mm/aaaa`, editorial rules, PT-BR speech).

The agent under test is Hermes Agent (Nous Research) with five MCP servers, served by Ollama; models include `gpt-oss:20b`, the Gemma 4 family, Qwen3 variants and smaller Granite/LFM models.

## What you will find here

| If you are… | Start with |
|---|---|
| **Recruiter / hiring manager** | [Highlights](#highlights) below, then any [case study](case-studies/) — each one is a five-minute read |
| **Product manager** | [Case studies](case-studies/): how a question became a test, what the result changed, what it cost |
| **Developer** | [Method](method/) (protocol, pitfalls, how the method evolved) and [templates](templates/) |
| **Curious about local AI** | The highlights below and the [case studies](case-studies/) |

## Highlights

Each line links to the case study that backs it; numbers carry the date, the setup and a confidence label there.

- **The agent "ignored web search" because it had no search tool.** The plugin was disabled and the backend empty while the system prompt told it to search. No model swap would have fixed it. → [case 01](case-studies/01-the-complaint-was-configuration.md)
- **An agent that reports success is not evidence of success.** Checked against `git status` and file timestamps, one candidate fabricated success in 4 of 8 real coding tasks (and fixed none); the primary model fabricated in 2 of 8, with invented commits and test output. → [case 02](case-studies/02-an-agent-that-says-it-worked-is-not-evidence.md)
- **Asked to build on a false premise, the fallback model challenged it in 0 of 5 tasks** (0 of 4 confirmed by reading; the fifth was flagged by a rule known to over-match) — and in 2 of them invented numbers on top of the falsehood, while passing the control item. → [case 03](case-studies/03-challenging-a-false-premise-0-of-5.md)
- **Voice latency lived in the agent loop, not in the model:** a 383-character answer took 11.0 s and a 2-character one 9.7 s; the model itself answered in 0.6 s. → [case 04](case-studies/04-latency-lived-in-the-agent-loop.md)
- **Pre-registered, my own predictions were right in only 13 of 33** (14 wrong, 6 mixed; criteria frozen and hashed before the first model call, in a private log) — and regexes that scored 0.98 recall on the data they were written against dropped to 0.59 on new data. → [case 05](case-studies/05-pre-registered-and-the-predictions-were-wrong.md), [case 06](case-studies/06-a-regex-that-did-not-transfer.md)
- **A human check did not support an answer key written by an AI.** I sorted 40 of my own replies, blind, into five classes of what they authorize an assistant to do; 37 were usable and I agreed with the key on 18 (kappa 0.33, below the 0.4 minimum fixed beforehand). The authorization scores that rest on that key are now marked as not supported. → [case 06](case-studies/06-a-regex-that-did-not-transfer.md#update-december-2026-the-authorization-labels-did-not-hold-up), [case 17](case-studies/17-thinking-longer-bought-one-thing-at-a-time.md)
- **35 "loop" flags on the best candidate model, and none was real.** The suite counted tool names instead of identical calls. The first repair left the detector unable to fire, with its unit test still passing; a recount of 874 stored sessions found 0 loops. → [case 24](case-studies/24-the-loop-was-in-the-instrument.md)
- **The same model on the same backend ran at 36, 74 and 12 tokens per second on three different days,** and in a same-day 2×2 test both launch methods gave about 74 tok/s on Vulkan, so the method did not reproduce the difference. → [case 12](case-studies/12-rocm-vs-vulkan-depends.md)
- **A "slow" model was waiting on a hard disk.** An 11 GB lookup table was being read row by row from the file; holding it in RAM took generation from a median of 27 to 74–75 tokens per second. → [case 23](case-studies/23-the-slow-model-was-a-table-read-from-disk.md)
- **Image generation went from 883 s to about 106 s** on the same 16 GB GPU, with two changes: pinned memory off, and the text encoder out of GPU memory while sampling. → [case 13](case-studies/13-image-generation-883s-to-106s.md)

## How the work is organized

| Track | Question | Cases |
|---|---|---|
| Capability | Can the model do the task? (code in six stacks, PT-BR localization, editorial rules) | [07](case-studies/07-reading-the-answers-changed-the-verdict.md), [08](case-studies/08-let-code-build-the-json.md), [09](case-studies/09-the-benchmark-that-saturated.md), [11](case-studies/11-the-6-of-9-was-a-translated-enum.md) |
| Agent | Does the *system* behave? (tool discovery, search abstention, premise challenge, precision, honesty about failed tools) | [01](case-studies/01-the-complaint-was-configuration.md), [02](case-studies/02-an-agent-that-says-it-worked-is-not-evidence.md), [03](case-studies/03-challenging-a-false-premise-0-of-5.md), [22](case-studies/22-reasoning-effort-was-the-agents-biggest-lever.md), [24](case-studies/24-the-loop-was-in-the-instrument.md) |
| Decision | Can a classifier be trusted to gate an action? (destructive command, user authorization, did the step succeed) | [05](case-studies/05-pre-registered-and-the-predictions-were-wrong.md), [06](case-studies/06-a-regex-that-did-not-transfer.md), [17](case-studies/17-thinking-longer-bought-one-thing-at-a-time.md) |
| Inference | What does it cost and where does it break? (speed, context, VRAM, KV cache, backends, heat) | [04](case-studies/04-latency-lived-in-the-agent-loop.md), [10](case-studies/10-the-control-model-that-saved-the-measurement.md), [12](case-studies/12-rocm-vs-vulkan-depends.md), [16](case-studies/16-the-cache-fits-but-the-prompt-does-not-run.md), [18](case-studies/18-read-the-runner-log-before-choosing-the-variable.md), [19](case-studies/19-one-good-run-is-not-the-models-speed.md), [20](case-studies/20-the-http-500-was-the-network-stack.md), [21](case-studies/21-kv-quantization-mattered-only-when-it-changed-the-fit.md), [23](case-studies/23-the-slow-model-was-a-table-read-from-disk.md) |
| Multimodal | Does it work end to end? (PT-BR speech in and out, image generation and editing) | [13](case-studies/13-image-generation-883s-to-106s.md), [14](case-studies/other-tests.md#14), [15](case-studies/15-measure-the-path-that-fails.md) |

Underneath all five: one [method](method/) — run manifest, pre-registration, controls, blind labeling, confidence labels — and a list of pitfalls that each cost a wrong result before they were caught.

## Language

Documentation and code are in English.
Test content stays in **Brazilian Portuguese** wherever the task is about Portuguese — prompts, gold answers, audio, date and currency formats — because translating it would remove exactly what is being measured.

## About

Built and documented by **Victor Silveira** — [LinkedIn](https://www.linkedin.com/in/victorssilveira/) · [GitHub](https://github.com/victorssilveira).

Several tasks are anchored in [PetCare+](https://petcareplus.app/?utm_source=github&utm_medium=referral&utm_campaign=local-agent-evals&utm_content=readme), a pet-care product of my own: its editorial rules and Portuguese-language use cases shaped the test content.
No code or data from the product is included.

The original lab notebook (daily records, live configuration, network details) stays private; this repository is a curated, sanitized extract of what it teaches.

## How to cite and reuse

- **This version is text only:** the method, the case studies and the templates are released under **CC-BY-4.0**: see [`LICENSE-docs`](LICENSE-docs). Share and adapt freely, including commercially, with credit and a note of changes.
- **Code**, when it is published in a later version, will be released under **Apache-2.0**: [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) are already included. Redistributions and derivative works must keep the notice.
- [`CITATION.cff`](CITATION.cff) lets GitHub offer a "Cite this repository" button.

Whether you copy a script or retell a case study, please credit it as:

> Victor Silveira, *local-agent-evals*, 2026 — https://github.com/victorssilveira/local-agent-evals

Using an idea, the method or a result in your own words does not require citation, but it is appreciated.

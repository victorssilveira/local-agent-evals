# How the method evolved

The [protocol](protocol.md) reads as if every rule had always been there.
It was not.
Each rule was added after a mistake, several were broken again later, and the first results in this repository were measured with far less care than the last.
This page keeps that history, because the progression is part of the finding: it shows which controls were worth their cost and where discipline slipped even when the rule existed.

> **Status: draft.**
> Month-level dates come from the lab notebook; the exact day of each rule is in the records behind the cases.

## Phase 1 — Speed and tool calling (June–August 2026)

**What was measured:** tokens per second, context ceilings, tool-calling pass rates, on a small suite of fixed tasks.
**Method:** one run per model and challenge, one total per suite, the scores added up.
Speed was measured three times in a row, which only showed that the runs agreed.
**What went wrong:**
- Eight models tied at 9 of 9 on tool calling; the suite had stopped separating anything ([case 09](../case-studies/09-the-benchmark-that-saturated.md)).
- Three identical measurements agreed with each other and were still wrong, because a demo was running on the same GPU ([case 10](../case-studies/10-the-control-model-that-saved-the-measurement.md)).
- A model scored 6 of 9 because it translated an enum value, which no total could have shown ([case 11](../case-studies/11-the-6-of-9-was-a-translated-enum.md)).

**Rules that came out of it:** never add axes together; measure a reference model in the same session; read the errors, not only the score.

## Phase 2 — The agent and its axes (September 2026)

**What changed:** the question moved from "which model is fast" to "which agent can I trust".
The unit under test became the system: model, harness, tools, fixed prompt ([case 01](../case-studies/01-the-complaint-was-configuration.md)).
**Method:** several axes with control items where the suspicious behavior is correct, a read-only health check before each run, and verification of claimed success against the real state ([case 02](../case-studies/02-an-agent-that-says-it-worked-is-not-evidence.md), [case 03](../case-studies/03-challenging-a-false-premise-0-of-5.md)).
Reading the answers by hand, against a rubric and with real execution of the code, changed the verdict on at least 7 of 21 challenges ([case 07](../case-studies/07-reading-the-answers-changed-the-verdict.md)).
**What went wrong:** the backup route of the agent had pointed to the wrong host for ten days, and only the first test that exercised it showed so.

**Rules that came out of it:** controls per axis, health check before the run, claims verified outside the model's answer, automatic grading is not the verdict.
**Still missing:** pre-registration, a written manifest, a second labeler.

## Phase 3 — Decisions with rigor (October 2026)

**What changed:** the outputs were going to decide which model does what, so the measurement had to resist the experimenter's own wishes.
**Method:** criteria and predictions frozen with a hash before the first model call; labels written before outputs existed; the analysis run end to end on fabricated answers; exact paired tests and Wilson intervals; anything done after seeing the data labeled `exploratory`.
The predictions were wrong more often than right ([case 05](../case-studies/05-pre-registered-and-the-predictions-were-wrong.md)).
A cheap pattern that scored 0.98 on its own corpus fell to 0.59 on data it had not seen ([case 06](../case-studies/06-a-regex-that-did-not-transfer.md)).
Code, not the model, built the JSON ([case 08](../case-studies/08-let-code-build-the-json.md)).

**Rules that came out of it:** pre-registration with a hash, blind labeling, end-to-end test with fake answers, confidence labels (`high`, `medium`, `directional`), out-of-sample validation before trusting a rule.
**Still missing:** a second human labeler; most results here remain single-labeler.

## Phase 4 — Where the discipline slipped (late October 2026)

**What happened:** two backends were compared on different days, with different launch methods, and without the reference model that [case 10](../case-studies/10-the-control-model-that-saved-the-measurement.md) had already taught.
The same model on the same backend ran at 36, 74 and 12 tokens per second on three different days, and the cause was never isolated ([case 12](../case-studies/12-rocm-vs-vulkan-depends.md)).
**Why it matters:** the rules from phases 1 and 3 existed, and nobody applied them because the measurement looked like a quick check.
The lesson is that a rule written down does not run itself, which is the reason for the next phase.

## Phase 5 — Writing the method down as code (November 2026)

**What changed:** the rules became files and scripts instead of habits: a run manifest, result and analysis templates, a pre-registered-plan template, and the checker that guards this very repository against leaking identifiers.
**First test of the new rules:** the October backend comparison was re-run on 8 November as a 2×2 (backend × method), on the same day, back to back, with the backend confirmed in each server log.
The method did not explain the swing: Vulkan ran at about 74 tokens per second under both methods, against 36 on 4 October ([case 12](../case-studies/12-rocm-vs-vulkan-depends.md)).
The driver, the length of the load and the temperature were not separated, so the cause remains open.

## Phase 6 — Comparing candidates as the agent that will use them (December 2026)

**What changed:** model choice moved from component benchmarks to the agent doing its real work, with a pass mark set in advance, and the instruments were audited before the models were blamed.
A repeated-call flag turned out to count tool names ([case 24](../case-studies/24-the-loop-was-in-the-instrument.md)), a slow model turned out to be a table read from disk ([case 23](../case-studies/23-the-slow-model-was-a-table-read-from-disk.md)), and the model that was level on the behavior suite failed the real requests ([case 25](../case-studies/25-clean-on-the-limits-suite-and-failing-the-real-requests.md)).
The single-labeler limit got a first tool: a page where the owner reads the two answers side by side without the model names.

## What to take from this

| Observation | Where it shows |
|---|---|
| The rules that paid off most were the cheapest: a control item, a fake-answer test, a reference model | Cases 10, 05, 06 |
| Rules were added only after a mistake, and some mistakes repeated after the rule existed | Phase 4 |
| Earlier results are weaker than later ones, and are labeled that way | `directional` and `medium` labels in the cases |
| Single-labeler remains the largest open limit | Phases 3 and 5 |

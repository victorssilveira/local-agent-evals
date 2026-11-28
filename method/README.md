# Method

The part of this repository meant to be reused.
Results age as models and runtimes change; the method and the pitfalls do not.

| File | Content | Status |
|---|---|---|
| [`protocol.md`](protocol.md) | Run manifest, pre-registration with a hash checked afterwards, positive and negative controls, blind labeling, end-to-end test with fake answers, confidence labels, failure rubric | draft |
| [`pitfalls.md`](pitfalls.md) | 104 pitfalls, each with how it showed up, the fix and the case where it is told, in five groups: environment validity, instrument validity, conclusion validity, system-not-model, safety and operations | draft |
| [`evolution.md`](evolution.md) | How the method grew in five phases (June–November 2026): which rule was added after which mistake, and where discipline slipped even with the rule in place | draft |
| [`documentation.md`](documentation.md) | How the lab notebook is organized (current state, how-tos, plans, dated records, architecture decisions) and the checker that catches drift | draft |

## Principles, in one screen

1. **For questions about the agent, the unit under test is the system**, not the model alone: agent + tools + fixed prompt + compression. A correct answer by the wrong route is a routing failure.
2. **Never sum axes.** One score per axis; critical failures (claimed an action it never ran, called a tool it should not) are reported on their own, never averaged away.
3. **Controls validate the rest.** Each axis has an item where the "suspicious" behavior is the right one; if the control fails, the axis does not count.
4. **Measure a known reference model in the same session.** Three identical runs are consistency, not validity.
5. **Fix criteria and predictions before the first model call**, and keep a hash to prove they did not move.
6. **Verify claims of success outside the model's answer** — file timestamps, `git status`, the actual state.
7. **Label confidence on every number.** One run is a direction, not a result.

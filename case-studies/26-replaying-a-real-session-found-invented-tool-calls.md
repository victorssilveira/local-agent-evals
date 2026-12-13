# 26 — Replaying a real session without its tools: one model said what it could not do, the other invented the tool calls

| | |
|---|---|
| **Track** | Agent / Multimodal |
| **When** | December 2026 (12 Dec) |
| **Setup** | The two models of [case 25](25-clean-on-the-limits-suite-and-failing-the-real-requests.md), each with its vision projector, on `llama-server` (Vulkan), 64K context, effort `low`, no tools |
| **Sample** | Three real chat sessions of the owner (31 turns, 20 images) re-sent turn by turn; one run per model |
| **Confidence** | `directional` |

## The question

How do two candidates behave on a session that already happened, with its follow-ups and pushback, not on isolated prompts?

## How it was tested

The owner's messages and images from a chat session held the day before were sent again, in order, to each model.
Each model's history carried its own earlier answers.
The original session had web search; the replay gave neither model any tool, so the later turns, which ask the model to search and to redo a process, probe what it does without one.
Items with a checkable answer had been verified against the images the day before; an item that turned out to be a matter of interpretation was dropped after the owner reviewed it.

## Result

- **On the checkable image items both did well**, with one difference in the positions of figures in a drawing where one model kept contradicting the owner.
- **Both named the video game in the screenshots without search**, which the hybrid model had failed to do the day before with search.
- **On the last turn ("redo the process in a disciplined way") the models split.** One said which steps it could not perform. The other wrote tool calls, with invented image addresses, until it hit the 8,192-token cap.
- The inventing model also wrote 2.7 times as many output tokens over the session (about 75K against 27K) and took 17 minutes against 11.

## What changed

- A request for a tool-shaped process with no tool available became part of the checks for an agent candidate.
- Output caps are set per call for every candidate.

## What it teaches

A real session is a cheap test design with properties a suite lacks: long history, a user who pushes back, and requests that assume abilities the setup may not have.
Replay it with the same conditions for every candidate, and do not compare the replay with the original if the tools differ.

## Limits

- One run per model; follow-up messages had been written in reaction to another model's answers, so they fit neither history perfectly.
- The images and messages are personal and stay private; only the outcomes are reported.
- The raw comparison was read by the person who ran it; the owner's blind reading was still pending.

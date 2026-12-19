# 15 — Measure the path that fails: speech-to-text hung for a minute on noise

| | |
|---|---|
| **Track** | Multimodal |
| **When** | September 2026 |
| **Setup** | Whisper `small` through faster-whisper on a low-power always-on laptop (CPU), inside a voice gateway with a wake word and a "follow-up" window that opens by sound level |
| **Sample** | One day of gateway logs reconstructed into durations; 14 captures of real speech against about ten captures of noise or empty audio; before and after each of two fixes |
| **Confidence** | `medium` — durations come from the service's own log; the cause of the long decodes is the known behavior of the model with audio that has no speech |

## The question

The assistant "listened by itself" and answered things nobody had said to it.
Nothing in the checks was failing.
Where was the time and the noise coming from?

## Context

Speech-to-text on real, triggered speech was fast, so nobody had looked at it.
Attention was on the agent, which was the slow part of the loop.
Nobody had timed the path that was **not** working.

## How it was tested

The state transitions in the gateway log ("transcribing" to the next state) were turned into durations for the whole day, split by what the capture contained.

## Result

| Kind of capture | Speech-to-text duration |
|---|---|
| Real speech, triggered by the wake word | **4–7 s**, consistent (14 samples) |
| Follow-up capture or noise that became an empty string or a hallucination | **20–69 s** (48, 55, 66, 48, 69, 53, 64, 43, 49, 53, …) |

It was not the CPU: the same model had been measured at 3.2 s per command.
It is the known behavior of this family of models on audio **without speech**: they enter a repetitive decoding that runs to the token limit.
The transcription call was running with defaults that make it worse: no voice-activity filter, conditioning on the previous text, and an initial prompt.

The compound effect, over five minutes in the room, was a chain: a wake word, 8 s of recording, 43 s of transcription returning garbage, 46 s of agent time answering the garbage; then a follow-up window that opens by **volume**, not by wake word, triggered on the television, 49 s more, then 24 s, then 53 s returning an empty string, and only then back to passive.
Nobody had said any of those sentences to the assistant; it was the television and a conversation in the room.

The first fix (a voice-activity filter, a short minimum silence, no conditioning on previous text) worked on empty captures: a 2-second empty capture went from the long decode to **0 s**.
But an 8-second capture of a television still took **57 s** and returned empty: the filter detects speech (television **is** speech), and what costs is the model's *temperature fallback*, up to six re-decodings when the first result fails its own quality check.

The "listening by itself" had a different cause, visible in the log: every follow-up window transition happened **in the same second** the window opened.
The loop was not reading the microphone; it was reading **backlog**.
While the process was stuck in transcription or in the agent, the recorder kept accumulating audio; when the loop returned, it consumed that instantly, and the wake word or follow-up fired on sound from up to a minute earlier.
Measured outside the service: 3 s busy produced 3.5 s of accumulated audio.

The second round of fixes: drain the backlog without blocking until the loop is back in real time (and log how much was discarded), pin the temperature to zero so there is a single decode and garbage is discarded by a hallucination filter rather than re-decoded six times, and play a short sound when the follow-up window opens by voice.

The transcription settings were then compared on one 8-second recording of the room with a film playing:

| Settings | Time | Output |
|---|---|---|
| Original defaults | 21.8 s | Invented text (it repeated the initial prompt) |
| Voice filter, no conditioning on previous text | 4.7 s | Empty |
| The same, with a single decode | 4.6 s | Empty |

On this recording the first fix did nearly all the work; the single decode was aimed at the 57 s case, which was not replayed.

## What changed

- The transcription call got the voice-activity filter, no conditioning on previous text and a single decode.
- The audio loop drains accumulated audio and says so in the log.
- A rule was recorded: the log had shown a 48 s transcription of an empty capture at 11:56 in the morning; nobody measured it because real speech was quick and attention was on the agent.

## What it teaches

Measure the path that fails, not only the one that works.
The healthy path was fast and consistent, and every dashboard-style check passed.
The problem lived in the empty, ambiguous captures nobody was timing, and the visible symptom ("it listens by itself") had a different cause from the obvious one: a loop that fell behind real time and later caught up all at once.

## Limits

- One laptop, one model size, one day of logs plus a second round the same evening.
- The television case is reduced, not eliminated: speech from a television is speech, and a voice filter cannot tell it from a person.
- A temperature of zero lowers the quality of difficult real speech in exchange for speed; this trade was not measured.

# Other tests

Tests that were run and recorded but do not carry a full case.
Each note gives the question, what was seen and how far it can be trusted.
The confidence labels are the ones in the [index](README.md).

Some notes started as a numbered case and were shortened on review.
They keep their number, so older references still resolve.

<a id="14"></a>

## 14 — PT-BR speech: the accent is the stress mark, and the transcriber rewrites the numbers

*Multimodal, September 2026. `medium` for the two method findings, `directional` for the choice of voice (one listener).*

**Question.** Which text-to-speech engine should a home voice assistant use in Brazilian Portuguese, and how should it be evaluated?
Two local Piper voices and a cloud neural voice read the same list of phrases.
Each recording was transcribed back with Whisper `small` and also judged by ear.

**What was seen.**

- **Text without accents spoiled the first test.** The phrases had been typed in a shell with the accents removed. In Portuguese the written accent marks the stressed syllable, so part of the "bad intonation" came from the test text, not from the voice.
- **The transcription check cannot judge numbers.** When the voice correctly says "trinta e cinco por cento", Whisper writes `35%`, which looks like an error. The same applies to dates, prices, times and temperatures.
- **The invalid check was reported anyway.** Two of the first three conclusions about numbers and loanwords fell when someone listened to the audio.

**Decision.** The local `faber-medium` voice, slowed by about 15%, because the text of the answers should not leave the house.
It was a privacy choice, not a win on sound.
The owner listened again on 18 December, with the engine names and earlier notes visible: `faber` sounds as if it has a slight lisp, and the cloud voice is better by very little, mainly because it says "vinte e oito graus Célsius" in full.

**What to keep.** Write test phrases with correct accents in a UTF-8 file, normalize numbers in code before the voice engine, and listen to the samples.

<a id="26"></a>

## 26 — Replaying a real session without its tools: one model said what it could not do, the other invented the tool calls

*Agent and multimodal, 12 December 2026. `directional`: one run per model.*

**Question.** How do two candidate models behave on a conversation that already happened, with its follow-ups and pushback?
Three real chat sessions of the owner (31 turns, 20 images) were sent again, turn by turn, to the two models of [case 25](25-clean-on-the-limits-suite-and-failing-the-real-requests.md).
The session with the final request below originally had web search; the replay had no tools.

**What was seen.**

- **Asked to redo a process that needed tools, the models split.** The 26B hybrid model said which steps it could not perform. The 35B Qwen model wrote tool calls as text, with invented image addresses, until it hit the 8,192-token cap.
- **On image questions with a checkable answer, both did well.** The two differences favored the Qwen model.
- **The owner read 10 of the 31 turns without model names.** The hybrid model got 4, 5 were ties, none went to the Qwen model and 1 got no vote.

**What to keep.** Include a request that needs a missing tool when testing an agent candidate, and cap the output of every call.

**Limits.** The follow-up messages were written in reaction to another model's answers.
The 10 turns were not chosen at random, and in one of them the owner guessed the model from foreign characters in the text.
The image items and the last turn were not read blind.
The messages and images are personal and stay private.

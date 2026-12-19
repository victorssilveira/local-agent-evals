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

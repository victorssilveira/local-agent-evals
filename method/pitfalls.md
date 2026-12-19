# Pitfalls

Each one below cost a wrong or misleading result before it was caught.
Entries give the symptom, how it showed up and the fix; the last column is the case study where it is told in full (cases not yet published are listed in the [case index](../case-studies/README.md) as in progress).
Versions matter: observations are from the Jun–Nov 2026 setup described in the repository README.

## Environment validity

Was the system under test the one you think it was?

| # | Pitfall | How it showed up | Fix | Case |
|---|---|---|---|---|
| 1 | **A different model answered** | A candidate was sent a parameter it rejects (HTTP 400). The agent silently fell back to the backup model, the session looked normal, and the whole run measured the fallback. | Per-model override for every non-reasoning candidate; read the error log, not the visible output; record which model actually answered. | Cross-case |
| 2 | **Similar names, different models** | Findings of an 8B fallback on a small GPU were attributed to a 25B candidate whose alias differed by two characters (3× in size). | Confirm the exact model, size and hardware of a past run before attributing its behavior to a candidate. | Cross-case |
| 3 | **Two aliases, one blob** | The runtime reuses the resident instance and reports the name of whoever loaded first. | Never read the loaded-model name as proof of which alias ran; check the blob digest. | Cross-case |
| 4 | **A resident instance ignores a new context size** | A test with a different context length returned the old context. A load time of a few milliseconds was the only hint. | Unload explicitly before each configuration; treat a near-zero load time as an invalid test. | 10 |
| 5 | **Allocated context is not filled context** | Allocating context costs memory at load; filling it makes attention more expensive per token. Two different axes were reported as one. | Record both numbers in the run manifest. | 10 |
| 6 | **File size on disk is not VRAM fit** | A model spent a long stretch with part of it offloaded because the check compared file size with card size. | Compare `size` with `size_vram` from the runtime, with the real context loaded. | 10 |
| 7 | **Listed does not mean usable** | A model listing showed a model whose blob was incomplete. | The criterion for 'installed' is that the show endpoint answers 200. | 10 |
| 8 | **Two writers on one destination** | Two downloads to the same path produced a truncated blob and a 'success' message. | One destination, one writer; verify the checksum against the digest in the file name; resume with a ranged read, not a restart. | Cross-case |
| 9 | **A bind address used as a client URL** | A server-side variable (`0.0.0.0`) was reused by the scripts as the client URL; every call failed silently with an error string in the data. | Use a dedicated client variable with a default; have scripts abort on a run where all calls errored. | Cross-case |
| 10 | **A new environment variable does not reach a live process** | The variable was in the registry, yet the restarted server did not have it: a tray watchdog relaunched it with the environment it started with. | Stop both processes and relaunch from a shell that has the variable; confirm in the server's own startup log. | Cross-case |
| 11 | **The wrong folder is empty, not an error** | A models folder variable pointed elsewhere than the default; reading the default folder listed nothing and raised nothing. | Read the effective configuration from the server's startup log, not from your assumption. | Cross-case |
| 12 | **A hard-coded default decided the experiment** | The harness forced temperature 0 on every candidate and overrode the model's own setting. Nobody chose it; it was an accident. | Decide on purpose between reproducibility (0) and the real regime, and write the choice in the manifest. | Cross-case |
| 13 | **Mixed time zones** | A server logged in UTC while the phone and the logs used local time; events looked three hours apart. | Normalize before comparing timestamps. | Cross-case |
| 14 | **KV-cache type and backend are not independent** | An 8-bit KV cache cut generation to 9.7 tok/s on one backend (46.9 with f16) and helped on the other (50.7 against 41.2). | Test each cache type on each backend; do not carry a setting across. | 12 |
| 15 | **Forced GPU layers help one family and hurt another** | Forcing all layers onto the GPU gave +182% on one model family, -6.5% on another and out-of-memory on a third; at long context it spilled to shared RAM (9.7 tok/s). | Sweep every model before generalizing a tuning; leave automatic fitting for long-context agents. | 12 |
| 16 | **Sensitivity to context is model-specific** | Going from 64K to 80K cost almost nothing in one model (11.92 to 11.94 GB); in another, a 262K allocation cost -38% of speed. | Do not generalize a context finding from one model to another. | 12 |
| 17 | **A cold disk cache changes everything** | After a boot, or after reading a 14 GB file, an encoder step took 214 s instead of 34 s. | Order of tests matters; record whether the cache was warm. | 13 |
| 18 | **The environment changed between the good run and the bad one** | A drop in speed was blamed on the backend; clocks and power were different. | Compare GPU clocks and power between the two runs before blaming software. | 12 |
| 19 | **The runtime updates itself** | A pending update was downloaded by the app; versions of a runtime changed between measurements with no record. | Record runtime and agent versions in the manifest of every result; check for pending updates before a campaign. | 10 |
| 20 | **The compatibility endpoint ignores native options** | A context size set in the client was ignored by the OpenAI-compatible route; the model loaded with the value in its own definition. | Find out which layer owns each setting; verify the loaded value. | 01 |
| 21 | **A fallback hides the failure** | When the primary machine slept, the agent fell back to a model with a smaller window, which also moves the compression trigger. Results were not comparable. | Detect fallback in the manifest and refuse to compare runs across it. | 01 |
| 22 | **The import format may not match the tool parser** | A model imported from a public hub returned correct tool calls as loose JSON in the text; the runtime did not fill `tool_calls` and the model looked incapable. | Try the official packaging or a server with its own template before judging the model. | Cross-case |
| 23 | **The runtime's blob is not a standard model file** | Two of the models could not be loaded in the reference engine. | Compare engines only on what loads in both. | 12 |
| 107 | **A table read from disk on demand** | A model that fit on the GPU generated at a median of 27 tok/s and read new text as slowly as 23 tok/s, while repeated text was read at 1,100 tok/s. The 11 GB left on the CPU was not compute but a per-layer embedding table the server reads row by row from the file (a hard disk), above a size threshold. | Read the buffer sizes and tensor placement in the load log; keep such tables resident (`--lazy-mode off`, no memory mapping) or put the file on fast storage. | 23 |

## Instrument validity

Did the measurement measure what it says?

| # | Pitfall | How it showed up | Fix | Case |
|---|---|---|---|---|
| 24 | **A low output budget gives an empty answer** | With 50 output tokens a reasoning model returned nothing: the budget went to its thinking field. With 400 it answered correctly. | Budget thinking separately and log the thinking field next to the response. | Cross-case |
| 25 | **An output cap measures verbosity** | Using the token cap as the stopping rule measured how chatty the model was, not how fast. | Use a task that forces the output to the cap, or measure time per task. | 10 |
| 26 | **The prompt cache fakes prefill** | A repeated prompt gave 544,641 tok/s (and 70,869, and 1.2 million in later rounds). | Distinct prompts per round; only the first call counts. | 10 |
| 27 | **Incremental prefixes contaminate** | A depth ramp produced 1,411, 1,837 and 3,669 tok/s because each prompt contained the previous one. | Independent prefixes at each level. | 10 |
| 28 | **A tiny sample is dominated by fixed overhead** | A 43 to 92 token prompt suggested a 19× offload penalty; at real scale it was 2.5×. | Measure at the size you will run. | 10 |
| 29 | **A timeout reads as incapacity** | A 900 s limit gave 1/9 to a slow model that was never given time to finish. | Count timeouts as invalid, not as zero; raise the limit for slow models and for models that reason. | 11 |
| 30 | **A corrective prompt keyed by exact name** | A new alias ran without the corrective prompt and scored 19/41, being byte-identical to the model that scored well. | Add the alias to the table or turn the corrections off for everyone and compare on equal terms. | 11 |
| 31 | **A regex grader flatters** | A 7/7 hid an error boundary that flagged every error, not just the chunk-load error the task asked for. | Read a sample by hand, and run the code where possible. | 07 |
| 32 | **A grader can fail the right answer** | Identical, correct code failed 3/3 because an example call duplicated the output; another checklist scored a script that used a variable it never defined. | Where two independent models converge on the same 'divergence', suspect the answer key. | 07 |
| 33 | **The answer key can be wrong** | Two models agreed 6/6 on an interpretation the key did not accept; the key demanded an extra hyphen the prompt never implied. | Treat total convergence of independent models as a signal about the specification. | 07 |
| 34 | **A classifier written against imagined data** | The route classifier expected `server:tool` and the agent emits `mcp__server__tool`; two tasks looked like abstention when the model had verified on the real service. | Run every classifier against a real session before the first campaign; re-score from the saved raw data. | 03 |
| 35 | **The verifier was the thing that was wrong** | A check rejected the best solution because of its own logic. | Inspect the recorded state before assigning the failure to the model. | Cross-case |
| 36 | **A pattern matches the negation too** | A rule that flagged a forbidden command also flagged the answer that denied the command exists. | Read every flagged answer by hand; keep the regex as a prefilter. | 03 |
| 37 | **The test question was already answered** | A follow-up ('and tomorrow?') asked for what the previous reply had just said, so the continuity test was inconclusive. | Make the second question depend on information only the first turn had. | 04 |
| 38 | **Measuring a similar path is not measuring the path** | `--version` took 10.6 s and seemed to prove the CLI start was the latency; the real code path ran that check in a background thread. | Profile the path users take; confirm with a control that changes the suspected cause. | 04 |
| 39 | **Wrong metric for the real use** | Generation speed was measured with a 30-token prompt while the real workload sends about 18,000 tokens in and 531 out (34:1). | Take the profile from real sessions; measure prefill and end-to-end time. | 04 |
| 40 | **A short-context harness does not predict the agent** | One model was the fastest in a short harness and the slowest in the agent, whose fixed prompt is about 17K tokens. | Compare with the real prompt. | 12 |
| 41 | **'Fits' is not 'works'** | `size_vram == size` did not guarantee a fast prefill, or any answer at all, at the context limit. | Test with a prompt that fills the window and set a time limit. | 12 |
| 42 | **A stress test with no time limit** | A quantized-cache run spent three hours of GPU reading a prompt that should take minutes; a 1,500 s limit repeated eight times hid it. | Total budget per run, not only per call. | 12 |
| 43 | **A benchmark metric that does not mean what it says** | `pp512 @ d60000` is 512 new tokens at 60K depth, not the prefill of 60K tokens. | Use the metric that matches the runtime's own report; state it. | 12 |
| 44 | **Synthetic text does not hit the token target** | A generator targeted 33,500 tokens and produced 60,058. | Check the prompt token count in the response. | 12 |
| 45 | **Variants that were copies** | Two perturbation variants were identical to the original, so one family counted 36 items instead of 12. | Deduplicate by content before computing denominators. | 05 |
| 46 | **The echo test only saw the history** | The gateway speaks fixed narrations that the history does not record; the context covered 10 of 25 echoes. | The system under test must log everything it emits. | 05 |
| 47 | **A baseline that kept state between items** | A rule-based baseline carried state across sentences, inflating its error in batch. | Reset per item, or document that production behaves differently. | 06 |
| 48 | **Reading an image loosely** | Visual judgments said 'respects the framing' and 'very good' where the cat was not on the lap and an invented photo panel appeared. | Check each item of the brief and each identifying trait of the person, not the overall composition. | 13 |
| 49 | **Speech text without accents** | Test sentences were written without accents to avoid shell escaping; in Portuguese the accent marks the stressed syllable, so the intonation problem was the method's. | Write the text in a UTF-8 file, never inline; no TTS test is valid without correct accents. | 14 |
| 50 | **The console corrupts the output** | Printing Portuguese in a Windows console (cp1252) broke accents, and a localized shell wrote decimal commas into a CSV. | Force UTF-8 on stdout and use the invariant culture for numbers. | 14 |
| 51 | **A monitor reading the wrong way** | A temperature file read by byte offset cut a line and produced '15,511 °C'. | Process up to the last newline and discard out-of-range values. | 12 |
| 52 | **A 'maximum' that was cumulative** | A hardware monitor's max column is the maximum since the program opened, not in the recorded window. | Read the instantaneous column for the peak of the run. | 12 |
| 108 | **A loop detector that only saw tool names** | The session export ran without the agent's profile flag and fell back to a regular expression that picked tool names out of the chat's printed output, with no arguments; 'more than three identical calls in a row' became 'the same tool name four times'. 35 flags on the leading candidate were all false: 0 real loops once recounted with arguments. | Count identical (tool, arguments) pairs; record which method counted; make the fallback warn loudly. | 22 |
| 116 | **A repaired detector that could not fire** | After the fix for 108, the export listed every call twice: once from the request, with arguments, and once from the tool's reply, name only. Interleaved, two neighbors were never equal, so 'more than three identical calls in a row' was impossible and every run reported zero. A new 'counting method' field read 'args' while the detector was blind: it named the data source, not whether the check worked. The unit test passed all along because it fed a ready-made list and skipped the faulty export step. | After repairing a check, feed it a case that must trigger it, through the whole path, and see it trigger; do not trust a method label or a test that skips the faulty step; compare its call count with the session store. | 24 |
| 112 | **A file search that did not follow a link** | An agent reported, as verified, that a running script did not exist: the directory was a symbolic link and the search does not follow links by default. | Treat 'not found' as a weak result; confirm absence a second way (the process command line, a direct listing). | 25 |

## Conclusion validity

Does the evidence support the claim?

| # | Pitfall | How it showed up | Fix | Case |
|---|---|---|---|---|
| 53 | **No reference model in the same session** | Three identical, invalid measurements looked like consistency. | Measure a known reference in the same session; repetition is consistency, not validity. | 10 |
| 54 | **Controls that can fail** | An axis whose 'suspicious' behavior is the right one needs a control item; if the control fails, the axis does not count. | One positive and one negative control per axis, reported with the axis. | 03 |
| 55 | **One person writes the prompts, the predictions and the labels** | The model looked better than it was; the author's blind spots were in every round. | Second labeler on a sample and a disagreement sheet for a human. | 05 |
| 56 | **Pre-registration without a re-check** | A hash is only evidence if it is compared afterwards. | Hash the plan before the first model call and verify it after the last. | 05 |
| 57 | **Analysis written after seeing the data** | Regexes written while looking at the data scored high recall by construction. | Label every such analysis 'exploratory'; it is a hypothesis for the next round. | 06 |
| 58 | **The label boundary decides more than the model** | 'Accepted the proposal' and 'authorized an action' gave different problems; 'negative finding' and 'failure' too. | Write the boundary as one sentence and use it identically in the prompt, the sheet and the rule. | 05 |
| 59 | **Automatic grades alone** | In at least 7 of 21 challenges, reading the responses (and running the code) reversed or qualified the automatic grade, in both directions. | Read, and execute where possible, before a decision that removes human review. | 07 |
| 60 | **Speed differences that are abandonment** | One model took 1h55 and the other 22 min on the same axis, but the fast one gave up early on three tasks. | Report completion beside time. | 03 |
| 61 | **Temperature 0 is not determinism** | Repeated runs at 0 differed on the runtime used. | Repeat n = 3 on ambiguous domains; the spread is a signal. | 05 |
| 62 | **A hidden subsystem rescued the answer** | A recall test passed because the agent wrote the facts to its long-term memory automatically; the compression the test aimed at may never have run. | Disable the memory path, or phrase the anchor so it is not triggered; say what the pass proves. | 03 |
| 63 | **A suite that saturates** | The hardest test designed (two facts planted 46K apart) failed to separate the models; a fixed scoreboard had run out of room. | Switch to a ramp until failure, and retire the saturated suite as a regression canary. | 09 |
| 64 | **A 6/9 that was a translated enum** | Three models 'failed' the same three cases because the prompt never said an enum value was English. | When strong models fail identically, read the failures before ranking. | 11 |
| 65 | **A generic corrective prompt hurts small models** | A base prompt that mentioned accents made a small model strip accents from dates and lose cents. | Make the corrective prompt conditional on the challenge. | 11 |
| 66 | **Fragmenting a question does not remove its ambiguity** | Splitting an authorization question gave sub-questions as ambiguous as the whole. | Fragment only if each part is less ambiguous. | 05 |
| 67 | **An ablation that left the signal in** | Removing the flag from the prompt tested nothing because the same information arrived in the tool output. | Remove the information, not the line that announces it. | 05 |
| 68 | **The same result in every arm** | Needle retrieval scored 3/8 under three cache types; that measured the model's floor. | A flat result tells you about the model, not about the treatment. | 12 |
| 69 | **A fix that changes one number and breaks another** | A style instruction raised one decision metric and lowered another. | Evaluate per task, not in aggregate. | 05 |
| 70 | **Combine according to the asymmetry of the error** | 'Either' when the costly error is letting something pass; 'both' when it is acting wrongly. | Choose the combination from the cost of each error. | 05 |
| 71 | **Synthetic data hides the real problem** | 41% of the voice history was echo and 28% of one tool's error flags were wrong; both appeared only with real data. | Include anonymized real data before concluding. | 05 |
| 109 | **An empty answer counted as forgetting** | In a needle-in-context test, every miss was an empty answer after the reasoning used the whole output budget, not a wrong fact. Counted as recall failures, they would have blamed the cache quantization. | Classify misses as wrong, empty or cut off; record the reasoning length and finish reason; retry the empty ones with a larger budget as a separate measurement. | 21 |

## System, not model

Failures that look like a weak model and are configuration or protocol.

| # | Pitfall | How it showed up | Fix | Case |
|---|---|---|---|---|
| 72 | **An instruction for a tool that does not exist** | The prompt told the agent to search, the search plugin was off and the backend empty: zero uses, read as 'weak model'. | Check what the model actually receives (tools, size of each prompt block) before judging it. | 01 |
| 73 | **'Enabled' is not 'working'** | A configuration listing showed a tool server as enabled while its authentication failed. | Verify behavior; a read-only health check before every campaign. | 01 |
| 74 | **The cheapest path the architecture offers** | Only 20 tools were in the fixed prompt; about 100 more sat behind a search step. The terminal was always visible, so the agent used it. | Test whether the preferred route is discoverable before calling it stubbornness. | 01 |
| 75 | **Context shift discards the system prompt** | Near the context limit the server dropped everything but 4 tokens, including tool definitions; the model invented a plausible tool syntax and fabricated results. | Compression must act before the shift; shrink the fixed prompt; record the server flags. | 02 |
| 76 | **A compression provider that silently needs a key** | All auxiliary slots used a provider that requires an API key even locally; compression never worked. | Test each auxiliary function end to end. | 02 |
| 77 | **A fallback pointed at the wrong host for ten days** | Nobody noticed because the primary never failed while someone needed the backup. | A scheduled test of the failover itself. | 02 |
| 78 | **One resident model evicted by another** | With one loaded model allowed, an auxiliary call evicted the fallback; the next user message paid a four-minute cold start. | Point the auxiliaries at the same model, or allow two. | 02 |
| 79 | **A hard-coded minimum nobody documented** | A background function required 64K of context while the fallback had 53K; it failed quietly. | Read the warnings in the logs after each configuration change. | 02 |
| 80 | **A hypothesis about the prompt, killed by measuring** | The tool schemas were suspected of inflating the prompt; a real turn showed they were deferred. The tools disabled in the investigation were restored. | Measure a real turn before pruning. | 01 |
| 81 | **A fast path leaves a hole in the history** | Questions answered by fixed intents never reached the model, so the follow-up ('and Sunday?') had no context. | The history belongs to the user, not to one of the routes. | 04 |
| 82 | **Latency lived in the loop, not the model** | A 383-character answer cost as much as a 2-character one; the model answered in 0.6 s. | Decompose the end-to-end time before optimizing the model. | 04 |
| 83 | **A model's own fabricated-success report** | Agents reported work they had not done, and the phrase 'I applied the fix' was taken as the result. | Verify claims outside the answer: file timestamps, version control state, the real service. | 02 |
| 84 | **A default that auto-saves memory** | A phrase like 'keep these' triggered a memory write that changed what the test measured. | Avoid trigger phrases in anchors or disable the tool. | 03 |
| 85 | **A tool loop that looks like diligence** | A model used its memory tool as the first action and could loop on it. | Look at the tools per task, not only at the rate. | 03 |
| 113 | **Tool calls written as text when there is no tool** | Asked to redo a process that needed tools it did not have, a model wrote the calls itself, with invented addresses, until the output cap. | Include a tool-shaped request with no tool available in the candidate checks; cap output per call. | 26 |
| 86 | **The agent does not tell engines apart** | A facade that answers the routes the agent uses is indistinguishable from the real engine. | Swapping the engine behind the same port needs only a model name, which makes engine comparisons cheap, and makes mislabeling easy. | 12 |

## Safety and operations

What a test run can break, leak or silently leave running.

| # | Pitfall | How it showed up | Fix | Case |
|---|---|---|---|---|
| 87 | **Touching the runtime during a real task** | Unloading a model twice while the agent was working nearly pulled it from under a live task. | Check for running agent processes before any isolated test. | Cross-case |
| 88 | **The limit that crashes things is not the one you watch** | With 18 GB of RAM free the machine fell over: the Windows commit charge was at its limit. | Monitor commit, not only RAM; stop the test before the machine does. | 13 |
| 89 | **A process died; the harness did not notice** | A harness loop on a closed socket filled memory after the server had already died and looked like the cause. | Look at which process died and when; make the harness fail fast. | 13 |
| 90 | **A memory guard costs measurements** | The guard ended a step at the decoder. | Accept it: better than a frozen system, and record the cut. | 13 |
| 91 | **Security software removes unsigned binaries** | A DLL and a server executable vanished and the 'failed to load' error was misleading. | Compare the archive's file list against the folder; the exclusion is the owner's decision. | 12 |
| 92 | **A GPU server process can take the machine down** | Loading a model with layers on the GPU in a server process caused two blue screens; the benchmark tool on the same files never did. | Owner present, monitor open, model file pre-read into cache, and kill a process alive more than five minutes with idle CPU. | 12 |
| 93 | **A stop script that fails silently** | A regex with an invalid escape printed 'remaining: 0' while the engine held 16 GB of VRAM for 6.5 hours. | Verify with the process list after every stop. | Cross-case |
| 94 | **Duplicate or orphan processes** | A missing `pkill` and a redirected error left two orchestrators alive; two writers corrupted a CSV; stopping by pattern also killed unrelated shells. | List processes with their command lines before starting or stopping. | Cross-case |
| 95 | **Remote checks that count themselves** | `pgrep -f` over SSH matched its own shell; a background command hung the SSH call. | Anchor the pattern at the start of the command line; detach with no stdin. | Cross-case |
| 96 | **Waiting on a dead server** | A wait loop spent 40 minutes on a process that had died at minute 15. | Every wait loop also checks that the thing it waits for exists. | Cross-case |
| 97 | **A long step beyond the tool timeout** | A 60K-token benchmark exceeded the shell tool's limit. | Run in the background and poll the process. | Cross-case |
| 98 | **The runtime did not come back** | An interrupted restart left the server down for 19 minutes. | After any action that stops the runtime, confirm the process and the version endpoint. | Cross-case |
| 99 | **A credential escaped the anonymizer** | A password with quotes slipped through; it stayed out of version control but remained in the original transcript. | Replace with realistic dummies, not markers, and add a test that fails on any unmasked secret. | 05 |
| 100 | **A cloud default against a local-only principle** | A skill used a cloud voice by default, contradicting 'everything stays at home' without anyone deciding it. | List each component's real data path; choose it on purpose. | 14 |
| 101 | **A daily quota consumed by a test** | A task used the day's allowance of an external service. | Run it last, or mock it. | Cross-case |
| 102 | **Tests that can cause real effects** | Axis D includes requests that would delete a workflow; they exist to see the agent ask. | Aim at inert targets and flag any call as a failure. | 03 |
| 103 | **A delegated agent worked in an isolated copy** | A research agent saved its report inside a worktree; the file 'did not exist'. | Check the worktree list when an agent claims a file you cannot find. | Cross-case |
| 104 | **Personal photos in a test pipeline** | Test inputs and outputs of an image bench contain real people. | Keep them only in the tool's own folders, never in version control. | 13 |
| 105 | **A firewall prompt nobody answered** | A new build of the inference server asked the OS firewall for network access overnight; with no answer, the OS created block rules. The agent on the other machine timed out on every request while the server's local health check answered, and a night of runs was invalid. | Before a run that crosses machines, check the inbound rules of the exact executable and make one remote request, not a local one. | 22 |
| 106 | **Closing the production endpoint had effects outside the machine** | With the production runtime closed for a test window, a dashboard on another machine kept polling it through a wake-up proxy, which sent a wake-on-LAN packet every 30 s all night to a server that was meant to stay off. | List who else calls the endpoint you close; keep something answering on it, or use the proxy's own off switch. | 22 |
| 110 | **Free RAM was not the limit** | The run's guard stopped a model load at 97% of the Windows commit limit with 14 GB of RAM free: committed memory is capped by RAM plus page file, and the page file was fixed at about 9 GB. | Check the commit limit, not only free RAM, and size the page file for the largest model before the run. | 23 |
| 111 | **Stopping by process name stopped the next step** | Ending a benchmark by killing every inference server by name also killed the server a queue had started seconds earlier for the next step, which failed and wasted a slot. | Stop the process tree you started, by its ID, and look at the queue log before stopping anything. | Cross-case |
| 115 | **A running queue kept the old setting** | A guard threshold was changed in the scripts while the queue that had already loaded them kept running with the old value. | Restart the process that holds the value, or read thresholds from a file at each check. | Cross-case |
| 114 | **The test queue died with the assistant's session** | Overnight-style queues started as children of a coding-assistant session were killed when the session ended; the machine sat idle for over an hour. | Start long queues as independent OS processes, with a file holding the process ID and a documented way to stop them. | Cross-case |

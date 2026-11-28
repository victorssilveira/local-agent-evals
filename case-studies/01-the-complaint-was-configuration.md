# 01 — The complaint was configuration, not the model

| | |
|---|---|
| **Track** | Agent |
| **When** | August 2026 |
| **Setup** | Hermes Agent v0.18.2, primary model `gpt-oss:20b` on Ollama 0.32.15 (16 GB AMD GPU), five MCP servers (GitHub, n8n, Supabase, Sentry, Clarity), self-hosted SearXNG |
| **Sample** | Direct inspection of the agent's configuration and fixed prompt; one functional validation after the fix; two later single runs of the agent suite (search-abstention axis, 6 tasks; tool-discovery axis, 5 tasks plus a control) |
| **Confidence** | `high` for the configuration finding (inspected, not inferred); `directional` for the follow-up axis (n = 1) |

## The question

The complaint, in the user's words: *"It is outdated, it barely uses SearXNG, it relies on the provided context even when it would be wise to challenge it and look for other sources, and it uses `gh` in the terminal instead of the GitHub MCP."*

The proposed answer was to replace the model.
A shortlist of candidates was already downloaded, including a fine-tune built specifically for function calling.

## Context

The agent runs with a fixed system prompt of about 17K tokens (identity, user profile, memory, skill index and tool schemas) before the conversation starts.
Its instructions told it, in plain text, to search the web before answering from memory.

## How it was tested

Before measuring any model, the configuration the model actually receives was checked, piece by piece:

1. Is the search service up?
2. Is the search plugin enabled, and does the agent have a backend for it?
3. Which tools are in the prompt the model sees, and how big is each part? (the agent ships a prompt-size report)

The model swap would only be evaluated after the system was known to offer what the instructions asked for.

## Result

| Check | Found |
|---|---|
| Search container | Up, answering in 1 s |
| Search plugin | **Not enabled** |
| Search URL variable | **Not defined** |
| Search backend setting | **Empty** |
| Web toolset | Enabled — the toolset existed, the backend behind it did not |
| System prompt | Told the agent to use SearXNG |

The agent did not use search *little*: it used it **zero** times, because no search tool existed in its tool list.
Logs from May and June showed the plugin registering normally, so this was a **regression**; the suspect is an agent update of about 3,700 commits (v0.17.0 to v0.18.2) five weeks before the check.

The `gh`-instead-of-MCP behavior had a structural cause too.
Only **20 tools** were in the fixed prompt.
The roughly **100 MCP tools** were deferred behind a `tool_search` step, invisible until the model searched for them.
The terminal was one of the 20 always-visible tools.
Calling `gh` was the cheapest path the architecture offered, not stubbornness.

After enabling the plugin and setting the backend, a question that depends on the web (the latest stable Node.js version) made the agent call `web_search` and answer with a real source URL, in two tool calls.
A month later, the search-abstention axis of the agent suite (six questions that need external data) ran against the fallback model, a small Gemma 4 variant with a compression-style system prompt: **6 of 6 took the expected route (3 web search, 2 MCP, 1 terminal), 0 answered from memory**.

## What changed

- The model was **not** replaced. The measured comparison that followed kept `gpt-oss:20b` as primary: it led on latency, generation speed and context ceiling, and tied on quality (the quality suite had saturated and no longer separated the models).
- A read-only **health check** was written. The same session had found eight places where the documentation and the running system disagreed — a plugin "working" that was disabled, an MCP server listed as enabled that failed to connect, model sizes and versions that were wrong. The script now runs before every benchmark, because a result from a half-broken system means nothing.
- "It is outdated" was reframed: every local model has a training cutoff, and a newer model would be outdated too. Only retrieval fixes staleness.

## What it teaches

When an agent misbehaves, check what the model is actually given before judging the model.
An instruction to use a tool that is not in the tool list produces exactly the symptom of a "weak model" — and a model swap would have left the bug in place — and the model it would have replaced led the later comparison on latency, speed and context.
"Enabled" in a configuration listing is not "working"; verify behavior, not settings.

## Limits

- The premise-challenge part of the complaint ("relies on the context even when it should challenge it") was **not** solved by this fix; it became its own test axis, and it remained the weakest behavior measured. See [case 03](03-challenging-a-false-premise-0-of-5.md).
- The follow-up search axis ran once, with six tasks, against the fallback model rather than the primary.
- The tool-discovery issue (`gh` instead of MCP) was explained, not fixed: two months later (an exploratory single run, 28 of 32 tasks, on a newer agent version) the primary model solved all five real tool-discovery tasks through the terminal and never through the MCP, getting only the control item (where the terminal *is* the right route) on the expected path. The same run had it using search in 6 of 6 tasks that needed it.

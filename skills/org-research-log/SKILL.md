---
name: org-research-log
description: Hand off research and technical-idea exchanges to a separate DSPy recorder or answer questions from Vimarsh's Emacs Org research notebook.
---

# Research notebook

During research or technical-idea work, hand off a turn with substantive material using the installed command `~/.local/bin/org-research-log` before the final reply when working in local Codex. This queues a reference to the current local Codex turn and returns immediately. Continue the user's task normally. Skip the handoff when the user marks a passage or chat off the record. A recall-only question needs no capture.

In Claude Code, Antigravity, or another shell-capable agent, run `~/.local/bin/org-research-log submit` with a JSON object on stdin containing four strings: `source` (agent and conversation ID), `turn_id` (stable within that conversation), `user`, and `assistant` (the substantive reply). Pass the text as data with safe quoting. Reuse the identifiers on retry. Skip off-record exchanges.

For Codex the worker waits for the final reply. For submitted exchanges it uses the supplied messages. It reads user text and the final answer, retrieves notebook context, classifies through DSPy using the configured recorder backend, and files accepted observations. Leave all note selection, branch decisions, summaries, and filing to it. A queued turn is pending until its private job file under `~/.local/state/org-research-log` says done. Errors are in the matching log. Run `handoff.py retry` with Python to resume unfinished jobs.

For recall, search `~/org/research-log/note-log.org` for topic names, aliases, dates, and IDs. Read matching daily evidence, paper notes, idea updates, and later corrections. Follow original-entry links backward or search for a parent ID on branch lines to find descendants. Cite the dated source, preserve exact values and conditions, and distinguish inference from recorded fact.


## Recorder backend

The working agent uses the same handoff command for every backend. The default worker uses the signed-in Codex CLI. To use a model or agent served through an OpenAI-compatible Chat Completions API, configure `~/.config/org-research-log/backend.json` with `backend` set to `endpoint`, a `base_url` including the API prefix, and the served `model` ID. The endpoint receives the exchange and notebook context. The worker writes the resulting observations locally.

For bearer authentication, set `bearer_env` to the name of the credential environment variable. For Modal proxy headers, `header_env` maps each required HTTP header to its credential environment variable. Keep credentials outside the skill and dotfiles. The current automatic transcript reader supports local Codex chats. See README.md for installation, model selection and optional local Git history.

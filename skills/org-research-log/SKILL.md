---
name: org-research-log
description: Hand off research and technical-idea exchanges to a separate DSPy recorder or answer questions from Vimarsh's Emacs Org research notebook.
---

# Research notebook

Hand off substantive research turns before replying. Skip recall-only requests and any exchange the user marked off the record. The recorder selects and files the evidence.

- **Local Codex:** run `~/.local/bin/org-research-log`. The worker waits for the completed reply.
- **Other shell-capable agents:** run `~/.local/bin/org-research-log submit`. Supply a JSON object on stdin with `source` (agent and conversation ID), `turn_id`, `user`, and `assistant` (the substantive reply). Pass text as data and reuse the identifiers on retry.

For recall, search `~/org/research-log/note-log.org` using topic names, aliases, dates, and entry IDs. Follow evidence and branch links in either direction. Check later corrections, cite dated sources, and distinguish inference from recorded facts.

See [README.md](README.md) for setup, recorder selection, retries, and notebook history.

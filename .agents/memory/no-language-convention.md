---
name: no-language-convention
description: Recall before proposing or enforcing a rule about which human language agents write in.
metadata:
  type: project
  scope: All repository text written by agents, including memory, plans, documentation, code comments, and commit messages
  status: active
  last_verified: 2026-10-03
---

This project deliberately sets no language convention. Records may be written in any human language, or in a mix of languages.

**Why:** An agent that reads the memory understands an entry whatever languages it mixes, so a language rule would add friction for contributors without making knowledge easier to find. The maintainer weighed a proposed English-only rule and rejected it on these grounds.

**How to apply:** Do not add or enforce a language rule for repository text. Find memories by reading MEMORY.md and the entries themselves rather than by a keyword search in a single language, since a relevant entry may be written in another.

**Evidence:** Maintainer decision on 2026-10-03, replying to a review of AGENTS.md that proposed "Repository artifacts in English": no language convention is needed, because an agent that has read the memory will find what it needs however the languages are mixed, and a restriction would only create extra trouble.

**Recheck when:** Retrieval misses an entry because of the language it is written in, or contributors ask for a shared language.

---
name: This repository is the template source
description: Recall at the start of any task in this repository, and before filling in or changing the placeholder header of AGENTS.md.
metadata:
  type: project
  scope: This repository, the source of the AGENTS.md template; not the projects that adopt it
  status: active
  last_verified: 2026-10-03
---

This repository maintains AGENTS.md as a reusable template: portable engineering instructions and an evidence-backed shared memory convention for coding agents, including Codex and Claude Code. The first two lines of AGENTS.md, the project name and core purpose, are deliberate placeholders for adopting projects to replace; leave them as placeholders here.

**Why:** AGENTS.md is copied into other projects, so anything specific to this repository would travel with every copy. Its header used to name this repository and describe its purpose; the maintainer replaced both with placeholders so that the template ships clean, which leaves memory as the place where this repository's own identity is recorded.

**How to apply:** Treat every edit to AGENTS.md as an edit to the template that adopting projects inherit: keep it general, and keep facts about this repository in memory rather than in the file. Do not fill in the placeholder lines.

**Evidence:** Maintainer request on 2026-10-03 to turn the first two lines into bracketed placeholders because the file is a template; applied in commit 759211b. The previous header is visible in commit 1d0f299.

**Recheck when:** The repository stops serving as the template's source, or AGENTS.md gains a section reserved for this repository's own conventions.

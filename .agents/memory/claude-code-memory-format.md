---
name: Memory format follows Claude Code
description: Recall before changing the memory entry or index format in AGENTS.md, or before adding rules about memory names, file names, or index lines.
metadata:
  type: feedback
  scope: The memory format defined in AGENTS.md and the records under .agents/
  status: active
  last_verified: 2026-10-04
---

The memory format deliberately follows Claude Code's auto-memory format: `name` is the memory's name and may be in any language, the file name is separate and in English, and each index line is `- [Title](file.md) -- hook`. Beyond the project's own additions (the extra metadata fields, the evidence labels, and the shared and `.local` stores), add no further constraints such as slug rules, naming patterns, or required equality between fields.

**Why:** The maintainer modeled the format on Claude Code's so that it stays familiar and light. Restrictions an agent added on top of it in this repository, such as using `name` as the file name, kebab-case slugs, and a sort order, were each rejected and removed.

**How to apply:** Before changing the format, compare it with Claude Code's and keep only the project's established additions. Keep file names in English for compatibility, and let names and content use any language. Some Claude Code versions describe `name` as a kebab-case slug; this project follows the form in which `name` is the memory's name.

**Evidence:** Maintainer statements on 2026-10-04: `name` is the memory's title, not its file name; file names should still be in English, since other names hurt compatibility; and the format follows Claude Code's, without the extra restrictions. Applied in commit 11afa9c.

**Recheck when:** The maintainer changes the format, or Claude Code's memory format changes in a way the project wants to follow.

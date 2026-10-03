---
name: english-punctuation
description: Recall before writing or editing text in AGENTS.md or in the formats it defines, such as MEMORY.md index lines.
metadata:
  type: feedback
  scope: AGENTS.md, which is shared across languages, and the formats it defines
  status: active
  last_verified: 2026-10-03
---

AGENTS.md uses plain English punctuation: a dash is written `--`, never `—`.

**Why:** The maintainer regards `—` as a Chinese typographic habit, and AGENTS.md is meant to serve every language alike, so it keeps to English punctuation.

**How to apply:** Type `--` wherever a dash is needed, including in upstream prompt text and in the MEMORY.md index separator that AGENTS.md defines, and check that `grep -n '—' AGENTS.md` finds nothing before committing.

**Evidence:** Maintainer statements on 2026-10-03, after commit b8a355c had changed two `--` to `—`: first a request to change them back, then the reason, that `—` is a Chinese habit while this file is shared across all languages and therefore uses the English `--`. Commits 3661d87 and 5c80fe3 applied this to AGENTS.md and the memory index.

**Recheck when:** The maintainer changes the punctuation convention, or AGENTS.md comes to include passages in another language whose own punctuation should be kept.

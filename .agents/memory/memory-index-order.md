---
name: Memory index order
description: Recall before reordering MEMORY.md or proposing an ordering rule for memory indexes.
metadata:
  type: feedback
  scope: Memory indexes (MEMORY.md, MEMORY.local.md) and the index rule in AGENTS.md
  status: active
  last_verified: 2026-10-04
---

Memory indexes keep entries in the order they were added, and AGENTS.md deliberately states no ordering rule. Append each new index line at the end; do not sort the index.

**Why:** The maintainer judged chronological order more reasonable than sorting by name, and sorting is awkward when titles or descriptions are written in Chinese. Leaving the order unstated lets the natural append order stand without adding another rule.

**How to apply:** Add new lines at the end of the index. If two branches both append and the merge conflicts at the end of the file, keep both lines.

**Evidence:** Maintainer statement on 2026-10-04, asking to drop the sort-by-name rule because chronological order is more reasonable and sorting Chinese is inconvenient, and to describe the index the way Claude Code's memory system does. Applied in commit 69267ce, which also put the existing index in creation order.

**Recheck when:** The maintainer asks for a different order, or the index grows long enough that finding entries by position becomes a problem.

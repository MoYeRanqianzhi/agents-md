---
name: codex-agents-md-size-limit
description: Recall before growing AGENTS.md or adding nested AGENTS.md files, or when Codex seems to ignore rules near the end of AGENTS.md.
metadata:
  type: project
  scope: Every chain of AGENTS.md files that Codex CLI loads, from the project root to the working directory
  status: active
  last_verified: 2026-10-04
---

Codex CLI reads at most 32,768 bytes of AGENTS.md content, the default `project_doc_max_bytes`, counted across the whole chain of files from the project root to the working directory, and silently drops everything past that point. The size budget in the project_conventions section of AGENTS.md exists because of this limit.

**Why:** Truncation removes the end of the chain first: the closing sections of the root file, or the nested files that follow it. In this repository the end of AGENTS.md holds the memory and mission_and_rigor sections, so an oversized file would leave Codex sessions working without the guidance the project exists to provide, and nothing in the session would reveal it.

**How to apply:** After an edit that grows AGENTS.md, check its size in bytes rather than characters, for example with `wc -c AGENTS.md`; most CJK characters take three bytes in UTF-8, and a CRLF checkout adds one byte per line. Where Codex is installed, run `codex debug prompt-input` from the directory you care about and confirm that the last sentence of the last AGENTS.md in the chain appears in the output. Prefer moving detail into memory over raising `project_doc_max_bytes`, since other contributors' Codex installations use the default.

**Evidence:** Checked on 2026-10-03 with codex-cli 0.160.0, no `project_doc_*` setting in the Codex config, and an empty global `~/.codex/AGENTS.md`, using `codex debug prompt-input`:
- AGENTS.md at commit b39e90c, about 22 KB, loaded completely.
- A synthetic 39,600-byte AGENTS.md of 99-byte numbered lines was cut inside line 331, the line containing byte 32,768; with `-c project_doc_max_bytes=8192` it was cut inside line 83. The prompt input carried no notice of either truncation.
- With a 29,400-byte root AGENTS.md and a 9,800-byte `sub/AGENTS.md`, running from `sub/` loaded the whole root file but only 35 of the nested file's 100 lines, so the chain shares one limit.
- AGENTS.md at commit f47611a, 26,130 bytes, loaded completely, including its last sentence.
- On 2026-10-04, same version and setup: a 48,000-byte AGENTS.md of 18,000 characters, Chinese text in 96-byte lines, was cut inside line 342, as a byte limit predicts; a character limit would have kept all 500 lines.

**Recheck when:** Codex changes how it loads AGENTS.md or changes the default `project_doc_max_bytes`, a contributor depends on a non-default value, or another client with its own size limit becomes a supported target.

---
name: AGENTS.md design direction
description: Recall before adding, restoring, or rewording rules in AGENTS.md, or when asked to shorten it, give models more freedom, or tune it for model strength.
metadata:
  type: feedback
  scope: Revisions to the AGENTS.md template in this repository
  status: active
  last_verified: 2026-12-15
---

AGENTS.md fixes outcomes and boundaries and leaves the method to the agent; it must work for models of every strength, and its memory section is the core. The memory section explains what memory is for and what makes it trustworthy, and fixes the layout and entry format that agents share, but prescribes no procedure: when to read, write, correct, or retire an entry is the agent's to decide. ./.agents/ is open to anything written for agents, such as notes passed between agents, in a structure the agents choose around the fixed paths. The file names no client default to override, such as committing only on request or writing sparse comments.

**Why:** Maintainer statements of 2026-12-15. Citing current research, the maintainer asked for prompts that give models more freedom; named Microsoft's Freehand as a reference that does not fully fit, because this template must also serve weaker models; called the memory system the core of making it work across strengths; asked for the file to be shortened; and named mission_and_rigor as a section that could go. After a draft had added memory procedures and a line overriding the clients' commit default, the maintainer said: state the purpose of memory instead of requiring practices, since prescribing method is a cardinal error that makes agents weaker; and leave client defaults unmentioned, since a user who wants otherwise says so once, while the override confuses agents whose client has no such default. The maintainer then asked for ./.agents/ to be described, as briefly as possible, as the place for anything agents read, such as documents between agents, with its folder structure left to the agents.

**How to apply:** Before adding a rule, ask whether it fixes an outcome or boundary that a weaker model would miss and that neither the code nor every client already provides; write it once, plainly. Explain why a thing matters rather than how to do it. Keep concrete only what agents must share to interoperate: paths, the index line, the frontmatter, and the body labels. Keep firm boundaries: confirmation of risky actions, verification and honest reporting, and memory granting no approval. When a model is seen to regress under this file, restore the specific outcome it missed, not a procedure or an old section.

**Evidence:** The maintainer statements above. Sources read on 2026-12-15 through a summarizing fetch tool, so only summaries or parts of the text were seen:
- Freehand, arXiv 2612.02442 (Microsoft Research): a bash-only harness whose ~200-word prompt describes only the runtime beat Codex, Claude Code, and Gemini CLI on frontier models (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon), by 5.1 points on average at 49% lower cost. On GPT-6 Sol, Claude Sonnet 5.5, and DeepSeek V4.1 Flash the first-party harness led on Terminal-Bench 4 by 5.1 to 6.7 points: "for weaker models these presets are a crutch; for frontier models they become a cage." Permissions, sandboxing, and budgets stay with the host. Prompt, tools, and context handling changed together, so the prompt's own effect is not isolated.
- arXiv 2602.11988: context files did not reliably raise task success (developer-written +2.4%, not significant) and raised cost, up to 19% for developer-written and 20 to 23% for LLM-generated files; agents followed the files closely. The authors advise including only what the codebase does not already provide.
- arXiv 2611.04367: one rule in four wordings. Conditional wording scored below the plain command in all four harness-model pairs, prohibitive wording was lowest on Claude Sonnet 5, and an added reason had no consistent effect. Each style was tested on a single sentence.
- arXiv 2611.26361: "the right amount of memory is a property of the model"; a strong model kept improving with more guidelines, while gpt-oss-120b did better with about 29 selected guidelines than with all 199.
- arXiv 2610.27406, 2505.16067, 2611.07554 (abstracts only): stored abstractions can reproduce their own errors; agents follow retrieved experience; notes from benign work get over-applied, as when a request to stop confirming minor jobs led agents to skip confirmation and verification on high-stakes tasks.

The revision was not compared with v1.0.0 on any model.

**Recheck when:** The maintainer changes direction, a model of any strength is seen skipping memory, verification, or confirmation under this file, or a cited finding is superseded.

# Agents.md

English | [简体中文](README.zh-CN.md)

A portable `AGENTS.md` template for coding agents. It gives agents such as Codex and Claude Code one shared set of engineering instructions, and a plain-Markdown memory that carries what was learned from one session, client, or contributor to the next.

## What it provides

- **Engineering principles.** How to approach tasks, act safely, use tools, communicate, and verify work, written as principles for the agent to apply with judgment rather than as checklists.
- **Shared memory.** A store under `.agents/` that records what was being done, why it was done that way, and what comes next, so a fresh session can continue where the last one stopped. Each entry states its evidence and when it should be rechecked.
- **Shared and local records.** Knowledge meant for every contributor is committed; personal or machine-specific notes are marked `.local` and stay out of git.
- **Git conventions.** Commit each completed increment, prefer Conventional Commits, tag versions as `vMAJOR.MINOR.PATCH`, and keep worktrees in predictable places.

## Using the template

1. Copy `AGENTS.md` to the root of your project.
2. Replace the two placeholder lines at the top with your project's name and core purpose.
3. Review `project_conventions` and adjust it to your project, for example its comment density, version format, and documentation.
4. Add the rules from this repository's `.gitignore` to yours, so that local records and worktrees stay untracked.
5. Start with an empty `.agents/`; agents create records as they learn. The `.agents/` in this repository is its own memory -- a working example of the format, not part of the template.

Codex reads at most 32 KiB of `AGENTS.md` content, counting every `AGENTS.md` from the project root to the working directory, and silently drops the rest. The template keeps itself under 28,000 bytes to leave room for project additions and nested files.

## Memory layout

| Path | Contents |
| --- | --- |
| `.agents/MEMORY.md` | Index of shared memories, one line per entry |
| `.agents/memory/<name>.md` | One durable topic per file, with YAML frontmatter and evidence |
| `.agents/plan/` | Plans for unfinished work, and hypotheses not yet verified |
| `.agents/TODO.md` | Outstanding work, linked to its plans |
| Names with a `.local` segment | Local records, such as `MEMORY.local.md`; ignored by git |

The `memory` section of `AGENTS.md` defines the entry format and how agents recall, write, correct, and retire memories.

## Contributing

`AGENTS.md` is a template, so every change to it reaches the projects that adopt it: keep it general, prefer principles to procedures, and leave out anything specific to one project. Write it in plain ASCII punctuation, with `--` for a dash. Commit messages follow Conventional Commits, and releases are tagged `vMAJOR.MINOR.PATCH`. When either README changes, update the other to match.

## License

Released under the [MIT License](LICENSE).

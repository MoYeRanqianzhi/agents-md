# Agents.md

[English](README.md) | 简体中文

一个可移植的 `AGENTS.md` 模板，面向编码 agent。它为 Codex、Claude Code 等 agent 提供同一套工程指令，以及一个纯 Markdown 的记忆库，让学到的东西能在会话之间、客户端之间、贡献者之间延续下去。

## 提供什么

- **工程原则。** 如何着手任务、安全行事、使用工具、沟通和验证工作，写成供 agent 凭判断运用的原则，而不是清单。
- **共享记忆。** 位于 `.agents/` 下的记忆库，记录之前在做什么、为什么这样做、接下来做什么，让新会话能从上一次停下的地方继续。每条记录都写明依据，以及何时需要重新核实。
- **共享与本地记录。** 面向所有贡献者的知识提交进仓库；个人或特定机器的笔记标记为 `.local`，不进入 git。
- **Git 约定。** 每完成一个增量就提交，推荐 Conventional Commits，版本 tag 采用 `vMAJOR.MINOR.PATCH`，worktree 放在可预期的位置。

## 使用模板

1. 把 `AGENTS.md` 复制到你的项目根目录。
2. 把顶部两行占位符替换为项目名称和核心用途。
3. 检查 `project_conventions`，按项目调整，例如注释密度、版本格式和文档。
4. 把本仓库 `.gitignore` 中的规则加入你的 `.gitignore`，让本地记录和 worktree 不被跟踪。
5. 从空的 `.agents/` 开始，agent 会在工作中逐步创建记录。本仓库的 `.agents/` 是它自己的记忆，可作为格式示例，但不属于模板。

Codex 最多读取 32 KiB 的 `AGENTS.md` 内容（从项目根目录到工作目录的所有 `AGENTS.md` 合计），超出部分会被静默丢弃。模板自身控制在 28,000 字节以内，为项目补充的内容和嵌套文件留出空间。

## 记忆结构

| 路径 | 内容 |
| --- | --- |
| `.agents/MEMORY.md` | 共享记忆的索引，每条一行 |
| `.agents/memory/<name>.md` | 每个文件一个长期主题，含 YAML frontmatter 和依据 |
| `.agents/plan/` | 未完成工作的计划，以及尚未验证的假设 |
| `.agents/TODO.md` | 待办工作，链接到对应的计划 |
| 名称带 `.local` 段的文件 | 本地记录，例如 `MEMORY.local.md`；被 git 忽略 |

`AGENTS.md` 的 `memory` 一节定义了记录格式，以及 agent 如何调取、写入、更正和淘汰记忆。

## 参与贡献

`AGENTS.md` 是模板，对它的每次修改都会影响采用它的项目：保持通用，原则优先于流程，不写只属于某个项目的内容。`AGENTS.md` 使用纯 ASCII 标点，破折号写作 `--`。提交信息遵循 Conventional Commits，发布版本的 tag 采用 `vMAJOR.MINOR.PATCH`。修改任一 README 时，请同步更新另一份。

## 许可证

基于 [MIT 许可证](LICENSE) 发布。

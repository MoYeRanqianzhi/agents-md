# Agents.md

[English](README.md) | 简体中文

墨叶染千枝自用的 `AGENTS.md`，以公开仓库的形式发布。它为 Codex、Claude Code 等编码 agent 提供同一套工程指令，以及一个直接存放在仓库里的纯 Markdown 记忆库。

## 为什么让记忆跟着项目走

Claude Code 内置的记忆只保存在写下它的那台机器上，不在项目里：换设备就会丢失，也无法与其他协作者共享。这里的记忆机制经过长时间实践优化，让记忆跟着项目走。记忆随代码一起提交，无论换到哪台设备都在，每位协作者的 agent 读到的也是同一份记录。

## 如何形成

开头的规则（doing_tasks、actions_safety、tone_and_style 三节）起初取自 Anthropic 公开的 Claude Code 提示词，之后由 Claude 进行微调与优化。其余内容分别经过 GPT Astra 和 Claude Opus 优化，随后由 Claude Fable 全文审查，确认水平达标，审查发现的问题已在 v1.0.0 发布前修复。该版本发布后，Claude Opus 参考近期关于不同强弱的模型如何遵循指令、如何使用记忆的研究，精简了全文：只保留真正重要的结果和边界，做法交给 agent 自己决定。

## 提供什么

- **工程原则。** 如何着手任务、安全行事、沟通和验证工作，写成供 agent 凭判断运用的原则，而不是清单。
- **共享记忆。** 位于 `.agents/` 下的记忆库，记录之前在做什么、为什么这样做、接下来做什么，让新会话能从上一次停下的地方继续。每条记录都写明依据，以及何时需要重新核实。
- **共享与本地记录。** 面向所有贡献者的知识提交进仓库；个人或特定机器的笔记标记为 `.local`，不进入 git。
- **Git 约定。** 每完成一个增量就提交，推荐 Conventional Commits，版本 tag 采用 `vMAJOR.MINOR.PATCH`，worktree 放在可预期的位置。

## 在你的项目中使用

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
| `.agents/memory/*.md` | 每个文件一个长期主题，含 YAML frontmatter 和依据 |
| `.agents/plan/` | 未完成工作的计划，以及尚未验证的假设 |
| `.agents/TODO.md` | 待办工作，链接到对应的计划 |
| 名称带 `.local` 段的文件 | 本地记录，例如 `MEMORY.local.md`；被 git 忽略 |
| `.agents/` 下的其他内容 | 其他写给 agent 看的东西，例如 agent 之间传递的文档，目录结构由 agent 自行安排 |

`AGENTS.md` 的 `memory` 一节说明记忆的用途、怎样的记忆才可信，并定义存放位置和记录格式；何时调取、写入、更正或淘汰记忆，交给 agent 自己判断。

## 参与贡献

`AGENTS.md` 是模板，对它的每次修改都会影响采用它的项目：保持通用，原则优先于流程，不写只属于某个项目的内容。`AGENTS.md` 使用纯 ASCII 标点，破折号写作 `--`。提交信息遵循 Conventional Commits，发布版本的 tag 采用 `vMAJOR.MINOR.PATCH`。修改任一 README 时，请同步更新另一份。

## 许可证

基于 [MIT 许可证](LICENSE) 发布。

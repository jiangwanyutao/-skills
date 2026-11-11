# Agent 记忆与配置路径速查

不同 agent 平台的记忆系统和项目配置文件位置不一样。执行第一步盘点时按你正在使用的平台查这张表。

## Claude Code

| 用途 | 路径 |
|---|---|
| 跨会话记忆(全局) | `~/.claude/projects/<encoded-project-path>/memory/` |
| 记忆索引文件 | `~/.claude/projects/<...>/memory/MEMORY.md` |
| 全局指令 | `~/.claude/CLAUDE.md` |
| 项目级指令 | 项目根 `CLAUDE.md`(可层级嵌套) |
| Skills 目录 | `~/.claude/skills/<name>/SKILL.md` |

记忆文件用 YAML frontmatter:`name`、`description`、`type`(user / feedback / project / reference)。

## OpenAI Codex

| 用途 | 路径 |
|---|---|
| 跨会话指令(全局) | `~/.codex/AGENTS.md` 或 `$CODEX_HOME/AGENTS.md` |
| 项目级指令 | 项目根 `AGENTS.md`(可层级嵌套) |
| 项目级 override | `AGENTS.override.md`(若存在,覆盖同目录 AGENTS.md) |
| Skills 目录 | `~/.agents/skills/<name>/SKILL.md` 或项目内 `.agents/skills/<name>/`（旧路径支持依版本而异） |

Codex 的记忆功能和位置取决于运行环境；先检查当前环境提供的记忆说明和权限，不要假设所有信息都存放在 AGENTS.md。

其他指令文件仅在当前 Codex 配置明确指定为 fallback 时读取。

## OpenClaw

| 用途 | 路径 |
|---|---|
| 用户级 skills | `~/.openclaw/skills/<name>/SKILL.md`（首次运行自动创建） |
| 项目级 skills | `.openclaw/skills/<name>/SKILL.md`（仓库根目录下） |
| Workspace skills | 当前 workspace 的 `skills/` 目录 |

**加载优先级**：workspace > project-agent > personal-agent > managed/local > bundled > extra dirs。同名 skill 高优先级覆盖低优先级。

OpenClaw 的记忆和工作区配置应以当前安装及官方文档为准，不要假设没有独立记忆。frontmatter 支持 `metadata.openclaw` 字段做加载时的 gating（按 OS、环境变量、二进制依赖筛选），但不是 neat-freak 必需的。

## OpenCode

| 用途 | 路径 |
|---|---|
| 全局配置 | `~/.config/opencode/` |
| 项目配置 | `.opencode/` |
| Skills 目录(项目) | `.opencode/skills/`、`.claude/skills/`、`.agents/skills/` |
| Skills 目录(全局) | `~/.config/opencode/skills/`、`~/.claude/skills/`、`~/.agents/skills/` |

OpenCode 支持 Claude 兼容目录和共享的 `.agents/skills/`；实际发现结果取决于版本与配置。OpenClaw 也可发现默认状态下的 `~/.agents/skills/`，具体优先级和符号链接限制以当前版本配置为准。

## Gemini CLI

用户级技能可放在 `~/.gemini/skills/<name>/SKILL.md`；也可能发现共享的 `~/.agents/skills/`。使用 `gemini skills list --all` 检查实际来源和同名冲突。

## 如果当前 agent 没有独立记忆系统

跳过"记忆"那一层,把功夫全花在:
- 项目根 markdown(CLAUDE.md / AGENTS.md / 本平台等价文件)
- README.md
- docs/

仍然是有效的同步——记忆是锦上添花,docs 才是项目知识的最低保障。

## 跨平台共存策略

如果一个项目同时被 Claude Code 用户和 Codex 用户使用,推荐:

- **项目根同时放 `CLAUDE.md` 和 `AGENTS.md`**,内容可以互相 symlink 或在两边维护
- 或者一份内容主文件 + 另一份用一行 `See CLAUDE.md` 跳转
- docs/ 和 README 是平台中立的,不需要分两份

## 其他工具及资料

- GitHub Copilot CLI：参考 [官方技能文档](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)，在会话中用 `/skills list` 和 `/skills info neat-freak` 检查。
- Cursor：参考 [Skills 文档](https://cursor.com/docs/context/skills)，检查当前版本支持的路径和调用方式。
- Gemini CLI：[官方技能文档](https://geminicli.com/docs/cli/skills/) 说明发现、优先级和激活；使用 `gemini skills list --all` 核对。
- OpenCode：[官方技能文档](https://opencode.ai/docs/skills/)；OpenClaw：[技能文档](https://docs.openclaw.ai/tools/skills)。

以上是兼容性线索，路径、优先级和命令可能随版本及配置变化；以运行中的 CLI 和官方文档为准。发现、激活、执行是不同阶段。

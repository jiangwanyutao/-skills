# neat-freak

> 跨平台 Agent Skill — 会话结束后对项目文档和记忆进行洁癖级审查与同步。

## 简介

`neat-freak` 是一个跨平台 Agent Skill，遵循开放 Agent Skill 规范，可在 Claude Code / OpenAI Codex / OpenCode / OpenClaw 通用。

它把你当成**知识库编辑**而不是记录员：审查全局、合并重复、修正过期、删除废弃，让整个项目的文档（CLAUDE.md / README.md / docs/）和 Agent 记忆始终与代码保持一致。

## 触发

以下措辞可帮助 Agent 判断何时使用；是否自动触发取决于 CLI、配置和模型：

- `sync up` / `tidy up docs` / `update memory` / `clean up docs`
- 显式调用技能名称（具体语法因 CLI 而异）
- `同步一下` / `整理文档` / `整理一下` / `更新记忆` / `梳理一下` / `收尾` / `这个阶段做完了` / `新人能直接上手`

## 安装

放进对应 Agent 的 skills 目录即可：

| 平台 | 路径 |
|------|------|
| Claude Code | `~/.claude/skills/neat-freak/` |
| OpenAI Codex | `~/.agents/skills/neat-freak/` |
| OpenClaw | `~/.openclaw/skills/neat-freak/` |
| OpenCode | `~/.config/opencode/skills/neat-freak/`，也支持部分兼容目录 |
| Gemini CLI | `~/.gemini/skills/neat-freak/`，或共享的 `~/.agents/skills/neat-freak/` |

```bash
git clone https://github.com/jiangwanyutao/neat-freak.git ~/.claude/skills/neat-freak
```

详细路径与同步矩阵见 `references/agent-paths.md` 与 `references/sync-matrix.md`。

## 发现与排查

技能是否自动选中由 CLI、权限和模型决定。请先查看实际生效路径；同名副本可能覆盖彼此。更新前检查来源和本地修改，不要直接覆盖。

| CLI | 检查方式 | 状态说明 |
|---|---|---|
| Codex | 查看当前会话技能列表，显式指定 `$neat-freak` | 发现后仍需实际调用验证 |
| Claude Code | 会话中查看技能列表并显式调用 `/neat-freak` | 启动新会话后检查 |
| Gemini CLI | `gemini skills list --all` | 同级 `.agents/skills` 优先于 `.gemini/skills` |
| OpenCode | 检查 `opencode --version`，会话中检查技能工具及权限 | 程序无法启动时先修复 CLI；发现不等于加载 |
| OpenClaw | `openclaw skills info neat-freak` | 检查来源、Ready 状态和运行工作区 |
| GitHub Copilot CLI | 会话中 `/skills list`、`/skills info neat-freak` | 参照官方文档配置路径后实测 |
| Cursor | 检查 Skills 列表并显式调用 | 路径和 CLI 支持依版本而异，需实测 |

诊断时比较同名目录、Git remote、HEAD 和未提交差异；记录实际来源后再决定如何处理。保留已有副本和本地修改。

## 边界

- **整份文件的删除一定会先问你**；文件内部的过期段落由 skill 自行改写删除。
- 全局配置（`~/.claude/CLAUDE.md` 等）只在你明确提出跨项目原则时才动。

## 目录

```
.
├── SKILL.md                    # Skill 主体（含触发规则与执行流程）
├── README.md                   # 本文件
├── LICENSE                     # MIT
└── references/
    ├── agent-paths.md          # 各平台记忆与 skills 目录路径
    └── sync-matrix.md          # 跨 Agent 知识同步矩阵
```

## License

MIT，见 [LICENSE](LICENSE)。

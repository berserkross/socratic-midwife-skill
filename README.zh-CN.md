# socratic-midwife（苏格拉底产婆术）

[English](README.md) | [简体中文](README.zh-CN.md)

一个双模式的苏格拉底追问技能（“产婆术”），面向 Claude Code、Codex 与 DSH。**未经显式调用，它绝不主动出现。**

- **对话模式（默认）**：先复述你的观点与假设，然后只问一个问题，等你回答。
- **结构化模式**：一次输出五段——复述 → 三个最有力的质疑 → 一个你未考虑的视角 → 你没想到的问题 → 一个更精准的问题。
- **反谄媚**：不称赞、不无理由附和、不替你思考。

## 仓库结构

```
socratic-midwife/
  SKILL.md              # 技能正文（唯一事实来源）
  agents/openai.yaml    # Codex 界面元数据 + allow_implicit_invocation: false
  references/
    frameworks.md       # 借鉴了哪些公开技能（均为 MIT）
    examples.md         # 两种模式的完整示例
  tests/cases.md        # 验收 / 回归用例
```

## 快速开始

把 `socratic-midwife/` 整个目录复制到对应宿主的全局技能根：

| 宿主 | 全局技能根 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` 或 `~/.codex/skills/` |
| DSH | `~/.agents/skills/` 或 `<DSH_HOME>/skills/` |
| DeepTutor | system 工作区的 `skills/`（描述匹配触发，无斜杠命令） |

逐宿主的安装、验证与回滚见 [INSTALL.zh-CN.md](INSTALL.zh-CN.md)。

### 调用方式

- Claude Code：`/socratic-midwife <主题>`
- Codex：`$socratic-midwife <主题>`
- DSH：`/socratic-midwife <主题>`
- 结构化模式：追加 `结构化` / `五段` / `structured`。

`disable-model-invocation: true`（CC/DSH）与 `allow_implicit_invocation: false`（Codex）保证模型**不会**自行触发本技能。

## 协议（简版）

1. 复述观点与核心假设（steelman，不强加稻草人）。
2. 只问一个可能改变结论的问题。
3. 根据回答更新复述；指出新出现的含糊或矛盾。
4. 每三轮用两句话小结一次。
5. 收到明确停止指令后，把整个过程压缩成一个更精准的问题。

完整规则见 [SKILL.md](socratic-midwife/SKILL.md)。

## 限制

- 不适用于事实查询、紧急操作、情绪危机，或你明确要求直接给答案的场合。
- 对话模式主动追问上限 7 轮；说“继续”可延长。
- 各宿主排版不同；五段是内容契约，不是排版模板。

## 版本

SemVer，见 [CHANGELOG.md](CHANGELOG.md)。当前 0.1.1。

## 许可

MIT，见 [LICENSE](LICENSE)。

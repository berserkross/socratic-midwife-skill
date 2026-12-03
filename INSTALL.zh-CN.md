# 安装说明

[English](INSTALL.md) | [简体中文](INSTALL.zh-CN.md)

## 开始之前

- 覆盖同名技能前先备份。
- 本技能只接受显式调用；不要把它写进 CLAUDE.md / AGENTS.md 变成每轮常驻。
- 安装过程不触碰任何 API Key、endpoint 或权限。
- 目标版本：0.1.1。

## Claude Code

- 目标：`~/.claude/skills/socratic-midwife/`（Windows：`C:\Users\<你>\.claude\skills\socratic-midwife\`）
- 步骤：
  1. 把整个 `socratic-midwife/` 目录复制过去。
  2. 若未立即出现，执行 `/reload-skills`。
- 验证：`/skills` 中能看到 `socratic-midwife`；输入 `/socratic-midwife 测试` 时只问一个问题。
- 回滚：删除该目录并 `/reload-skills`。
- 备注：`disable-model-invocation: true` 保证它不会被模型自动选中。

## Codex

- 目标：`~/.agents/skills/socratic-midwife/`（推荐，与 DSH 共享）或 `~/.codex/skills/socratic-midwife/`。
- 步骤：
  1. 复制目录。
  2. 新开一个 Codex 会话（或重启 Codex），让技能目录刷新。
- 验证：`$socratic-midwife` 可调用，且只问一个问题。
- 回滚：删除目录。
- 备注：`agents/openai.yaml` 已设 `policy.allow_implicit_invocation: false`，只能通过 `$socratic-midwife` 显式调用。

## DSH

- 目标：`~/.agents/skills/socratic-midwife/`（与 Codex 共享）或 `<DSH_HOME>/skills/socratic-midwife/`。
- 步骤：
  1. 复制目录。
  2. 无需其他操作——DSH 监听技能根目录，实时刷新。
- 验证：`/socratic-midwife 测试` 只问一个问题；未出现时检查技能列表。
- 回滚：删除目录。
- 备注：name 必须是 kebab-case；description 控制在 500 字符以内。

## DeepTutor

- 目标：system 工作区的技能目录 `<DEEPTUTOR_DATA>/data/user/workspaces/<system 工作区 id>/skills/socratic-midwife/`（用 `.runtime/workspaces.sqlite3` 里的 `SELECT id,payload FROM workspaces` 查 kind=system 的那条）。
- 步骤：
  1. 复制整个目录。
  2. DT 实时读取技能目录，无需重启。**不要**设 `always: true`。
- 验证：在 DT 里说 `用苏格拉底追问：<主题>`，应加载技能并只问一个问题。
- 回滚：删除该目录。
- 备注：DT 没有斜杠命令，模型只读 name + description 后自己 `read_skill`，触发强度比硬命令弱一档；description 里要写清“何时用、何时不用”。

## Agent 自安装提示词

> 只把本仓库的 `socratic-midwife` 技能安装到**当前宿主**：将 `socratic-midwife/` 复制到该宿主的全局技能根（见上表），同名目录先备份；不要改动模型 endpoint、凭据、权限或其他技能。复制后验证显式调用可用、且未调用时不会自动触发。若宿主需要重载或重启，告诉我，不要在技能目录以外动手。

## 常见问题

| 现象 | 可能原因 | 处理 |
|---|---|---|
| 技能未出现 | 目录层级不对 | 必须是 `<根>/socratic-midwife/SKILL.md` |
| 模型自动使用 | frontmatter 丢失 | 恢复 `disable-model-invocation` / `allow_implicit_invocation: false` |
| DSH 拒绝加载 | name 非 kebab-case 或 description 超 500 字符 | 修正 frontmatter |
| 一次问多个问题 | 模式混淆 | 说 `对话模式`；技能必须一次一问 |

## 卸载

从各宿主技能根删除该目录，并重载/重启对应宿主。

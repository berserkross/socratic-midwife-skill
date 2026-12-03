# INSTALL

[English](INSTALL.md) | [简体中文](INSTALL.zh-CN.md)

## Before you start

- Back up existing skills before overwriting anything with the same name.
- The skill is explicit-invocation only. Do not add it to a CLAUDE.md/AGENTS.md that forces it on every turn.
- No API keys, endpoints or permissions are touched by this install.
- Target version: 0.1.1.

## Claude Code

- Target: `~/.claude/skills/socratic-midwife/` (Windows: `C:\Users\<you>\.claude\skills\socratic-midwife\`)
- Steps:
  1. Copy the whole `socratic-midwife/` folder there.
  2. Run `/reload-skills` if it does not appear immediately.
- Verify: `/skills` lists `socratic-midwife`; typing `/socratic-midwife 测试` asks exactly one question.
- Rollback: delete the folder and run `/reload-skills`.
- Notes: `disable-model-invocation: true` keeps it out of automatic selection.

## Codex

- Target: `~/.agents/skills/socratic-midwife/` (recommended, shared with DSH) or `~/.codex/skills/socratic-midwife/`.
- Steps:
  1. Copy the folder.
  2. Start a new Codex conversation (or restart Codex) so the skill catalog refreshes.
- Verify: `$socratic-midwife` is accepted and asks one question.
- Rollback: delete the folder.
- Notes: `agents/openai.yaml` sets `policy.allow_implicit_invocation: false`, so the skill is only injected via `$socratic-midwife`.

## DSH

- Target: `~/.agents/skills/socratic-midwife/` (shared with Codex) or `<DSH_HOME>/skills/socratic-midwife/`.
- Steps:
  1. Copy the folder.
  2. Nothing else — DSH watches the skills root and refreshes live.
- Verify: `/socratic-midwife 测试` asks one question. Check the skill list if it does not appear.
- Rollback: delete the folder.
- Notes: name must stay kebab-case; keep `description` under 500 characters.

## DeepTutor

- Target: the system workspace skill catalog: `<DEEPTUTOR_DATA>/data/user/workspaces/<system-workspace-id>/skills/socratic-midwife/` (find the id with `SELECT id,payload FROM workspaces` in `.runtime/workspaces.sqlite3`, kind = system).
- Steps:
  1. Copy the folder.
  2. DT reads the catalog live; no restart needed. Do NOT set `always: true`.
- Verify: in DT say `用苏格拉底追问：<topic>`; it should load the skill and ask one question.
- Rollback: delete the folder.
- Notes: DT has no slash commands. Its model reads only name + description and calls `read_skill`, so triggering is description-based and slightly softer than a hard command. Keep `description` explicit about when to use and when not to.

## Agent self-install prompt

> Install the skill `socratic-midwife` from this repository into **the current harness only**. Copy the `socratic-midwife/` folder to that harness's global skill root (see table above), back up any existing folder with the same name, and do not touch model endpoints, credentials, permissions, or other skills. After copying, verify that explicit invocation works and that the skill does NOT trigger when not invoked. If the harness requires a reload or restart, tell me instead of doing anything outside the skill root.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Skill not listed | Wrong depth/path | Must be `<root>/socratic-midwife/SKILL.md` |
| Model uses it unprompted | Frontmatter lost | Restore `disable-model-invocation` / `allow_implicit_invocation: false` |
| DSH rejects the skill | Name not kebab-case or description > 500 chars | Fix frontmatter |
| Asks several questions at once | Mode confusion | Say `对话模式`; the skill must ask one |

## Uninstall

Delete the skill folder from each harness root and reload/restart that harness.

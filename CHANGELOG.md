# Changelog

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning: SemVer.

## [0.1.0] - 2026-12-02

### Added
- Initial release.
- Dual mode: dialogue (one question at a time, default) and structured (five-part contract).
- Explicit-invocation only: `disable-model-invocation: true` (Claude Code / DSH) and `policy.allow_implicit_invocation: false` (Codex).
- Anti-sycophancy rules, steelman restatement, question-quality checks, explicit exit conditions, 7-round proactive cap.
- References documenting borrowed frameworks (hum-socratic, the-fool, Yuki-CC1006, Wayhhow, LearnPrompt, monikazapisek).
- Acceptance cases in `socratic-midwife/tests/cases.md`.

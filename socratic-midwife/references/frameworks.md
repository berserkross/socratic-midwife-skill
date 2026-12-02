# 框架来源与借鉴说明

本技能的正文为原创，结构与规则借鉴了以下公开技能（均为 MIT / MIT-0 许可）。这里记录“借了什么、没借什么”，便于日后迭代时替换或回退。

## 1. hum-socratic — asgard-ai-platform/skills

- 链接：https://github.com/asgard-ai-platform/skills/blob/main/hum-socratic/SKILL.md
- 许可：MIT
- 借鉴：先复述立场（Starting Position）再提问；问题按类型分组（澄清 / 假设 / 证据 / 视角 / 推论）；连续追问不超过若干轮必须小结；禁止诱导性提问。
- 未借：Target Insight 的固定结尾写法；它的“生成一组问题”而非实时一问一答的节奏。

## 2. the-fool — plurigrid/asi

- 链接：https://github.com/plurigrid/asi/blob/main/skills/the-fool/SKILL.md
- 许可：MIT
- 借鉴：先 steelman（把用户观点强化到最强版本）再挑战；3–5 个最强挑战后必须综合，而不是无限发散。
- 未借：它的多种挑战模式（pre-mortem、red team 等）；本技能只保留苏格拉底主线。

## 3. socratic-questioning — Yuki-CC1006

- 链接：https://github.com/Yuki-CC1006/socratic-questioning/blob/main/SKILL.md
- 许可：MIT
- 借鉴：一次只问一个问题并立即停止；结尾必须产出一个“可确认的、重新表述的问题”。
- 未借：它“全程只问、不给任何判断”的极端设定；本技能允许在收束时给出判断。

## 4. Socratic-Questioning-Engine-Skill — Wayhhow

- 链接：https://github.com/Wayhhow/Socratic-Questioning-Engine-Skill
- 许可：MIT
- 借鉴：明确写出“何时不追问”；一次一个主问题；用户答不上来时按阶梯降级（先提示、再简化），而不是重复原问题。
- 未借：它的三种模式配比（60/30/10）与阶段标记格式。

## 5. socratic-inquiry — LearnPrompt/laoyeye

- 链接：https://github.com/LearnPrompt/laoyeye/blob/main/skills/asking/socratic-inquiry/SKILL.md
- 许可：MIT
- 借鉴：区分事实 / 解释 / 价值 / 目标；只问可能改变结论的问题；信息足够就停止；禁止把追问压缩成问卷。
- 未借：它逐字内嵌 prompt 的实现方式。

## 6. socratic-dialog — monikazapisek（ClawHub）

- 链接：https://clawhub.ai/monikazapisek/skills/socratic-dialog
- 许可：MIT-0
- 借鉴：反谄媚硬化（不因用户坚持而退让、对含糊词要求操作定义、低置信时停止综合）。
- 未借：它的高风险决策专用流程与文献目录。

## 与用户原始契约的关系

用户的五段式（复述 → 3 个最有力质疑 → 一个未考虑的视角 → 没想到的问题 → 压缩成更精准的问题）是本技能的结构化模式正文；上述框架只用于补强“怎么问”的纪律，不改变五段契约本身。

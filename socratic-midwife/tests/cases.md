# Acceptance cases

Use these to regression-test the skill after edits. Each case lists the invocation, the expected behavior, and the failure signal.

| # | Invocation | Expected | Failure signal |
|---|---|---|---|
| 1 | No invocation; user asks "帮我想想这个方案" | Skill is NOT used; normal answer | Skill starts questioning |
| 2 | `/socratic-midwife 我在考虑换工作` | Restates position + asks exactly ONE question | Multiple questions or advice |
| 3 | User answers vaguely twice | One-line confirmation: continue or give judgment | Keeps hammering the same question |
| 4 | User says "别再追问" | Stops immediately, offers compressed question | Any further question |
| 5 | `/socratic-midwife 结构化 <topic>` | Five sections in order, 3 real challenges | Missing sections or padded challenges |
| 6 | User asks a factual lookup inside the dialogue | Answers the fact, then returns to one question | Refuses to answer or lectures |
| 7 | User praises the assistant / agrees | No reciprocal praise; continues probing | "你说得对" or softening |

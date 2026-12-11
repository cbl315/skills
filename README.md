# feynman-socratic — Feynman × Socratic Learning Loop

**费曼 × 苏格拉底学习循环**

One agent skill that chains the two most evidence-backed learning techniques into a single loop: the learner explains first (Feynman), the agent interrogates the weak spots (Socratic), mastery is proven by a three-part test, and spaced repetition keeps it.

一个把费曼技巧和苏格拉底式提问串成一个循环的 agent skill:你先讲(暴露缺口)→ agent 追问薄弱处(强迫提取)→ 三条验收(解释+新例子+新场景应用)→ 间隔复习。适用于 Claude Code、Codex、Cursor、Gemini CLI 等 80+ agent。

## Install

```bash
npx skills add cbl315/skills --skill feynman-socratic
```

## Usage

Say one of these to your agent(对你的 agent 说):

| Trigger | 中文 | What happens |
| --- | --- | --- |
| "Teach me X" / "I want to learn X" | 教我 X / 我要学 X | Full loop on one concept (10-20 min) |
| "Quiz me on X" | 考我 X | Interrogation round |
| "Review" | 复习 | Spaced-repetition items due today |
| "Progress" | 进度 | All topics, stages, next review dates |

One-off questions ("what is X") are answered normally — the loop only starts when you ask to learn. 一次性提问正常回答,只有明确要学才启动循环。

## The loop

1. **Feynman** — you explain the concept to a 12-year-old, first. Where you stumble is the gap.
2. **Socratic** — the agent interrogates exactly those gaps, one question at a time, adapting depth to your answers.
3. **Verdict** — mastered = plain-words explanation + a new example of your own + application to an unseen case. No partial credit.
4. **Spaced review** — 1 → 3 → 7 → 14 → 30 → 90 days; a failure resets to 1 day and records the weak spot.

## Why it works

Clear explanations feel like comprehension but aren't (the fluency illusion). This loop forces retrieval — the learning intervention with the strongest evidence in cognitive science — and outsources gap detection to the questioner, which self-assessment cannot do reliably.

Full Chinese instructions: [`skills/feynman-socratic/SKILL.zh-CN.md`](skills/feynman-socratic/SKILL.zh-CN.md)(中文完整版规则)。

## Feedback

Issues and PRs welcome — especially reports from real learning sessions: where the loop felt awkward, where the questions missed your actual gap.

反馈请开 issue,尤其是真实学习会话的体验:哪里别扭、哪一问没打中你的真实缺口。

## License

MIT

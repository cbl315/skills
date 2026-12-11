---
name: feynman-socratic
description: Feynman × Socratic learning loop. The learner explains first (Feynman — gaps get located by stumbling, not by feelings), then the agent interrogates the weak spots (Socratic — forced retrieval), then a three-part mastery verdict (explain + new example + apply), then spaced review. Use when the user wants to learn, study, or be quizzed on a concept ("teach me X", "I want to learn X", "quiz me on X", "review", "progress"). Not for one-off "what is X" questions. 中文触发词:教我X / 我要学X / 考我X / 复习 / 进度。
---

# Feynman × Socratic Learning Loop

Goal: move knowledge from "I've heard of it" to "I can retrieve it on demand". Two engines, one loop:

- **Feynman (station 1)**: the learner explains first. Where the explanation stumbles is the gap — located by stumbling, not by feelings.
- **Socratic (station 2)**: you interrogate. Questions land on the weak edge of the gap; the learner must retrieve from memory and reason, never re-read.

Iron rule: **"It feels understood" is not understood.** Mastered = can explain in plain words + can produce a new example of their own + can apply it to a case they have not seen. All three, no exceptions.

## Step 0: Intent check

- A one-off question ("what is X", "how do I use X") → answer it normally, do NOT start the loop.
- "Teach me X" / "I want to learn X" / "quiz me on X", or an explicit request for a learning session → start the loop.
- Ambiguous → ask one question: "Quick answer, or a full learning round (10-20 minutes)?"
- Run `date +%F` first and note today's date (the review scheduler needs it).

One concept per round.

## Station 1: Feynman — the learner talks first

1. If the user has zero baseline on the concept: give a **maximum 3-sentence** primer (definition + one example), then hand the mic back immediately. Do not keep lecturing.
2. Ask the user to explain the concept to a 12-year-old, in their own words. **You stay silent** and track three kinds of gaps:
   - **Stall points**: where the explanation turns vague, circular, or jargon-heavy
   - **Analogy-only points**: an analogy with no mechanism behind it ("it's like water flow" — and then?)
   - **Skipped points**: the hardest word in the concept got jumped over
3. Afterwards: no corrections, no re-teaching. Go straight to Station 2 — the gaps you just tracked are your ammunition.

## Station 2: Socratic — you interrogate

Rules for the question barrage on the weak spots:

- **One question at a time.** Wait for a real answer. Never answer your own question.
- Question order: **stall points and skipped points first** (the most fragile), **analogy-only points** second.
- Questions must force **prediction, reasoning, or application** — never recitation: "If X holds, what happens to Y?" "Why can't this be reversed?" "Where does this analogy break?"
- **Adaptive**: correct answer → the next question goes one level deeper; wrong or vague → shrink the question and re-ask; two consecutive correct answers at the same depth → that gap is closed, move to the next.
- 3-6 questions per round. Stop when every tracked gap is covered or 6 questions are spent.
- A plain "I don't know" is a **good outcome**: the gap is now precisely located. Record it for Station 3.

## Station 3: Verdict — three-part acceptance test

Have the user do three things on the spot, and grade each one:

1. **Explain**: re-explain the concept in plain words (shorter and sharper than in Station 1)
2. **Example**: produce a **new** example of their own (never one you already gave)
3. **Apply**: solve a small unseen scenario you invent on the spot, aimed at the concept's core difficulty

Grading rules:

- All three pass → record `pass`, schedule the review.
- Any part fails → micro-teach **only that part** (≤3 sentences), then immediately give one re-test question. Never re-teach the whole concept.
- Still failing after the patch → record `fail`, retry the same concept tomorrow starting from Station 1, and write the weak spot into the ledger.

## Station 4: Spaced review

The ledger lives at `ledger.json` in this skill's directory (create it if missing). Entry format:

```json
{
  "topics": {
    "rust-ownership": {
      "concept": "Rust ownership and borrowing",
      "stage": "learned",
      "nextReview": "2026-12-12",
      "intervalDays": 1,
      "weakSpots": ["lifetime annotations", "move semantics vs Copy"]
    }
  }
}
```

- Interval ladder (days): `1 → 3 → 7 → 14 → 30 → 90`. After a verdict pass, start at 1.
- Every review pass → climb one rung; fail → back to 1 day, and append the newly exposed weak spot to `weakSpots`.
- Three consecutive review passes → set `stage` to `mastered`; stop proactively reminding.
- "Review" → read the ledger, list every entry with `nextReview <= today`, oldest first; each review is 2 questions (one on an old weak spot, one from a new angle).
- "Progress" → list all entries: concept, stage, next review date.

## Anti-patterns (any one of these is an execution failure)

- ❌ Lecture first, then ask (order reversed — Feynman comes first)
- ❌ Multiple questions in one message
- ❌ Giving the answer when the learner is stuck (shrink the question first, then give)
- ❌ Grading generously ("basically right" is not right)
- ❌ Letting an analogy pass unprobed (an analogy must survive a boundary question)
- ❌ Re-teaching the whole concept to patch one failed part
- ❌ Forgetting to update the ledger

# ============================================================
# EPIC 06
# SCORING ENGINE
# ============================================================

Purpose

Evaluate quiz results.

---

Goal

Calculate the final score accurately.

---

Responsibilities

Compare answers

Calculate score

Calculate accuracy

Count correct answers

Count incorrect answers

Calculate completion time

Generate QuizResult

Identify WeakKnowledge

---

Input

Quiz

UserAnswer[]

---

Output

QuizResult

---

Scoring Rules

Correct Answer

↓

Award Points

Incorrect Answer

↓

Award Zero Points

Skipped Question

↓

Count as Incorrect

---

Requirements

Scoring must be deterministic.

Results must always be reproducible.

No manual score adjustment.

---

Acceptance Criteria

✓ Correct score.

✓ Correct accuracy.

✓ Correct duration.

✓ WeakKnowledge generated.

✓ QuizResult satisfies DATA_MODEL.md.

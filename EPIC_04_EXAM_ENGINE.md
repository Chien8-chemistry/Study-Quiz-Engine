# ============================================================
# EPIC 04
# EXAM ENGINE
# ============================================================

Purpose

Build a playable quiz from generated questions.

---

Goal

Create a quiz according to QuizSettings.

---

Responsibilities

Select questions

Filter by lesson

Filter by knowledge source

Filter by difficulty

Randomize order

Calculate total score

Generate Quiz object

---

Input

Question[]

QuizSettings

---

Output

Quiz

---

Selection Priority

1.

Weak Knowledge

↓

2.

Recently Learned Knowledge

↓

3.

Random Knowledge

---

Requirements

No duplicated questions.

Respect question count.

Respect selected lessons.

Respect selected knowledge source.

Respect difficulty settings.

---

Acceptance Criteria

✓ Quiz generated successfully.

✓ Quiz satisfies QuizSettings.

✓ Quiz validates against DATA_MODEL.md.

✓ No duplicated questions.

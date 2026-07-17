# ============================================================
# EPIC 03
# QUESTION ENGINE
# ============================================================

Purpose

Automatically generate quiz questions.

---

Goal

Generate multiple question types from Knowledge.

---

Supported Question Types

Multiple Choice

True / False

Fill in the Blank

Short Answer

Matching

Ordering

---

Responsibilities

Generate questions

Generate distractors

Generate explanations

Generate hints

Estimate difficulty

Prevent duplicates

---

Input

Knowledge[]

QuizSettings

---

Output

Question[]

---

Requirements

Each Question references one Knowledge object.

Questions must be deterministic for identical inputs where appropriate.

Avoid repeated distractors.

Generate meaningful explanations.

---

Acceptance Criteria

✓ Questions generated automatically.

✓ Every Question validates.

✓ Duplicate questions minimized.

✓ Output satisfies DATA_MODEL.md.

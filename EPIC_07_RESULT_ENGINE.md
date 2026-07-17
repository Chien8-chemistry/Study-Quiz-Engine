# ============================================================
# EPIC 07
# RESULT ENGINE
# ============================================================

Purpose

Provide meaningful feedback after every quiz.

---

Goal

Help users understand mistakes and improve learning.

---

Responsibilities

Display final score

Display accuracy

Display statistics

Display answer review

Display explanations

Display weak knowledge summary

Recommend future review

---

Input

QuizResult

Knowledge[]

---

Output

Result View Model

---

Review Content

Question

User Answer

Correct Answer

Explanation

Knowledge Reference

Difficulty

---

Requirements

Every incorrect answer must include an explanation.

Every review must reference its original Knowledge object.

Users must be able to review every question.

---

Acceptance Criteria

✓ Review generated.

✓ Weak knowledge summary displayed.

✓ All explanations available.

✓ Review matches QuizResult.

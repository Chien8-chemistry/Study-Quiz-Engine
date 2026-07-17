# ============================================================
# EPIC 05
# QUIZ ENGINE
# ============================================================

Purpose

Provide the complete quiz playing experience.

---

Goal

Allow users to complete a quiz interactively while recording every answer.

---

Responsibilities

Display questions

Manage quiz session

Record answers

Manage timer

Navigate questions

Submit quiz

Generate UserAnswer objects

Handle unexpected interruptions

---

Input

Quiz

User Interaction

---

Output

UserAnswer[]

---

Requirements

One question displayed at a time.

Answer submission must be immediate.

Users cannot answer the same question twice.

Quiz progress must always be visible.

Remaining time must always be visible.

Session state must be recoverable after accidental page refresh when possible.

---

Acceptance Criteria

✓ Quiz starts successfully.

✓ Every answer is recorded.

✓ Timer functions correctly.

✓ Quiz submits successfully.

✓ UserAnswer satisfies DATA_MODEL.md.

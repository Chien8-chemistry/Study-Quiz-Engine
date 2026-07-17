# ============================================================
# API CONTRACT
# ============================================================

Version: 1.0

Purpose:

Define communication between project modules.

This document describes logical interfaces.

It does not define HTTP endpoints.

---

# Sync Engine

Input

Notion Database

Output

Knowledge[]

---

# Knowledge Engine

Input

Knowledge[]

Output

Normalized Knowledge[]

---

# Question Engine

Input

Knowledge[]

QuizSettings

Output

Question[]

---

# Exam Engine

Input

Question[]

QuizSettings

Output

Quiz

---

# Quiz Engine

Input

Quiz

User Interaction

Output

UserAnswer[]

---

# Scoring Engine

Input

Quiz

UserAnswer[]

Output

QuizResult

---

# Result Engine

Input

QuizResult

Output

Review

Weak Knowledge

Summary

---

# Analytics Engine

Input

QuizResult

History

Output

LearningAnalytics

---

# Rules

Modules communicate only through defined objects.

Modules must never directly access another module's internal state.

All outputs must satisfy DATA_MODEL.md.

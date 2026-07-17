# ============================================================
# PROJECT
# Study Quiz Engine
# ============================================================

Version: 1.0

Status: Active

---

# 1. Vision

Study Quiz Engine is a web application that transforms learning
content stored in Notion into an interactive quiz game.

The project focuses on making post-study review enjoyable,
efficient, and data-driven.

Instead of manually creating quizzes, the system automatically
generates questions from structured knowledge.

---

# 2. Goals

The application must be able to:

• Synchronize knowledge from Notion

• Transform knowledge into structured objects

• Generate questions automatically

• Create configurable quizzes

• Evaluate answers

• Explain incorrect answers

• Track learning history

• Analyze learning weaknesses

• Recommend future review

---

# 3. Scope

Included

✓ Vocabulary

✓ Grammar

✓ Quiz Game

✓ Learning Analytics

✓ Review System

✓ Progress Tracking

Excluded

✗ Manual Question Authoring

✗ Learning Content Editing

✗ Multiplayer

✗ Authentication

✗ Cloud Storage

These features may be added in future versions.

---

# 4. Single Source of Truth

All learning content originates from Notion.

The application must never become the primary location
for editing knowledge.

Knowledge synchronization is one-way:

Notion

↓

Application

Never the reverse.

---

# 5. Project Philosophy

The project follows these principles.

1.

Specification First

Every feature must exist because it is specified.

---

2.

AI First Development

Implementation is primarily performed by AI Coding Agents.

---

3.

Incremental Development

One Epic

↓

One Review

↓

One Approval

↓

Next Epic

---

4.

Separation of Concerns

Every module has one responsibility.

---

5.

Maintainability

Readable code is preferred over clever code.

---

6.

Extensibility

Future learning types should be supported without
rewriting existing architecture.

---

# 6. Core Workflow

Notion

↓

Sync Engine

↓

Knowledge Engine

↓

Question Engine

↓

Exam Engine

↓

Quiz Engine

↓

Scoring Engine

↓

Result Engine

↓

Analytics Engine

---

# 7. Project Success

The project is considered successful when:

• Knowledge synchronization works.

• Questions are generated automatically.

• Quizzes are playable.

• Results are accurate.

• Weak knowledge is detected.

• The user can continuously improve through review.

---

# 8. Non-Goals

The project is NOT intended to become:

• A Learning Management System

• A Note-taking Application

• A Notion Replacement

• A Content Editor

Its only responsibility is learning reinforcement
through quizzes.

---

# 9. References

See:

PRODUCT_RULES.md

BUSINESS_RULES.md

DATA_MODEL.md

DEFINITION_OF_DONE.md

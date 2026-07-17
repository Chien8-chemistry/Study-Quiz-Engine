# ============================================================
# BUSINESS RULES
# ============================================================

Version: 1.0

Purpose:

Define immutable business rules for the Study Quiz Engine.

These rules are mandatory.

Every module must follow them.

Changing these rules changes the product itself.

---

# BR-001

Notion is the Single Source of Truth.

Learning content must only be edited inside Notion.

The application is read-only.

---

# BR-002

Knowledge synchronization is one-way.

Notion

↓

Application

The application must never modify Notion content.

---

# BR-003

Every Knowledge object must originate from Notion.

No manually created Knowledge objects are allowed.

---

# BR-004

Questions are generated automatically.

Manual question authoring is forbidden.

---

# BR-005

Each Question must reference exactly one Knowledge object.

Question

↓

Knowledge

One Question

↓

One Knowledge

---

# BR-006

Each Quiz is generated dynamically.

Pre-built quizzes are not supported.

---

# BR-007

Every completed quiz must produce a QuizResult.

Quiz

↓

QuizResult

This process is mandatory.

---

# BR-008

Every incorrect answer must include an explanation.

Showing only the correct answer is not sufficient.

The review must explain why.

---

# BR-009

Weak Knowledge must be updated after every completed quiz.

Analytics must always reflect the latest performance.

---

# BR-010

Learning history is cumulative.

Past results must never be overwritten.

Each quiz creates one additional history record.

---

# BR-011

Questions inside one quiz should not contain unnecessary duplication.

Prefer knowledge diversity.

---

# BR-012

Difficulty should be determined automatically.

Manual difficulty assignment is not required.

---

# BR-013

Every generated quiz must satisfy QuizSettings.

The engine may never ignore user settings.

---

# BR-014

Every module communicates only through shared objects defined in DATA_MODEL.md.

Internal implementation must remain isolated.

---

# BR-015

Business logic belongs only inside Engine modules.

UI components must never implement business rules.

---

# BR-016

The application must remain usable even when Notion is temporarily unavailable.

Previously synchronized knowledge should remain available.

---

# BR-017

Every generated question must have exactly one correct answer unless the Question Type explicitly supports multiple answers.

---

# BR-018

Every Knowledge object should be reusable.

The same knowledge may generate many different questions.

---

# BR-019

Business Rules have higher priority than Epic specifications.

If an Epic conflicts with a Business Rule,

Business Rule wins.

---

# References

PROJECT.md

PRODUCT_RULES.md

DATA_MODEL.md

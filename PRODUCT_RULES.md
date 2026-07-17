# ============================================================
# PRODUCT RULES
# ============================================================

Version: 1.0

Purpose:

Define how the product should behave.

These rules describe product decisions rather than
technical implementation.

---

# 1. Learning Sources

Supported:

• Vocabulary

• Grammar

• Mixed

The user chooses the knowledge source before
creating a quiz.

---

# 2. Lesson Selection

Users may choose:

• One lesson

• Multiple lessons

• All lessons

If no lesson is selected:

Use all available lessons.

---

# 3. Quiz Configuration

Users can configure:

Question Count

Difficulty

Knowledge Source

Lesson

Time Limit

Question Types

---

# 4. Question Selection Strategy

The engine should prioritize questions
using the following order.

Priority 1

Weak Knowledge

Lowest historical accuracy.

---

Priority 2

Recently Learned Knowledge

Recently synchronized content.

---

Priority 3

Random Knowledge

Remaining knowledge selected randomly.

---

Rules

Avoid duplicate questions.

Prefer knowledge diversity.

Avoid selecting identical concepts repeatedly.

---

# 5. Question Types

Supported

Multiple Choice

True / False

Fill in the Blank

Short Answer

Matching

Ordering

The Question Engine decides which types
are appropriate for each knowledge item.

---

# 6. Difficulty

Supported

Easy

Medium

Hard

Mixed

Difficulty should be determined automatically
by the Question Engine.

It must never require manual classification.

---

# 7. Review Experience

Every completed quiz must provide:

Overall Score

Accuracy

Correct Answers

Incorrect Answers

Time Used

Question Review

Correct Answer

Explanation

Knowledge Reference

Weak Knowledge Summary

---

# 8. Learning Analytics

The application should continuously analyze:

Strong knowledge

Weak knowledge

Frequently incorrect topics

Recently learned topics

Learning trends

---

# 9. Game Experience

The application should feel like
playing a game rather than taking an exam.

Design inspiration:

Kahoot

The application must NOT copy
Kahoot's visual design.

Instead, it should follow similar UX principles.

UX Principles

One question per screen

Large answer cards

Bright accent colors

Clear countdown timer

Immediate interaction

Strong progress feedback

Fast transitions

Minimal unnecessary text

---

# 10. Product Constraints

The application must never:

Require manual question writing.

Require manual answer writing.

Require manual quiz creation.

Require editing knowledge outside Notion.

---

# 11. Future Expansion

The architecture should allow future support for:

Reading

Listening

Flashcards

Learning Paths

Achievements

Daily Challenges

Without major architectural changes.

---

# 12. References

PROJECT.md

BUSINESS_RULES.md

UI_SCREEN_CONTRACTS.md

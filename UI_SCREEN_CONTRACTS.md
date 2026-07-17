# ============================================================
# UI SCREEN CONTRACTS
# ============================================================

Version: 1.0

Purpose:

Define every application screen and its responsibilities.

This document specifies behavior rather than visual implementation.

---

# Design Philosophy

The application should feel like a game.

Inspired by Kahoot.

Not visually identical.

Focus on:

Fast interaction

Large buttons

Minimal text

Strong feedback

Clear progress

---

# Screen 1

Home

Responsibilities

Start Quiz

View History

View Analytics

Settings

---

# Screen 2

Quiz Configuration

Responsibilities

Select Knowledge Source

Vocabulary

Grammar

Mixed

Select Lesson

Select Difficulty

Select Question Count

Select Time Limit

Start Quiz

---

# Screen 3

Quiz

Responsibilities

Display one question at a time.

Show progress.

Show timer.

Accept user answer.

Move to next question.

---

# Screen 4

Quiz Result

Responsibilities

Display

Score

Accuracy

Correct

Wrong

Time

Grade

Weak Knowledge Summary

Buttons

Review Answers

Return Home

Play Again

---

# Screen 5

Answer Review

Responsibilities

Display

Question

User Answer

Correct Answer

Explanation

Knowledge Reference

Navigation

Previous

Next

Finish

---

# Screen 6

Analytics

Responsibilities

Display

Average Score

Accuracy

Recent Lessons

Weak Knowledge

Strong Knowledge

Learning Trend

---

# Screen Rules

One screen

↓

One responsibility

Avoid combining multiple workflows into one page.

---

# User Experience Rules

One question per screen.

Large answer cards.

Immediate interaction.

Visible progress bar.

Countdown timer.

Responsive layout.

Keyboard support.

Fast transitions.

---

# Error States

Display friendly messages for:

No synchronized knowledge

No questions available

Sync failed

Unexpected error

Empty analytics

---

# References

PRODUCT_RULES.md

BUSINESS_RULES.md

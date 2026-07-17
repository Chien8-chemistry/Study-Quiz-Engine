# ============================================================
# DATA MODEL
# ============================================================

Version: 1.0

Purpose:

Define every shared data object used throughout the project.

Every module must use these models.

No module may redefine an existing object.

---

# Object Relationship

Knowledge

↓

Question

↓

Quiz

↓

QuizResult

↓

LearningAnalytics

---

# Knowledge

Represents one learning unit imported from Notion.

Fields

id

Unique identifier.

type

Vocabulary | Grammar

lesson

Lesson identifier.

title

Knowledge title.

content

Structured learning content.

difficulty

Easy | Medium | Hard

tags

Array of tags.

createdAt

Import date.

updatedAt

Last synchronization date.

---

# Question

Represents one generated quiz question.

Fields

id

knowledgeId

type

difficulty

question

options

answer

explanation

hint

tags

Rules

One Question belongs to exactly one Knowledge object.

---

# QuizSettings

Represents quiz configuration.

Fields

knowledgeSource

Vocabulary

Grammar

Mixed

lessonSelection

Single

Multiple

All

questionCount

difficulty

timeLimit

questionTypes

---

# Quiz

Represents one generated quiz.

Fields

id

settings

questions

totalQuestions

totalPoints

createdAt

---

# UserAnswer

Represents one submitted answer.

Fields

questionId

userAnswer

correct

score

duration

---

# QuizResult

Represents the final result.

Fields

quizId

correct

wrong

score

accuracy

duration

answers

weakKnowledge

completedAt

---

# WeakKnowledge

Represents one weak learning topic.

Fields

knowledgeId

wrongCount

accuracy

lastIncorrect

priority

---

# LearningAnalytics

Represents long-term learning statistics.

Fields

totalQuizzes

totalQuestions

averageScore

averageAccuracy

weakKnowledge

strongKnowledge

recentLessons

learningTrend

---

# SyncMetadata

Represents synchronization information.

Fields

lastSync

syncStatus

knowledgeCount

grammarCount

vocabularyCount

errors

---

# Object Ownership

Sync Engine

↓

Knowledge

Question Engine

↓

Question

Exam Engine

↓

Quiz

Quiz Engine

↓

UserAnswer

Scoring Engine

↓

QuizResult

Analytics Engine

↓

LearningAnalytics

---

# References

PROJECT.md

PRODUCT_RULES.md

API_CONTRACT.md

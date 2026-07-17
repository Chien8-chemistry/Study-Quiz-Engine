# ============================================================
# NOTION TEMPLATE SPECIFICATION
# ============================================================

Version: 1.0

Purpose:

Define how learning content is interpreted after being synchronized from Notion.

This document specifies logical structure.

It does not depend on a fixed visual layout.

---

# Supported Databases

Vocabulary Database

Grammar Database

---

# Fundamental Rule

The parser must identify sections based on their semantic meaning.

The parser must never depend on:

- Heading emoji
- Heading order
- Heading level
- Block position
- Page appearance

---

# Knowledge Unit

Each Notion page represents one Knowledge object.

One Page

↓

One Knowledge

---

# Vocabulary Page

Expected information may include:

Overview

Meaning

Word Family

Patterns

Collocations

Examples

TOEIC Notes

Common Mistakes

Tips

Summary

Not every page must contain every section.

---

# Grammar Page

Expected information may include:

Overview

Learning Objectives

Theory

Key Rules

Examples

Common Mistakes

TOEIC Tips

Related Vocabulary

Summary

Not every page must contain every section.

---

# Optional Sections

The parser must support optional sections.

Missing sections must not cause parsing failure.

---

# Unknown Sections

Unknown sections should be ignored unless explicitly supported in future versions.

The parser must never crash because of additional content.

---

# Tables

Tables should be converted into structured data whenever possible.

---

# Lists

Bullet lists

Numbered lists

Checklists

should be preserved as structured content.

---

# Rich Text

Preserve:

Bold

Italic

Underline

Code

Links

Mathematical expressions (if present)

---

# Images

Images are optional.

The current version does not generate quiz questions directly from images.

Image metadata may be preserved for future use.

---

# Internal Links

Related Vocabulary

Related Grammar

Related Lessons

should be preserved whenever possible.

---

# Validation

Every synchronized page should produce exactly one valid Knowledge object.

Invalid pages should be reported.

Synchronization should continue for remaining pages.

---

# Error Handling

One invalid page must never stop the synchronization process.

Errors should be logged.

Processing continues.

---

# References

DATA_MODEL.md

BUSINESS_RULES.md

EPIC_01_NOTION_SYNC.md

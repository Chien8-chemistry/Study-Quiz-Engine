# ============================================================
# EPIC 02
# KNOWLEDGE ENGINE
# ============================================================

Purpose

Transform synchronized data into reusable learning objects.

---

Goal

Normalize every Knowledge object.

Remove parser-specific structures.

Prepare data for Question Engine.

---

Responsibilities

Normalize text

Normalize lists

Normalize tables

Generate tags

Generate lesson metadata

Generate searchable content

Validate Knowledge

---

Input

Knowledge[]

---

Output

Normalized Knowledge[]

---

Requirements

No duplicated Knowledge IDs.

Knowledge must remain immutable.

Support Vocabulary and Grammar equally.

---

Acceptance Criteria

✓ Every Knowledge object is normalized.

✓ Invalid Knowledge is rejected.

✓ Output satisfies DATA_MODEL.md.

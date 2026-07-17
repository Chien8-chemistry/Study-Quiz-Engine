# ============================================================
# PROJECT STRUCTURE
# ============================================================

Version: 1.0

Purpose:

Define the repository structure.

---

Study Quiz Engine

│

├── docs/

Project documentation.

---

├── prompts/

AI prompts.

---

├── templates/

Reusable schemas.

---

├── examples/

Example data.

---

├── public/

Static assets.

---

├── src/

Application source.

│

├── assets/

Images

Fonts

Icons

---

├── components/

Reusable UI components.

---

├── features/

Feature modules.

---

├── pages/

Application screens.

---

├── services/

Business services.

---

├── engines/

Sync Engine

Knowledge Engine

Question Engine

Exam Engine

Quiz Engine

Scoring Engine

Result Engine

Analytics Engine

---

├── hooks/

React hooks.

---

├── store/

Application state.

---

├── types/

Shared TypeScript types.

---

├── utils/

Shared utilities.

---

├── styles/

Global styles.

---

└── tests/

Unit

Integration

E2E

---

# Rules

Business logic belongs inside engines.

UI must never contain business logic.

Shared types belong in types/.

Utilities must remain framework independent.

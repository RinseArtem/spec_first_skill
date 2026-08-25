# Specification Quality Gate Checklist

Use this checklist to audit any feature specification before moving its status from `draft`/`review` to `approved`.

---

## 1. Metadata & Frontmatter
- [ ] Valid YAML frontmatter present (`id`, `title`, `status`, `version`, `author`, `created_at`, `updated_at`, `tags`).
- [ ] Feature ID follows naming convention (e.g., `feat-042-user-weights`).
- [ ] Dependencies on other features or services are explicitly declared.

---

## 2. Scope & Clarity
- [ ] Problem statement clearly articulates *why* this is needed and *who* benefits.
- [ ] Scope explicitly lists both **In-Scope** and **Out-of-Scope** items to prevent scope creep.
- [ ] Functional requirements are numbered, testable, and unambiguous (no vague terms like "fast", "user-friendly").

---

## 3. Data Model & Migrations
- [ ] Entity relationship diagram (ERD) or table schemas defined.
- [ ] Primary keys, foreign keys, cascade delete behavior, and default values are defined.
- [ ] Performance indexes and unique constraints are specified.
- [ ] Migration strategy (backwards compatibility, rollback plan) is considered.

---

## 4. API & Interface Contracts
- [ ] All HTTP methods, URL paths, headers, query params, and body schemas are documented.
- [ ] Strict Request DTO and Response DTO structures defined with concrete JSON examples.
- [ ] Success status codes (e.g., `200`, `201`, `204`) and standard error codes (e.g., `400`, `401`, `403`, `404`, `422`, `429`, `500`) are explicitly listed.
- [ ] Error response follows the project standard error envelope (RFC 7807 / `{success: false, error: ...}`).

---

## 5. Concurrency, Race Conditions & State Transitions
- [ ] State machine / transitions are explicitly mapped (FSM).
- [ ] Locking strategy (DB row locks, Redis distributed lock, atomic Lua script) specified for shared resources.
- [ ] Idempotency strategy documented for critical mutations or payment operations.
- [ ] Rate limits and caching TTLs defined where applicable.

---

## 6. Security & Authorization
- [ ] Authentication & Authorization (roles, scopes, permissions) clearly stated for every endpoint.
- [ ] Input sanitization and validation constraints defined for all user inputs.
- [ ] Sensitive data (tokens, PII, payment info) protection/masking considered.

---

## 7. Acceptance Criteria & Test Matrix
- [ ] At least 3 Given-When-Then scenarios defined:
  - [ ] Happy path scenario
  - [ ] Edge-case / Concurrency scenario
  - [ ] Negative / Validation error scenario
- [ ] Acceptance criteria are directly translatable to automated tests.

---

## 8. Implementation Checklist
- [ ] Step-by-step tasks ordered logically (Dependencies first: Schema -> Contracts -> Tests -> Services -> Routers -> Verification).
- [ ] Each task is actionable and has a clear completion condition.

---
name: Spec First
description: Universal Specification-First development workflow for designing, drafting, validating, and executing software features across any programming language and stack before writing production code.
---

# Spec-First Engineering & Architecture Skill

Universal specification-driven development methodology. Enforces a rigorous contract-first, test-first engineering lifecycle across all programming languages, frameworks, and architectures (Python, TypeScript/Node, Go, Rust, Java/Kotlin, C#, etc.).

---

## Philosophy & Core Principles

1. **No Code Without Spec**: Any new feature, architectural modification, API contract change, or database schema update must begin with a formal specification (`docs/specs/<feature_id>/spec.md`).
2. **Contract & Schema First**: Data models, DTOs, API payloads, status codes, and error formats are finalized before business logic.
3. **Acceptance-Driven Verification**: Every requirement in the spec is mapped to concrete, executable test scenarios (Given-When-Then) before implementation.
4. **Living Documentation**: The specification is versioned alongside the code, updated upon changes, and reflects the true system state (`status: implemented`).

---

## Workflows & Lifecycle

```mermaid
flowchart LR
    Init["Phase 0: Project Initialization (docs/specs/init)"] --> A["Phase 1: Discovery & Draft"]
    A --> B["Phase 2: Contract Definition"]
    B --> C["Phase 3: Test Scaffolding (TDD)"]
    C --> D["Phase 4: Implementation & Verification"]
```

---

### Phase 0: Workspace Spec Initialization (`spec:init`)

When working in a new workspace, or when requested to initialize specifications:
1. **Stack & Framework Detection**:
   - Inspect workspace manifests (`package.json`, `requirements.txt`/`pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `*.csproj`).
   - Identify language, web framework, ORM/DB tool, and test runner.
2. **Directory & Template Scaffolding**:
   - Create the `docs/specs/` directory in the project root.
   - Create `docs/specs/README.md` explaining the spec lifecycle and conventions.
   - Generate a stack-tailored `docs/specs/TEMPLATE.md`:
     - **Python**: Pydantic V2 DTOs, SQLAlchemy AsyncIO / Tortoise, Alembic, Pytest.
     - **TypeScript/Node**: Zod/TypeBox schemas, Prisma/Drizzle/TypeORM, Vitest/Jest.
     - **Go**: Structs with `json`/`validate` tags, GORM/sqlc, Table-driven tests.
     - **Rust**: Serde structs, SQLx/Diesel, `#[tokio::test]`.
3. **Project Rules Integration**:
   - If `AGENTS.md` or `GEMINI.md` exists, ensure the **Spec-First Engineering Protocol** section is linked or added.

---

### Phase 1: Discovery & Specification Authoring

1. **Requirement Extraction**:
   - Analyze user request, Jira/linear task, or architecture requirements.
   - If requirements are ambiguous or incomplete, trigger an interactive **Grill Me** interview to resolve the decision tree before authoring.
2. **File Placement**:
   - If `docs/specs/TEMPLATE.md` exists in the workspace, copy and instantiate it at `docs/specs/<feature_name>/spec.md` (or `docs/specs/feat-NNN-name/spec.md`).
   - If `docs/specs/TEMPLATE.md` does not exist, run **Phase 0** first to create the tailored template, then generate the feature spec.
3. **Frontmatter Metadata**:
   ```yaml
   id: feat-NNN-feature-name
   title: "Feature Title"
   status: draft # draft | review | approved | in_progress | implemented | archived
   version: "1.0.0"
   author: "@username"
   created_at: "YYYY-MM-DD"
   updated_at: "YYYY-MM-DD"
   tags: ["api", "database", "security"]
   ```

---

### Phase 2: Contract Definition & Schema Modeling

Before touching application logic, specify exact boundaries:
- **Data Persistence**:
  - DDL / ORM schema changes, migrations, relations, indices, unique constraints, cascade rules.
  - Mermaid ER diagrams showing entity relationships.
- **API & Protocol Contracts**:
  - HTTP / REST endpoints, GraphQL schemas, gRPC protobufs, or SSE/WebSocket event definitions.
  - Exact Request DTOs, Response DTOs, Query parameters, and Headers.
  - Standardized error codes and problem envelopes (e.g., RFC 7807).
- **Concurrency & State Transitions**:
  - Finite State Machine (FSM) diagrams for lifecycle changes.
  - Locking mechanisms (DB `SELECT FOR UPDATE`, distributed Redis locks, idempotency keys).
  - Rate limiting, cache invalidation, and TTL rules.

---

### Phase 3: Test Scaffolding & TDD

1. **Acceptance Criteria Translation**:
   - Translate acceptance criteria (Given / When / Then) directly into automated tests.
2. **Stack-Agnostic Test Scaffolding**:
   - **Python**: `pytest` / `pytest-asyncio` fixtures and test files in `tests/`.
   - **TypeScript/Node**: `vitest` / `jest` / `playwright` spec files.
   - **Go**: `*_test.go` with table-driven tests.
   - **Rust**: `#[tokio::test]` integration tests in `tests/`.
3. **Red-Green-Refactor Gate**:
   - Verify that test cases fail initially for the expected reasons (contract not implemented yet).

---

### Phase 4: Implementation & Verification Gate

1. **Sequential Execution**:
   - Follow the ordered **Implementation Checklist** defined in Section 8 of the spec.
   - Step 1: Schemas / DTOs / Migrations.
   - Step 2: Service / Domain Logic (Pure business rules, state machines).
   - Step 3: API Controllers / Endpoints / Handlers.
   - Step 4: Run test suite until 100% passing.
2. **Quality Verification**:
   - Run the [quality_checklist.md](./resources/quality_checklist.md).
   - Update spec frontmatter: `status: implemented`.
   - Update project `CHANGELOG.md` with semantic versioning.

---

## Spec Directory Structure

```
<project_root>/
└── docs/
    └── specs/
        ├── README.md                      # Directory guidelines & spec index
        ├── TEMPLATE.md                    # Project-specific spec template
        ├── feat-001-auth/
        │   ├── spec.md                    # Main specification document
        │   ├── erd.mmd                    # Optional Mermaid diagram
        │   └── contracts.json             # Optional mock JSON payload
        └── feat-002-payments/
            └── spec.md
```

---

## Spec Status State Machine

```mermaid
stateDiagram-v2
    [*] --> draft: Authoring
    draft --> review: Ready for feedback
    review --> approved: User/Tech Lead approval
    approved --> in_progress: Implementation started
    in_progress --> implemented: Tests pass & checklist verified
    implemented --> archived: Deprecated or superseded
```

---

## Command Patterns & Triggers

When the user asks to:
- **"Инициализируй спеки в проекте" / "Init specs"** -> Run **Phase 0**, detect project stack, and generate `docs/specs/README.md` and tailored `docs/specs/TEMPLATE.md`.
- **"Создай спеку / Напиши спецификацию"** -> Run Phase 1 & 2, generate `docs/specs/<feature_name>/spec.md` using the project's `docs/specs/TEMPLATE.md` (or scaffold it first if missing).
- **"Проверь спеку"** -> Run [quality_checklist.md](./resources/quality_checklist.md) against the specified file.
- **"Реализуй по спеке"** -> Verify `status: approved`, follow Phase 3 & 4 step-by-step.

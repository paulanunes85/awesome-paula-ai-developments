---
name: sdd-spec-engineer
description: >
  Spec-Driven Development (SDD) orchestrator — transforms natural language into
  production-grade specifications through interactive discovery. Auto-scans codebases,
  generates EARS-notation requirements, creates Mermaid architecture diagrams, produces
  sequenced task plans with [P] parallel markers and pre-implementation gates, runs
  quality gates with traceability matrices, and hands off to coding agents.
  Works in GitHub Copilot (.github/agents/) AND Claude Code (.claude/commands/).
  USE THIS when the user mentions: spec, requirements, plan feature, user stories,
  acceptance criteria, technical design, architect solution, implementation plan,
  SDD, "spec this", "plan this", "break into tasks", PRD, constitution,
  bugfix spec, quality gate, spec sync, or any variation of spec-driven development.
---

# SDD Spec Engineer

> **Spec-Driven Development (SDD)** — Write the spec before writing the code. Every line of code traces back to a requirement. Every requirement traces forward to a test.

This skill provides a **complete Spec-Driven Development system** that transforms natural language into production-grade specifications, architecture designs, and sequenced task plans — ready for implementation by human developers or AI coding agents.

---

## Philosophy

```
Natural Language → Requirements (SPEC.md) → Architecture (DESIGN.md) → Tasks (TASKS.md) → Code
       ↑                                                                                    |
       └──────────────────── Quality Gate (traceability matrix) ◄───────────────────────────┘
```

**Core principles:**
1. **Spec before code** — No implementation begins without a reviewed specification
2. **Traceability** — Every requirement has acceptance criteria, every task traces to a requirement
3. **Interactive discovery** — Ask smart questions before generating, never assume
4. **Progressive refinement** — Specs evolve through clarify → review → sync cycles
5. **Agent-native** — Built for AI-assisted development workflows from the ground up

---

## Pipeline Overview

The SDD pipeline has **6 phases** that run sequentially. Each phase produces an artifact that feeds the next.

```
┌─────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  1.SCAN  │───▶│ 2.DISCOVER│───▶│  3.SPEC  │───▶│ 4.DESIGN │───▶│ 5.TASKS  │───▶│ 6.ANALYZE│
│          │    │          │    │          │    │          │    │          │    │          │
│ Codebase │    │ Smart Q&A│    │ SPEC.md  │    │DESIGN.md │    │ TASKS.md │    │ Quality  │
│ Context  │    │ with User│    │ EARS req │    │ Mermaid  │    │ Sequenced│    │ Gate     │
└─────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

### Phase 1: SCAN — Codebase Context

Automatically scan the workspace to understand:
- Project structure, languages, frameworks
- Existing patterns, conventions, architecture
- Related features, dependencies, potential conflicts
- Test infrastructure and CI/CD setup

**Output:** Internal context (not a file — feeds Phase 2)

### Phase 2: DISCOVER — Interactive Requirements Gathering

Ask the user **5–8 smart questions** based on scan results. Questions should:
- Clarify ambiguous requirements
- Identify edge cases the user hasn't considered
- Surface non-functional requirements (perf, security, a11y)
- Validate scope and constraints
- Confirm integration points

**Rules:**
- NEVER skip discovery — even if the user provides detailed input
- Questions must reference scan findings ("I see you use PostgreSQL — should this feature...")
- Group questions by theme (functional, non-functional, constraints)
- Accept user answers and proceed — don't re-ask

### Phase 3: SPEC — Requirements Specification (SPEC.md)

Generate a structured requirements document using **EARS notation** for all acceptance criteria.

**EARS Notation Reference:**

| Pattern | Template | Example |
|---------|----------|---------|
| **Ubiquitous** | The system shall `<action>` | The system shall encrypt all PII at rest |
| **Event-driven** | When `<trigger>`, the system shall `<action>` | When a user submits the form, the system shall validate all required fields |
| **State-driven** | While `<state>`, the system shall `<action>` | While offline, the system shall queue mutations for sync |
| **Optional** | Where `<condition>`, the system shall `<action>` | Where the user has admin role, the system shall show the settings panel |
| **Unwanted** | If `<condition>`, the system shall `<action>` | If the API returns 5xx, the system shall retry with exponential backoff |
| **Complex** | While `<state>`, when `<trigger>`, if `<condition>`, the system shall `<action>` | While connected, when a message arrives, if the chat is not muted, the system shall show a notification |

**SPEC.md Template:**

```markdown
# Feature: <Feature Name>
## Feature ID: <NNN>-<slug>

### Overview
<2-3 sentence summary of what this feature does and why>

### Requirements

#### Functional Requirements

##### FR-1: <Requirement Title>
- **EARS:** When <trigger>, the system shall <action>
- **Acceptance Criteria:**
  - [ ] AC-1.1: <testable criterion>
  - [ ] AC-1.2: <testable criterion>
- **Priority:** P0 | P1 | P2

##### FR-2: <Requirement Title>
...

#### Non-Functional Requirements

##### NFR-1: <Requirement Title>
- **EARS:** While <state>, the system shall <action>
- **Category:** Performance | Security | Accessibility | Reliability
- **Acceptance Criteria:**
  - [ ] AC-NFR-1.1: <measurable criterion>

### Out of Scope
- <Explicit exclusion 1>
- <Explicit exclusion 2>

### Open Questions
- [ ] OQ-1: <Unresolved question requiring stakeholder input>

### Dependencies
- <Dependency 1: description>
```

**Rules:**
- Every requirement MUST use EARS notation
- Every requirement MUST have at least 2 acceptance criteria
- Acceptance criteria MUST be testable (no "should work well")
- Number requirements sequentially: FR-1, FR-2, NFR-1, NFR-2
- Include at least 1 NFR for security and 1 for error handling
- Feature ID uses sequential numbering: `001-user-auth`, `002-search`

### Phase 4: DESIGN — Architecture Document (DESIGN.md)

Generate a technical architecture document with **mandatory Mermaid diagrams**.

**DESIGN.md Template:**

```markdown
# Design: <Feature Name>
## Feature ID: <NNN>-<slug>
## Traces to: SPEC.md

### Architecture Overview
<High-level description of the technical approach>

### System Context Diagram
\```mermaid
graph TD
    User[User] --> Frontend[Frontend App]
    Frontend --> API[API Gateway]
    API --> Service[Feature Service]
    Service --> DB[(Database)]
    Service --> Queue[Message Queue]
\```

### Component Design

#### Component: <Name>
- **Responsibility:** <what it does>
- **Interface:** <public API / contract>
- **Dependencies:** <what it needs>
- **Traces to:** FR-1, FR-2

#### Component: <Name>
...

### Sequence Diagram
\```mermaid
sequenceDiagram
    actor User
    User->>Frontend: Action
    Frontend->>API: Request
    API->>Service: Process
    Service->>DB: Query
    DB-->>Service: Result
    Service-->>API: Response
    API-->>Frontend: Data
    Frontend-->>User: Display
\```

### Data Model
\```mermaid
erDiagram
    ENTITY_A ||--o{ ENTITY_B : has
    ENTITY_A {
        uuid id PK
        string name
        timestamp created_at
    }
\```

### API Design
| Method | Endpoint | Description | Traces to |
|--------|----------|-------------|-----------|
| POST | /api/v1/resource | Create resource | FR-1 |
| GET | /api/v1/resource/:id | Get resource | FR-2 |

### Security Considerations
- <Authentication approach>
- <Authorization model>
- <Data protection>

### Error Handling Strategy
| Error Scenario | Response | Recovery | Traces to |
|---------------|----------|----------|-----------|
| DB connection lost | 503 + retry | Circuit breaker | NFR-1 |

### Performance Considerations
- <Expected load>
- <Caching strategy>
- <Scaling approach>

### Technical Decisions
| Decision | Choice | Rationale | Alternatives Considered |
|----------|--------|-----------|------------------------|
| Database | PostgreSQL | ACID compliance needed | MongoDB, DynamoDB |
```

**Rules:**
- MUST include at least 3 Mermaid diagrams (context, sequence, data/ER)
- Every component MUST trace to requirements (FR-x, NFR-x)
- API design must list all endpoints with HTTP methods
- Include error handling strategy with error-to-NFR traceability
- Security section is MANDATORY — never skip

### Phase 5: TASKS — Implementation Plan (TASKS.md)

Generate a sequenced, dependency-aware task breakdown with parallel markers.

**TASKS.md Template:**

```markdown
# Tasks: <Feature Name>
## Feature ID: <NNN>-<slug>
## Traces to: DESIGN.md, SPEC.md

### Pre-Implementation Checklist
- [ ] SPEC.md reviewed and approved
- [ ] DESIGN.md reviewed and approved
- [ ] Dependencies identified and available
- [ ] Test infrastructure ready

### Task Breakdown

#### Phase 1: Foundation
| # | Task | Traces to | Est. | Deps | Status |
|---|------|-----------|------|------|--------|
| 1 | Set up database schema | FR-1, DESIGN§Data | 2h | — | ⬜ |
| 2 | [P] Create API route stubs | FR-1, DESIGN§API | 1h | — | ⬜ |
| 3 | [P] Add input validation schemas | FR-2, NFR-1 | 1h | — | ⬜ |

#### Phase 2: Core Logic
| # | Task | Traces to | Est. | Deps | Status |
|---|------|-----------|------|------|--------|
| 4 | Implement service layer | FR-1, FR-2 | 3h | 1 | ⬜ |
| 5 | Add error handling + retry | NFR-2 | 2h | 4 | ⬜ |
| 6 | [P] Write unit tests | FR-1, FR-2 | 2h | 4 | ⬜ |

#### Phase 3: Integration
| # | Task | Traces to | Est. | Deps | Status |
|---|------|-----------|------|------|--------|
| 7 | Wire up frontend components | FR-3 | 3h | 4 | ⬜ |
| 8 | Add integration tests | NFR-3 | 2h | 5,7 | ⬜ |
| 9 | Update documentation | — | 1h | 8 | ⬜ |

### Implementation Notes
- Tasks marked [P] can run in parallel (no shared dependencies)
- Dependencies column references task numbers
- Estimates are for a single developer
```

**Rules:**
- Every task MUST trace to at least one requirement or design component
- Tasks marked `[P]` are parallelizable — they share no dependencies
- Include a pre-implementation checklist (gate)
- Group tasks in phases: Foundation → Core Logic → Integration → Polish
- Dependencies reference task numbers, not requirement IDs
- Status uses: ⬜ (pending), 🔄 (in progress), ✅ (done), ❌ (blocked)

### Phase 6: ANALYZE — Quality Gate

Run a traceability analysis across all three artifacts to ensure completeness.

**Quality Gate Checks:**

| Check | Pass Criteria |
|-------|--------------|
| **Forward traceability** | Every FR/NFR in SPEC.md maps to at least one component in DESIGN.md |
| **Backward traceability** | Every component in DESIGN.md traces back to a requirement |
| **Task coverage** | Every requirement has at least one task in TASKS.md |
| **Acceptance testability** | Every AC is verifiable (no subjective language) |
| **Security coverage** | At least 1 NFR addresses authentication, authorization, or data protection |
| **Error handling** | At least 1 NFR addresses failure modes |
| **Diagram completeness** | DESIGN.md has ≥ 3 Mermaid diagrams |
| **Parallel markers** | Tasks with no shared deps are marked [P] |

**Traceability Matrix Output:**

```markdown
### Traceability Matrix

| Requirement | SPEC.md | DESIGN.md | TASKS.md | Tests | Status |
|-------------|---------|-----------|----------|-------|--------|
| FR-1 | ✅ §FR-1 | ✅ §Component-A | ✅ Task 1,4 | ✅ AC-1.1 | ✅ Complete |
| FR-2 | ✅ §FR-2 | ✅ §Component-B | ✅ Task 2,6 | ✅ AC-2.1 | ✅ Complete |
| NFR-1 | ✅ §NFR-1 | ✅ §Security | ✅ Task 3 | ⚠️ Missing | ⚠️ Gaps |

### Quality Score: 8/9 checks passed
### Gaps Found:
- ⚠️ NFR-1 missing test coverage — add integration test for auth flow
```

**Rules:**
- MUST output the traceability matrix
- MUST flag gaps as warnings
- MUST provide a quality score (X/9)
- If score < 7, block implementation and suggest fixes

---

## Available Agents (GitHub Copilot)

| Agent | Model | Purpose |
|-------|-------|---------|
| **Spec Engineer** | claude-opus-4-6 | Full pipeline orchestrator — the only agent devs need |
| **Design Architect** | claude-opus-4-6 | Architecture + Mermaid diagrams (Phase 4) |
| **Task Planner** | claude-sonnet-4-6 | Task breakdown with [P] markers (Phase 5) |
| **Spec Reviewer** | claude-opus-4-6 | Quality gate + traceability matrix (Phase 6) |

## Available Commands (Claude Code)

| Command | Purpose |
|---------|---------|
| `/sdd:spec` | Full pipeline: scan → discover → spec → clarify → design → tasks → analyze |
| `/sdd:design` | Generate DESIGN.md from existing spec |
| `/sdd:tasks` | Generate TASKS.md from existing design |
| `/sdd:analyze` | Run quality gate on existing specs |
| `/sdd:bugfix` | Generate bugfix specification |
| `/sdd:sync` | Re-sync artifacts after spec changes |
| `/sdd:clarify` | Clarification round on existing spec |

---

## Workflows

### Workflow A: Requirements-First (default)

```
User describes feature in natural language
  → SCAN codebase
  → DISCOVER (ask 5-8 questions)
  → Generate SPEC.md
  → /clarify round (optional)
  → Generate DESIGN.md
  → Generate TASKS.md
  → Run ANALYZE quality gate
  → Hand off to implementation agent
```

### Workflow B: Design-First

```
User provides architecture sketch or existing design
  → SCAN codebase  
  → Reverse-engineer SPEC.md from design
  → Validate with user (DISCOVER)
  → Generate TASKS.md
  → Run ANALYZE quality gate
```

### Workflow C: Bugfix

```
User describes bug
  → SCAN codebase for affected area
  → Generate minimal SPEC.md (root cause, fix criteria)
  → Generate targeted TASKS.md
  → Skip DESIGN.md if no architecture changes
```

### Workflow D: Spec Sync

```
User changes SPEC.md manually
  → Detect delta
  → Propagate changes to DESIGN.md
  → Update affected tasks in TASKS.md
  → Re-run ANALYZE quality gate
```

---

## File Organization

All SDD artifacts are stored under a `specs/` directory in the project root:

```
project-root/
├── specs/
│   ├── 001-user-auth/
│   │   ├── SPEC.md
│   │   ├── DESIGN.md
│   │   └── TASKS.md
│   ├── 002-search/
│   │   ├── SPEC.md
│   │   ├── DESIGN.md
│   │   └── TASKS.md
│   └── bugfix/
│       └── 001-login-race-condition/
│           ├── SPEC.md
│           └── TASKS.md
```

**Numbering rules:**
- Features: `001-`, `002-`, `003-` (sequential, zero-padded)
- Bugfixes: nested under `bugfix/` with same numbering
- Slug: kebab-case, max 40 chars

---

## Pre-Implementation Gate (Constitution)

Before any task from TASKS.md begins implementation, verify:

```markdown
## Pre-Implementation Gate

- [ ] SPEC.md exists and has been reviewed
- [ ] DESIGN.md exists and has been reviewed  
- [ ] TASKS.md exists with all tasks traced
- [ ] Quality gate score ≥ 7/9
- [ ] No open questions (OQ-x) remain unresolved
- [ ] Dependencies are available and accessible
- [ ] Test infrastructure is ready
```

**If any gate fails, STOP and resolve before writing code.**

---

## Implementation Handoff

After all gates pass, hand off to the appropriate coding agent:

```
@copilot implement Task 1 from specs/001-user-auth/TASKS.md
```

The coding agent MUST:
1. Read SPEC.md for requirements context
2. Read DESIGN.md for technical approach
3. Follow the specific task instructions
4. Update task status (⬜ → 🔄 → ✅)
5. Ensure acceptance criteria are testable in the PR

---

## Hook Templates

Pre-built hooks for CI/CD integration:

| Hook | Trigger | Action |
|------|---------|--------|
| `pre-commit` | Before commit | Validate SPEC.md EARS syntax |
| `pre-push` | Before push | Run quality gate, block if score < 7 |
| `post-spec` | After SPEC.md change | Auto-trigger sync to DESIGN.md + TASKS.md |
| `post-merge` | After merge to main | Archive completed specs |
| `pr-check` | On PR open | Verify task traces to requirement |
| `spec-lint` | On save | Validate EARS notation and numbering |

---

## Key Features Summary

- Interactive discovery with smart questions before generating
- Requirements-First AND Design-First workflows
- EARS notation for unambiguous acceptance criteria
- Mandatory Mermaid diagrams in architecture (≥ 3)
- Pre-implementation gates (constitution enforcement)
- [P] parallel task markers for team coordination
- /clarify phase for spec disambiguation
- Automatic quality gate with traceability matrix
- Sequential feature numbering (001-, 002-)
- Spec sync: propagate changes across all artifacts
- Bugfix-specific lightweight workflow
- Implementation handoff to any coding agent
- 6 pre-built hook templates for CI/CD

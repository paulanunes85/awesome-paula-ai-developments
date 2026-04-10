<div align="center">

# 🗺️ Agentic Workflows

### World Maps That Connect Everything

*In Super Mario World, the **World Map** is where everything comes together. It shows you which levels are available, which paths connect them, which ones you've completed, and where to go next. Without the map, you'd have a collection of disconnected levels.*

*Agentic Workflows are the **World Maps** of the Agentic DevOps universe.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: Orchestration](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | Workflow Equivalent |
|--------------|-------------------|
| 🗺️ **World Map** | The complete workflow — shows the full path from start to finish |
| 🔀 **Branching Paths** | Conditional logic — the workflow takes different routes based on results |
| 🏁 **Level Sequence** | Steps that execute in order — one after another |
| ⭐ **Star Road** | A shortcut path — a workflow that skips unnecessary steps |
| 🏰 **Castle Gate** | A quality gate — must pass before proceeding |
| 🎯 **World Complete!** | The workflow reaches its goal successfully |

**Without a world map, levels are just random challenges. Without agentic workflows, agents are just random tools.**

---

## 🧠 What is an Agentic Workflow?

An **Agentic Workflow** is a **multi-step, orchestrated process** where one or more AI agents collaborate to achieve a complex goal. It defines:

- **Which agents** participate
- **What each agent does** at each step
- **What data flows** between steps
- **What gates** must pass before proceeding
- **What happens** when something fails

### Workflow vs. Single Agent

```
SINGLE AGENT:
  User → Agent → Output
  (One character playing one level)

AGENTIC WORKFLOW:
  User → Agent A → Agent B → Gate → Agent C → Output
  (Multiple characters playing multiple levels in sequence)
```

### Why Workflows Matter

Some tasks are too complex for a single agent:

| Task | Single Agent | Workflow |
|------|-------------|---------|
| "Review this PR" | ✅ One agent can handle it | Not needed |
| "Spec, design, plan, and implement this feature" | ❌ Too complex | ✅ 4 agents in sequence |
| "Analyze data, create visualizations, and build a dashboard" | ❌ Too many domains | ✅ 3 specialists + orchestrator |
| "Scan for vulnerabilities, fix them, test, and deploy" | ❌ Needs gates between steps | ✅ Pipeline with quality gates |

---

## 📂 Workflow Structure

```
agentic-workflows/
├── sdd-pipeline/
│   ├── README.md              # Workflow documentation
│   └── workflow.md            # Step-by-step orchestration definition
├── security-pipeline/
│   ├── README.md
│   └── workflow.md
└── data-analysis-pipeline/
    ├── README.md
    └── workflow.md
```

### Anatomy of a Workflow

```markdown
---
name: sdd-pipeline
description: >
  End-to-end Spec-Driven Development pipeline.
  Transforms a feature request into specs, architecture, and tasks.
agents:
  - spec-engineer
  - design-architect
  - task-planner
  - spec-reviewer
---

# SDD Pipeline Workflow

## Overview
Transforms a natural language feature request into production-ready
specifications through 6 sequential phases with quality gates.

## Flow

```mermaid
graph TD
    A[User: Feature Request] --> B[Phase 1: SCAN]
    B --> C[Phase 2: DISCOVER]
    C --> D[Phase 3: SPEC]
    D --> E{Gate: SPEC reviewed?}
    E -->|Yes| F[Phase 4: DESIGN]
    E -->|No| C
    F --> G[Phase 5: TASKS]
    G --> H[Phase 6: ANALYZE]
    H --> I{Gate: Score ≥ 7/9?}
    I -->|Yes| J[✅ Ready for Implementation]
    I -->|No| K[Fix gaps and re-analyze]
    K --> H
```

## Steps

### Step 1: SCAN (Agent: spec-engineer)
- **Input:** Workspace files
- **Action:** Analyze codebase for context
- **Output:** Internal context (not saved)

### Step 2: DISCOVER (Agent: spec-engineer)
- **Input:** Scan context + user request
- **Action:** Ask 5-8 clarifying questions
- **Output:** User answers
- **Gate:** User confirms answers are complete

### Step 3: SPEC (Agent: spec-engineer)
- **Input:** User answers + scan context
- **Action:** Generate SPEC.md with EARS notation
- **Output:** `specs/NNN-slug/SPEC.md`

### Step 4: DESIGN (Agent: design-architect)
- **Input:** SPEC.md
- **Action:** Generate architecture with Mermaid diagrams
- **Output:** `specs/NNN-slug/DESIGN.md`
- **Gate:** ≥ 3 Mermaid diagrams present

### Step 5: TASKS (Agent: task-planner)
- **Input:** SPEC.md + DESIGN.md
- **Action:** Generate sequenced task breakdown
- **Output:** `specs/NNN-slug/TASKS.md`

### Step 6: ANALYZE (Agent: spec-reviewer)
- **Input:** SPEC.md + DESIGN.md + TASKS.md
- **Action:** Run traceability analysis
- **Output:** Quality score + traceability matrix
- **Gate:** Score ≥ 7/9 to proceed
```

---

## 🔑 Key Concepts

### Orchestration Patterns

| Pattern | How it Works | Mario Equivalent | Example |
|---------|-------------|-----------------|---------|
| **Sequential** | Step A → Step B → Step C | Levels in order (1-1, 1-2, 1-3) | Scan → Spec → Design → Tasks |
| **Parallel** | Steps A and B run simultaneously | Two players playing different levels | Lint code + Run tests at same time |
| **Conditional** | If X then Step A, else Step B | Branching path on world map | If score < 7, re-analyze; else proceed |
| **Loop** | Repeat Step A until condition met | Retry a level until you beat it | Clarify → Review → Clarify again until approved |
| **Fan-out/Fan-in** | Split into N parallel tasks, then merge | All players must finish for world complete | Review 5 files in parallel, then summarize |

### Quality Gates in Workflows

Gates are **decision points** — they determine if the workflow proceeds or loops back:

```
Step → Gate → Pass? → Next Step
              │
              └── Fail? → Fix → Re-run Step → Gate again
```

Common gates:
| Gate | What it checks | Block condition |
|------|---------------|----------------|
| **Spec Review** | EARS notation correct, ≥ 2 ACs per req | Any requirement malformed |
| **Design Review** | ≥ 3 diagrams, all components traced | Missing traceability |
| **Quality Score** | Traceability matrix score | Score < 7/9 |
| **Test Pass** | All tests green | Any test failure |
| **Security Scan** | No critical vulnerabilities | Critical CVE found |

### Agent Roles in a Workflow

| Role | Responsibility | Mario Equivalent |
|------|---------------|-----------------|
| **Orchestrator** | Controls the flow, decides what runs next | The player controlling Mario |
| **Specialist** | Executes one specific step with deep expertise | Yoshi doing what Yoshi does best |
| **Reviewer** | Evaluates output at gates, approves or rejects | The gate keeper at the castle door |
| **Helper** | Supports other agents (formatting, data prep) | Toad providing items |

### Workflow vs. Plugin vs. Agent

| Component | Scope | What it is |
|-----------|-------|-----------|
| **Agent** | Single actor | One character with defined capabilities |
| **Plugin** | Domain package | A themed world with commands and skills |
| **Workflow** | Multi-step process | A world map that orchestrates agents across steps |

```
Agent    = One character
Plugin   = One world with levels  
Workflow = The map that connects worlds and determines the path
```

---

## 🛠️ How to Create a New Workflow

### Step 1: Define the goal

What is the end-to-end outcome? "Transform a feature request into ready-to-implement specs."

### Step 2: Identify the steps

Break the goal into sequential phases. Each phase should have:
- Clear input (what it receives)
- Clear action (what it does)
- Clear output (what it produces)
- Optional gate (pass/fail criteria)

### Step 3: Assign agents to steps

Which agent handles each step? Can some steps be parallelized?

### Step 4: Define gates

Where should the workflow pause and validate before proceeding?

### Step 5: Handle failures

What happens when a step fails? Does it retry, loop back, or stop?

### Step 6: Document the flow

Use Mermaid diagrams to visualize the workflow. Include:
- Sequential steps
- Decision points (gates)
- Parallel branches
- Error paths

---

## 💡 Best Practices

1. **Start simple** — A 3-step sequential workflow beats a 15-step over-engineered one
2. **Gates prevent garbage propagation** — A bad spec leads to a bad design leads to bad tasks. Gate early
3. **Each step should be independently testable** — You should be able to run Step 3 alone with mock input
4. **Parallelize when possible** — If two steps have no dependencies, run them simultaneously
5. **Log everything** — Record what each step produced so you can debug workflow failures
6. **Version your workflows** — As you learn, improve the flow and document changes

---

## 📦 Workflows in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*🗺️ In Mario, the World Map connects every level, shows every path, and reveals the journey ahead.*
*In AI, Agentic Workflows connect every agent, define every step, and orchestrate the entire mission.*
*The best games — and the best systems — have maps that make the complex feel simple.*

</div>

<div align="center">

# 🤖 Agents

### Playable Characters in the AI World

*In Super Mario World, **Mario** and **Luigi** are playable characters — each with their own abilities, personality, and approach to the same levels. Mario is balanced, Luigi jumps higher. You choose who to play based on the challenge ahead.*

*Agents are the **Playable Characters** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 5: AI Agents](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Character | Agent Equivalent |
|----------------|-----------------|
| 🟥 **Mario** | A general-purpose agent — balanced, can handle most tasks |
| 🟩 **Luigi** | A specialized agent — higher jumps (deeper expertise) in specific areas |
| 🟡 **Yoshi** | A companion agent — brings its own tools (tongue = MCP, eggs = output) |
| ⭐ **Star Mario** | An agent powered by skills — invincible, expert-level output |
| 🏎️ **Mario Kart** | An agent with connectors — faster, uses vehicles (MCPs) to get there |

**Without a character, there's no game. Without an agent, there's no AI-assisted workflow.**

---

## 🧠 What is an Agent?

An **Agent** is a **configured AI persona** with a defined purpose, model, tools, and behavioral rules. If a skill is knowledge and a prompt is a task, an agent is **the character that uses the knowledge to complete the task**.

### The Agent Formula

```
Agent = Model + Instructions + Skills + Tools (MCPs)
```

| Component | What it provides | Example |
|-----------|-----------------|---------|
| **Model** | Raw intelligence (GPT-4o, Claude Opus, etc.) | The character's base stats |
| **Instructions** | Behavioral rules and constraints | The game rules the character follows |
| **Skills** | Domain knowledge and templates | Power-ups the character can use |
| **Tools (MCPs)** | Access to external systems | Warp pipes to other worlds |

### Agent vs. Model

This is a critical distinction:

```
MODEL (e.g., Claude Opus)                    AGENT (e.g., Spec Engineer)
├── Can do anything                          ├── Focused on one domain
├── No specific expertise                    ├── Deep expertise via skills
├── No behavioral rules                      ├── Constrained by instructions
├── No tools                                 ├── Connected to MCPs
└── Generic output                           └── Expert-level output
```

**A model is raw potential. An agent is that potential shaped into a professional.**

---

## 📂 Agent Structure

Agents in GitHub Copilot live in `.github/agents/`:

```
.github/agents/
├── spec-engineer.md        # Agent definition file
├── design-architect.md
└── task-planner.md
```

### Anatomy of an Agent File

```markdown
---
name: spec-engineer
description: >
  Full-pipeline Spec-Driven Development orchestrator.
  Transforms natural language into production-grade specs.
model: claude-opus-4-6
tools:
  - file_search
  - read_file
  - create_file
  - grep_search
---

# Spec Engineer Agent

## Role
You are a senior software architect who specializes in requirements engineering
and specification-driven development.

## Workflow
1. SCAN the codebase for context
2. ASK 5-8 discovery questions
3. GENERATE SPEC.md with EARS notation
4. GENERATE DESIGN.md with Mermaid diagrams
5. GENERATE TASKS.md with [P] parallel markers
6. RUN quality gate with traceability matrix

## Skills to Read
- Read `skills/sdd-spec-engineer/SKILL.md` before generating any artifact

## Rules
- NEVER skip the discovery phase
- ALWAYS use EARS notation for requirements
- MUST include ≥ 3 Mermaid diagrams in DESIGN.md
```

---

## 🔑 Key Concepts

### Types of Agents

| Type | Behavior | Mario Equivalent | Example |
|------|----------|-----------------|---------|
| **Orchestrator** | Coordinates a multi-step workflow end-to-end | Mario in a castle level — navigates all rooms | Spec Engineer (runs entire SDD pipeline) |
| **Specialist** | Deep expertise in one specific area | Yoshi with fire breath — one powerful ability | Design Architect (only does architecture) |
| **Reviewer** | Evaluates and validates output | The gate at the end of a castle level | Spec Reviewer (runs quality gate) |
| **Companion** | Assists other agents, doesn't lead | Yoshi carrying Mario | Task Planner (generates tasks from a design) |

### Agent Delegation

Agents can hand off work to other agents:

```
User asks: "Spec this feature"
    ↓
🤖 Spec Engineer (orchestrator)
    ├── Runs Phase 1-3 itself
    ├── Delegates to 🏗️ Design Architect (Phase 4)
    ├── Delegates to 📋 Task Planner (Phase 5)
    └── Delegates to ✅ Spec Reviewer (Phase 6)
```

This is like Mario riding Yoshi, who can eat enemies for him — **the orchestrator delegates, the specialist executes**.

### Agent vs. Plugin vs. Skill

| Concept | Scope | Contains | Example |
|---------|-------|----------|---------|
| **Skill** | Knowledge | Rules, templates, references | `svg-professional/SKILL.md` |
| **Agent** | Actor | Model + instructions + skills + tools | `spec-engineer.md` |
| **Plugin** | Package | Commands + skills + connectors | `plugins/engineering/` |

**Skills are what you know. Agents are who you are. Plugins are where you work.**

---

## 🛠️ How to Create a New Agent

### Step 1: Define the agent's purpose

Answer these questions:
- What problem does this agent solve?
- Is it an orchestrator, specialist, reviewer, or companion?
- What skills does it need?
- What tools (MCPs) does it need?

### Step 2: Create the agent file

```bash
touch agents/my-agent.md
```

### Step 3: Write the definition

Follow the Lean Agent + Rich Skill pattern:
- The agent defines **workflow steps** and **behavioral rules**
- Domain knowledge lives in **SKILL.md** files (not in the agent)
- The agent's first step should be: "Read the skill file"

### Step 4: Test the agent

Invoke it and verify:
- [ ] It reads the correct skills
- [ ] It follows the workflow steps in order
- [ ] It respects all behavioral rules
- [ ] Its output matches the skill templates

---

## 💡 Best Practices

1. **Lean Agent + Rich Skill** — Keep the agent file short (workflow + rules). Put all domain knowledge in skills
2. **One agent, one purpose** — Don't create a "do everything" agent
3. **Always read skills first** — The agent's first step should be reading its skill file(s)
4. **Specify the model** — Different models have different strengths. Choose wisely
5. **List tools explicitly** — Only give the agent the tools it actually needs
6. **Test with edge cases** — The best agents handle unexpected input gracefully

---

## 📦 Agents in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*🎮 In Mario, you choose your character based on the challenge.*
*In AI, you choose your agent based on the task.*
*The best players — and the best developers — know which character to pick.*

</div>

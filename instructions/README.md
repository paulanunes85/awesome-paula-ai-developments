<div align="center">

# 📏 Instructions

### Game Rules That Every Character Must Follow

*In Super Mario World, there are **rules** that apply to every level: gravity pulls you down, lava kills on contact, coins are always collectible. These rules don't change between levels — they're universal. But some worlds add new rules: water levels have swim controls, ghost houses reverse directions.*

*Instructions are the **Game Rules** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: Instructions](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | Instruction Equivalent |
|--------------|----------------------|
| 🌍 **Gravity** | A global instruction — always applies ("Always respond in English") |
| 🏊 **Swim Controls** | A scoped instruction — only applies in specific contexts ("When in Python files, use Black formatting") |
| 🚫 **Lava = Death** | A hard constraint — never violate ("Never fabricate data or statistics") |
| ⏱️ **Time Limit** | A boundary rule — sets limits ("Responses should be under 500 words") |
| 🌟 **Star Music** | A behavioral modifier — changes how the agent acts ("Use a friendly, didactic tone") |

**Without game rules, Mario would fly through walls. Without instructions, an agent would hallucinate freely.**

---

## 🧠 What is an Instruction?

An **Instruction** is a rule or behavioral constraint that tells an AI agent **how to behave** — regardless of what task it's performing. Instructions don't tell the agent what to do (that's a prompt), they tell it how to be.

### The Hierarchy of Control

```
Instructions → Behavioral rules (WHO you are)
Skills       → Domain knowledge (WHAT you know)
Prompts      → Task requests (WHAT to do)
```

Think of a professional:
- **Instructions** = "Always be truthful, cite sources, speak English" (professional ethics)
- **Skills** = "Expert in data visualization with Chart.js" (domain expertise)
- **Prompt** = "Create a dashboard for Q1 sales" (the actual task)

---

## 📂 Instruction Structure

Instructions are `.instructions.md` files:

```
instructions/
├── global.instructions.md          # Applies to ALL conversations
├── coding-standards.instructions.md # Applies when writing code
├── documentation.instructions.md    # Applies when writing docs
└── security.instructions.md         # Applies when handling sensitive data
```

### Anatomy of an Instruction File

```markdown
---
name: coding-standards
description: Enforces consistent coding standards across all generated code.
applyTo: "**/*.{ts,js,py,go,rs}"
---

# Coding Standards

## Rules

### Naming Conventions
- Variables and functions: camelCase (JS/TS) or snake_case (Python)
- Classes and types: PascalCase
- Constants: UPPER_SNAKE_CASE
- Files: kebab-case

### Code Style
- Maximum line length: 100 characters
- Use early returns to reduce nesting
- Prefer `const` over `let`, never use `var` (JS/TS)
- Always handle errors — never swallow exceptions silently

### Security
- NEVER hardcode secrets, API keys, or passwords
- ALWAYS use parameterized queries for database access
- NEVER disable SSL/TLS verification
- Use environment variables for all configuration

### Documentation
- Only add comments for "why", not "what"
- Don't add docstrings to code you didn't write
- Don't add type annotations to code you didn't change
```

---

## 🔑 Key Concepts

### Scope: Global vs. Scoped Instructions

| Scope | When it applies | Example |
|-------|----------------|---------|
| **Global** | Every conversation, every file, every task | "Always respond in English" |
| **File-scoped** | Only when working with matching files (`applyTo` pattern) | "When in `*.py` files, use Black formatting" |
| **Project-scoped** | Only in specific projects (placed in `.github/instructions/`) | "This is a Next.js project using the app router" |
| **Workspace-scoped** | Only in the current workspace | "The database is PostgreSQL 16, use JSONB for dynamic fields" |

### The `applyTo` Field

Instructions can target specific files using glob patterns:

```yaml
applyTo: "**/*.py"           # All Python files
applyTo: "src/**/*.ts"       # TypeScript in src/
applyTo: "**/*.test.*"       # All test files
applyTo: "**/*"              # Everything (same as global)
```

When the agent works on a file matching the pattern, the instruction activates automatically.

### Instructions vs. Skills vs. Prompts

| | Instructions | Skills | Prompts |
|---|---|---|---|
| **Purpose** | How to behave | What to know | What to do |
| **Persistence** | Always active (when in scope) | Read on demand | Invoked once |
| **Content** | Rules, constraints, standards | Knowledge, templates, examples | Task requests |
| **Mario** | 📏 Game Rules | ⭐ Power-Ups | 💬 Dialog Boxes |
| **Example** | "Never fabricate data" | "SVG diagram best practices" | "Create an architecture diagram" |

### Common Instruction Categories

| Category | What it controls | Examples |
|----------|-----------------|---------|
| **Language** | Response language and tone | "Respond in English", "Use professional tone" |
| **Coding** | Code style and conventions | "Follow PEP 8", "Use Prettier formatting" |
| **Security** | Security constraints | "Never log PII", "Always sanitize input" |
| **Factual** | Data integrity | "Never fabricate statistics", "Cite all sources" |
| **Format** | Output structure | "Use Markdown tables", "Keep responses under 300 words" |
| **Project** | Project-specific context | "We use PostgreSQL", "API versioning is in the URL path" |

---

## 🛠️ How to Create a New Instruction

### Step 1: Identify the rule

Ask yourself: "Is there a behavior I want the agent to follow every time, regardless of the task?"

If yes → it's an instruction.
If it's task-specific → it's a prompt.
If it's domain knowledge → it's a skill.

### Step 2: Create the file

```bash
touch instructions/my-rule.instructions.md
```

### Step 3: Write the rules

Keep rules:
- **Short** — One sentence per rule
- **Specific** — "Use camelCase for variables" not "Use good naming"
- **Negative when needed** — "NEVER fabricate data" is clearer than "Be truthful"
- **Verifiable** — You should be able to check if the rule was followed

### Step 4: Set the scope

Decide if it's global or file-scoped and set `applyTo` accordingly.

---

## 💡 Best Practices

1. **Less is more** — Too many instructions confuse the agent. Focus on the critical ones
2. **Be explicit** — "Never use `var` in JavaScript" is better than "Use modern JS"
3. **Use NEVER/ALWAYS** — Strong language for hard constraints
4. **Don't duplicate skills** — Instructions are rules, not knowledge. Don't put templates here
5. **Test with violations** — Try to trick the agent into breaking the rule. If it does, strengthen the instruction
6. **Layer scopes** — Global rules + file-specific rules = maximum coverage without noise

---

## 📦 Instructions in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*📏 In Mario, gravity is a rule you can't break — it defines how the entire game works.*
*In AI, instructions are rules that shape every response the agent gives.*
*The best games — and the best agents — have clear, consistent rules.*

</div>

<div align="center">

# ⭐ Skills

### Power-Ups for Your AI Agents

*In Super Mario World, a **Super Star** makes Mario invincible — he can run through enemies, break blocks, and move faster. Without it, Mario is just... Mario.*

*Skills are the **Power-Ups** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: Skills](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Power-Up | AI Skill Equivalent |
|---------------|-------------------|
| ⭐ **Super Star** | A skill that makes the agent an expert in a domain — invincible against bad output |
| 🍄 **Super Mushroom** | A basic skill that upgrades the agent from generic to capable |
| 🔥 **Fire Flower** | A specialized skill that gives the agent a new attack — generating diagrams, writing specs, building dashboards |
| 🪶 **Cape Feather** | A skill that lets the agent fly — handling complex multi-step workflows it couldn't before |
| 🐢 **Yoshi** | A companion skill that brings its own abilities — like reference files, templates, and golden examples |

**Without power-ups, Mario can only walk and jump. Without skills, an AI agent can only chat.**

---

## 🧠 What is a Skill?

A **Skill** is a file (or set of files) that gives an AI agent **deep domain knowledge** about a specific topic. Think of it as a detailed instruction manual that transforms a general-purpose AI into a domain expert.

### What a Skill Contains

```
skill-name/
├── SKILL.md              # 🧠 The brain — domain knowledge, rules, templates
└── references/           # 📚 Supporting files — examples, golden outputs, data
    ├── template.md
    ├── golden-example.svg
    └── design-system.md
```

| Component | Purpose | Mario Equivalent |
|-----------|---------|-----------------|
| `SKILL.md` | Core knowledge file — rules, templates, workflow steps, constraints | The power-up itself |
| `references/` | Supporting materials — examples, golden outputs, design tokens | The instruction booklet that comes with the game |

### Anatomy of a SKILL.md

Every `SKILL.md` follows this structure:

```markdown
---
name: skill-name
description: >
  One-paragraph description of what this skill does and when to use it.
  Include trigger keywords so the agent knows when to activate this skill.
---

# Skill Name

## What it Does
<Clear explanation of the skill's purpose>

## Rules
<Hard constraints the agent must follow>

## Templates
<Output templates with placeholders>

## References
<Links to reference files in the references/ folder>

## Examples
<Golden examples of expected output>
```

---

## 🔑 Key Concepts

### Skills vs. Instructions vs. Prompts

This is often confusing. Here's a simple way to think about it:

| Component | What it is | Mario Analogy | Example |
|-----------|-----------|---------------|---------|
| **Skill** | Deep domain knowledge + templates + rules | ⭐ Power-Up | "Here's everything you need to know about creating SVG diagrams — rules, templates, golden examples" |
| **Instruction** | Behavioral rules and constraints | 📏 Game Rules | "Always respond in English. Never fabricate data." |
| **Prompt** | A specific task request | 💬 Dialog Box | "Generate a dashboard for Q1 sales data" |

**Skills = Knowledge. Instructions = Behavior. Prompts = Tasks.**

### How Skills Work at Runtime

```
User sends message
    ↓
Agent checks: "Does any skill match this request?"
    ↓
Agent reads SKILL.md (+ references if needed)
    ↓
Agent now has domain expertise
    ↓
Agent generates output following skill rules & templates
```

The model reads the skill **before** generating — similar to how a developer reads documentation before writing code.

### Skill Activation

Skills activate based on **trigger keywords** in the description field. For example:

```yaml
description: >
  USE THIS when the user mentions: SVG, diagram, flowchart, architecture diagram,
  scatter plot, timeline, org chart, or any variation of "create a diagram".
```

When a user says "create an architecture diagram", the agent matches this to the SVG Professional skill and reads it.

---

## 📦 Skills in This Collection

| Skill | Folder | Description |
|-------|--------|------------|
| 🔗 **MCP Builder** | [`mcp-builder/`](mcp-builder/) | Complete guide for building MCP servers — research, implementation, testing, and evaluation |
| 📊 **Monthly Insights** | [`monthly-insights/`](monthly-insights/) | Interactive monthly HTML reports with Chart.js, account updates, and survey data |
| 🌐 **Interactive Sites** | [`ms-interactive-sites/`](ms-interactive-sites/) | React + Tailwind websites as landing pages or Multi-Page SPAs |
| 🎬 **Presentation Engine** | [`ms-presentation-engine/`](ms-presentation-engine/) | Standalone HTML presentations with keyboard navigation and 25+ slide types |
| 📐 **SDD Spec Engineer** | [`sdd-spec-engineer/`](sdd-spec-engineer/) | Complete Spec-Driven Development system — 6-phase pipeline with EARS notation and quality gates |
| 🖼️ **SVG Professional** | [`svg-professional/`](svg-professional/) | Editorial-quality SVG diagrams — flowcharts, architecture, timelines, and more |
| 📋 **Workshop Survey** | [`workshop-survey-analysis/`](workshop-survey-analysis/) | Interactive HTML dashboard analyzing adoption metrics across workshops |

---

## 🛠️ How to Create a New Skill

### Step 1: Create the folder structure

```bash
mkdir -p skills/my-new-skill/references
```

### Step 2: Write SKILL.md

Start with the template above. Focus on:
- **Clear trigger keywords** in the `description` field
- **Hard rules** (constraints the agent must never violate)
- **Templates** with placeholders (so the agent knows the expected output format)
- **At least one golden example** (shows the agent what "good" looks like)

### Step 3: Add references (optional)

If your skill needs reference materials (design systems, example outputs, data schemas), add them to `references/`.

### Step 4: Test with a real conversation

Ask the agent to perform a task that should trigger the skill. Verify:
- [ ] The skill activates correctly
- [ ] The output follows the templates
- [ ] The rules are respected
- [ ] The quality matches the golden examples

---

## 💡 Best Practices

1. **One skill, one domain** — Don't create a skill that tries to do everything
2. **Rich reference files** — The more examples and templates you provide, the better the output
3. **Hard rules over suggestions** — "The system MUST include 3 Mermaid diagrams" beats "Try to include diagrams"
4. **Version your skills** — When you improve a skill, update it and test again
5. **Skill ≠ Agent** — A skill is knowledge, not a workflow. The agent decides when and how to use the skill

---

<div align="center">

*⭐ In Mario, the best players know when to grab each power-up.*
*In AI, the best developers craft skills that make their agents unstoppable.*

</div>

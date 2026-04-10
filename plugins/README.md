<div align="center">

# 🔌 Plugins

### Complete Worlds for Your AI Agents

*In Super Mario World, each **World** is a complete experience — it has a theme, levels, enemies, secrets, and a boss. You don't just get one thing; you get an entire adventure.*

*Plugins are the **Worlds** of the Agentic DevOps universe.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: The Copilot Ecosystem](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | Plugin Equivalent |
|--------------|------------------|
| 🌿 **World 1 — Green Plains** | A plugin for a specific domain (e.g., Engineering, Data, Design) |
| 🗺️ **World Map** | The plugin's README — shows everything available |
| 🏁 **Levels (1-1, 1-2...)** | Individual **Commands** — specific tasks you can invoke |
| ⭐ **Power-Ups in the World** | **Skills** — domain knowledge that supports the commands |
| 🔗 **Warp Pipes** | **Connectors** — MCPs and external tools the plugin can use |
| 📖 **Instruction Manual** | CONNECTORS.md — tells you what tools enhance the plugin |

**A plugin is not just one power-up — it's an entire themed world with levels, power-ups, and secrets.**

---

## 🧠 What is a Plugin?

A **Plugin** is a **self-contained package** that gives an AI agent everything it needs to work in a specific professional domain. It bundles:

- **Commands** (slash commands the user invokes)
- **Skills** (deep domain knowledge)
- **Connectors** (external tools and MCPs that enhance it)

### Think of it This Way

| If you need... | You use... | Which contains... |
|---------------|-----------|------------------|
| A single task done | A **Prompt** | One request |
| Domain expertise | A **Skill** | Knowledge + templates |
| A complete workflow | A **Plugin** | Commands + Skills + Connectors |

**Prompts < Skills < Plugins** (in terms of scope and completeness)

---

## 📂 Plugin Structure

Every plugin follows the same consistent structure:

```
plugin-name/
├── README.md           # 🗺️ World Map — what this plugin does, all commands listed
├── CONNECTORS.md       # 🔗 Warp Pipes — MCPs and external tools that enhance it
├── LICENSE             # 📜 Legal stuff
├── commands/           # 🏁 Levels — individual slash commands
│   ├── command-a.md    #    Each command = one level
│   └── command-b.md
└── skills/             # ⭐ Power-Ups — domain knowledge
    ├── skill-a/
    │   └── SKILL.md
    └── skill-b/
        └── SKILL.md
```

### Commands vs. Skills (Inside a Plugin)

| Component | What it is | How it works | Example |
|-----------|-----------|-------------|---------|
| **Command** | A specific action the user invokes | User types `/review` → agent executes the command workflow | `/review` → performs structured code review |
| **Skill** | Domain knowledge the command uses | Agent reads the skill to know HOW to execute well | `code-review/SKILL.md` → knows what to look for in a review |

**Commands say WHAT to do. Skills say HOW to do it well.**

```
User types: /review
    ↓
Agent reads: commands/review.md (workflow steps)
    ↓
Agent reads: skills/code-review/SKILL.md (domain knowledge)
    ↓
Agent executes: structured code review with expert knowledge
```

### CONNECTORS.md

Every plugin lists the external tools that enhance it. Not required, but recommended:

```markdown
# Connectors

## Required
None — this plugin works standalone.

## Recommended
| MCP/Tool | What it adds |
|----------|-------------|
| Figma MCP | Access to live design files for critique |
| GitHub MCP | Access to PRs, issues, and code |

## Optional
| MCP/Tool | What it adds |
|----------|-------------|
| Slack MCP | Post results directly to channels |
```

---

## 📦 Plugins in This Collection

| Plugin | Domain | Commands | Skills |
|--------|--------|----------|--------|
| 🏢 [**Common Room**](common-room/) | GTM Intelligence | 2 | 6 |
| 📊 [**Data**](data/) | Data Analysis | 6 | 6 |
| 🎨 [**Design**](design/) | Design Productivity | 6 | 6 |
| ⚙️ [**Engineering**](engineering/) | Software Engineering | 6 | 6 |
| 🔎 [**Enterprise Search**](enterprise-search/) | Unified Search | 2 | 3 |
| 📣 [**Marketing**](marketing/) | Marketing Intelligence | 7 | 5 |
| 📋 [**Product Management**](product-management/) | Product Management | 6 | 6 |
| ⚡ [**Productivity**](productivity/) | Personal Productivity | 3 | 2 |
| 💰 [**Sales**](sales/) | Sales AI | 3 | 6 |

---

## 🔑 Key Concepts

### Plugin vs. Standalone Skill

```
Standalone Skill (in /skills/):
  → Reusable across any context
  → No commands — agent decides when to use it
  → Example: svg-professional (works with any agent)

Plugin Skill (in /plugins/engineering/skills/):
  → Designed for a specific plugin's domain
  → Used by that plugin's commands
  → Example: code-review (used by the /review command)
```

### How Commands Work

A command file is a markdown file that describes a **workflow** — step-by-step instructions for the agent to follow when the user invokes it:

```markdown
# /review — Code Review

## Trigger
When the user types `/review` or asks for a code review.

## Workflow
1. Identify the files to review (current file, staged changes, or specified files)
2. Read the code-review skill for domain knowledge
3. Analyze: correctness, security, performance, readability, maintainability
4. Generate structured review with categories and severity levels
5. Suggest specific fixes with code examples

## Output Format
<template for the review output>
```

---

## 🛠️ How to Create a New Plugin

### Step 1: Create the folder structure

```bash
mkdir -p plugins/my-plugin/{commands,skills}
touch plugins/my-plugin/{README.md,CONNECTORS.md,LICENSE}
```

### Step 2: Define your commands

For each action users should be able to invoke:
```bash
touch plugins/my-plugin/commands/my-command.md
```

### Step 3: Create supporting skills

For each area of domain knowledge your commands need:
```bash
mkdir -p plugins/my-plugin/skills/my-skill
touch plugins/my-plugin/skills/my-skill/SKILL.md
```

### Step 4: Write README.md

Document all commands and skills with descriptions.

### Step 5: Write CONNECTORS.md

List required, recommended, and optional external tools.

---

## 💡 Best Practices

1. **One plugin, one domain** — Don't mix engineering and marketing in one plugin
2. **Commands are verbs** — `/review`, `/debug`, `/analyze` (not `/code-review-tool`)
3. **Skills support commands** — Every command should have at least one skill backing it
4. **Document connectors** — Even if none are required, list what enhances the plugin
5. **README is the world map** — A new user should understand the entire plugin from the README alone

---

<div align="center">

*🏰 In Mario, each World has a theme, levels, and a boss fight.*
*In AI, each Plugin has a domain, commands, and the expertise to nail them all.*

</div>

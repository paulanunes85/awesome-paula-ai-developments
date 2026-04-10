<div align="center">

<img src="images/agentic-devops-vscode-white-background.png" alt="Awesome Paula AI" width="300"/>

<br/>

<img src="https://img.shields.io/badge/GitHub_Copilot-Plugins_%7C_Skills_%7C_Agents-0078D4?style=for-the-badge&logo=github-copilot&logoColor=white" alt="GitHub Copilot"/>

# ✨ Awesome Paula AI 

**A curated collection of plugins, skills, agents, prompts, instructions, hooks, and MCPs for GitHub Copilot and Claude Code.**

[![Plugins](https://img.shields.io/badge/Plugins-9-7FBA00?style=flat-square)](#-plugins)
[![Skills](https://img.shields.io/badge/Skills-7-00A4EF?style=flat-square)](#-skills)
[![Commands](https://img.shields.io/badge/Commands-40+-FFB900?style=flat-square)](#-plugins)
[![License](https://img.shields.io/badge/License-MIT-F25022?style=flat-square)](#-license)

<br/>

[Plugins](#-plugins) · [Skills](#-skills) · [Agents](#-agents) · [Workflows](#-agentic-workflows) · [Prompts](#-prompts) · [Instructions](#-instructions) · [Hooks](#-hooks) · [MCPs](#-mcps) · [How to Use](#-how-to-use) · [Structure](#-project-structure) · [Contributing](#-contributing)

</div>

---

## 🔍 What is this?

This repository is my **personal extensibility lab for AI Coding Agents**. Here I share everything I build to supercharge workflows with **GitHub Copilot** and **Claude Code**:

| Type | Description |
|------|------------|
| 🔌 **Plugins** | Complete packages with commands + skills for specific domains |
| 🧠 **Skills** | `skill-name/SKILL.md` folders with specialized domain knowledge |
| 🤖 **Agents** | Custom agents with orchestrated workflows |
| 💬 **Prompts** | Reusable prompts (`.prompt.md`) |
| 📋 **Instructions** | `.instructions.md` files with context rules |
| 🪝 **Hooks** | Pre/post hooks for task automation |
| 🔗 **MCPs** | Model Context Protocol servers |
| 🗺️ **Agentic Workflows** | Multi-step orchestrated pipelines connecting agents |

---

## 🔌 Plugins

> Each plugin is a self-contained package with **commands** (user-invoked actions) and **skills** (domain knowledge that guides the agent).

### 🏢 Common Room — GTM Intelligence

Go-To-Market workflows powered by Common Room data for account research, prospecting, and personalized outreach.

| Command | Description |
|---------|------------|
| `/generate-account-plan` | Generate a strategic account plan |
| `/weekly-brief` | Consolidated weekly briefing |

**Skills:** `account-research` · `contact-research` · `call-prep` · `compose-outreach` · `prospect` · `weekly-prep-brief`

---

### 📊 Data — AI Data Analyst

SQL queries, data exploration, visualization, interactive dashboards, and insight generation. Compatible with any data warehouse.

| Command | Description |
|---------|------------|
| `/write-query` | Generate optimized SQL queries |
| `/explore-data` | Dataset exploration and profiling |
| `/analyze` | Advanced statistical analysis |
| `/create-viz` | Create data visualizations |
| `/build-dashboard` | Generate interactive HTML dashboards |
| `/validate` | Data quality validation |

**Skills:** `sql-queries` · `data-exploration` · `data-visualization` · `statistical-analysis` · `data-validation` · `interactive-dashboard-builder`

---

### 🎨 Design — Design Productivity

Design critique, design systems, UX writing, accessibility, research synthesis, and developer handoff. Enhanced with **Figma MCP**.

| Command | Description |
|---------|------------|
| `/critique` | Expert design evaluation |
| `/design-system` | Design system management |
| `/ux-copy` | Professional UX writing |
| `/accessibility` | Accessibility audit |
| `/research-synthesis` | User research synthesis |
| `/handoff` | Dev-ready handoff preparation |

**Skills:** `design-critique` · `design-system-management` · `ux-writing` · `accessibility-review` · `user-research` · `design-handoff`

---

### ⚙️ Engineering — Software Engineering

Standups, code review, architecture, incident response, debugging, and technical documentation.

| Command | Description |
|---------|------------|
| `/standup` | Generate standup summary |
| `/review` | Structured code review |
| `/debug` | Debugging assistant |
| `/architecture` | Architecture design and review |
| `/incident` | Incident response and postmortem |
| `/deploy-checklist` | Pre-deployment checklist |

**Skills:** `code-review` · `incident-response` · `system-design` · `tech-debt` · `testing-strategy` · `documentation`

---

### 🔎 Enterprise Search — Unified Search

Search across all company tools — email, chat, documents, wikis — in a single query. Synthesizes results with source attribution.

| Command | Description |
|---------|------------|
| `/search` | Unified cross-tool search |
| `/digest` | Digested summary from multiple sources |

**Skills:** `search-strategy` · `source-management` · `knowledge-synthesis`

---

### 📣 Marketing — Marketing Intelligence

Content creation, campaign planning, brand voice, competitive analysis, SEO, email sequences, and performance reports.

| Command | Description |
|---------|------------|
| `/draft-content` | Content creation |
| `/campaign-plan` | Campaign planning |
| `/brand-review` | Brand consistency review |
| `/competitive-brief` | Competitive analysis brief |
| `/performance-report` | Marketing metrics report |
| `/seo-audit` | Comprehensive SEO audit |
| `/email-sequence` | Automated email sequences |

**Skills:** `content-creation` · `campaign-planning` · `brand-voice` · `competitive-analysis` · `performance-analytics`

---

### 📋 Product Management

Specs/PRDs, roadmaps, stakeholder updates, research synthesis, competitive analysis, and metrics review.

| Command | Description |
|---------|------------|
| `/write-spec` | Write specs and PRDs |
| `/roadmap-update` | Update product roadmap |
| `/stakeholder-update` | Generate stakeholder updates |
| `/synthesize-research` | Synthesize research findings |
| `/competitive-brief` | Competitive brief |
| `/metrics-review` | Product metrics review |

**Skills:** `feature-spec` · `roadmap-management` · `stakeholder-comms` · `user-research-synthesis` · `competitive-analysis` · `metrics-tracking`

---

### ⚡ Productivity — Personal Productivity

Task management with `TASKS.md`, workplace memory (people, projects, terminology), and visual HTML dashboard.

| Command | Description |
|---------|------------|
| `/start` | Start a new task |
| `/update` | Update task status |
| `/update --comprehensive` | Comprehensive update with context |

**Skills:** `memory-management` · `task-management`

---

### 💰 Sales — AI Sales

Prospecting, outreach, pipeline management, call prep, and deal strategy. Works standalone with web search or with CRM/email MCPs.

| Command | Description |
|---------|------------|
| `/call-summary` | Post-call summary |
| `/forecast` | Sales forecasting |
| `/pipeline-review` | Pipeline review |

**Skills:** `account-research` · `call-prep` · `daily-briefing` · `draft-outreach` · `competitive-intelligence` · `create-an-asset`

---

## 🧠 Skills

> Skills are specialized files with deep domain knowledge, templates, rules, and golden references that guide the agent to produce high-quality output.

| Skill | Folder | Description |
|-------|--------|------------|
| 🔗 **MCP Builder** | [`mcp-builder/`](skills/mcp-builder/) | Complete guide for building high-quality MCP servers — 4 phases: research, implementation (TS/Python), testing, and evaluations |
| 📊 **Monthly Insights** | [`monthly-insights/`](skills/monthly-insights/) | Generates interactive monthly HTML reports with Chart.js, account updates, field observations, and survey data |
| 🌐 **Interactive Sites** | [`ms-interactive-sites/`](skills/ms-interactive-sites/) | Creates interactive React + Tailwind websites as landing pages or Multi-Page SPAs with Microsoft branding |
| 🎬 **Presentation Engine** | [`ms-presentation-engine/`](skills/ms-presentation-engine/) | Generates standalone HTML presentations with keyboard navigation, 25+ educational slide types, and trilingual support |
| 📐 **SDD Spec Engineer** | [`sdd-spec-engineer/`](skills/sdd-spec-engineer/) | Complete Spec-Driven Development system — 6-phase pipeline (Scan → Discover → Spec → Design → Tasks → Analyze) with EARS notation, Mermaid diagrams, traceability matrices, and quality gates |
| 🖼️ **SVG Professional** | [`svg-professional/`](skills/svg-professional/) | Generates editorial-quality SVG diagrams — flowcharts, architecture, scatter plots, timelines, org charts, and more |
| 📋 **Workshop Survey** | [`workshop-survey-analysis/`](skills/workshop-survey-analysis/) | Interactive HTML dashboard analyzing Copilot adoption, agent maturity, and cross-workshop comparison |

---

## 🤖 Agents

> Custom agents with orchestrated multi-step workflows. Agents define **what to do** and delegate domain knowledge to skills.

*Coming soon — contributions welcome!*

---

## 💬 Prompts

> Reusable `.prompt.md` files for common tasks. Invoke them directly from Copilot chat or reference in your workflows.

*Coming soon — contributions welcome!*

---

## 📋 Instructions

> `.instructions.md` files that set context rules, coding standards, and behavioral constraints for agents.

*Coming soon — contributions welcome!*

---

## 🪝 Hooks

> Pre/post hooks that run automatically before or after agent actions — linting, validation, formatting, and more.

*Coming soon — contributions welcome!*

---

## 🔗 MCPs

> Model Context Protocol servers that give agents access to external tools and services.

*Coming soon — contributions welcome!*

---

## �️ Agentic Workflows

> Multi-step orchestrated pipelines where multiple agents collaborate to achieve complex goals — with quality gates, conditional logic, and parallel execution.

*Coming soon — contributions welcome!*

---

## 📂 Project Structure

```
awesome-paula-ai-developments/
├── agents/                         # 🤖 Custom agents
├── agentic-workflows/              # 🗺️ Multi-agent orchestration pipelines
├── hooks/                          # 🪝 Pre/post action hooks
├── instructions/                   # 📋 Context rules (.instructions.md)
├── mcps/                           # 🔗 Model Context Protocol servers
├── plugins/                        # 🔌 Complete plugins (commands + skills)
│   ├── common-room/                #    GTM Intelligence
│   ├── data/                       #    Data Analysis
│   ├── design/                     #    Design Productivity
│   ├── engineering/                #    Software Engineering
│   ├── enterprise-search/          #    Unified Search
│   ├── marketing/                  #    Marketing Intelligence
│   ├── product-management/         #    Product Management
│   ├── productivity/               #    Personal Productivity
│   └── sales/                      #    Sales AI
├── prompts/                        # 💬 Reusable prompts (.prompt.md)
├── skills/                         # 🧠 Standalone skills (folder/SKILL.md)
│   ├── mcp-builder/
│   ├── monthly-insights/
│   ├── ms-interactive-sites/
│   ├── ms-presentation-engine/
│   ├── sdd-spec-engineer/
│   ├── svg-professional/
│   └── workshop-survey-analysis/
└── README.md
```

Each plugin follows this internal structure:

```
plugin-name/
├── README.md           # Plugin documentation
├── CONNECTORS.md       # Compatible MCPs and external tools
├── LICENSE             # License
├── commands/           # Invocable slash commands
│   └── command-name.md
└── skills/             # Domain skills
    └── skill-name/
        └── SKILL.md
```

---

## 🚀 How to Use

### With GitHub Copilot (VS Code)

1. **Clone the repo** to your machine:
   ```bash
   git clone https://github.com/paulasilva/awesome-paula-ai-developments.git
   ```

2. **Plugins** — Copy the desired plugin folder to your agent plugins directory:
   ```bash
   # macOS
   cp -r plugins/engineering ~/.vscode-insiders/agent-plugins/engineering
   ```

3. **Skills** — Copy the skill folder to your skills directory:
   ```bash
   cp -r skills/svg-professional ~/.agents/skills/
   ```

4. **Use the commands** directly in Copilot chat:
   ```
   /review      # Code review for the current file
   /debug       # Debugging assistant
   /write-query # Generate SQL query
   ```

### With Claude Code

1. Reference skills in your `CLAUDE.md` or as context instructions
2. Skills work as knowledge documents that guide generation

---

## 🏗️ Design Philosophy

```
┌─────────────────────────────────────────────────┐
│                   AGENT (lean)                   │
│  • Define workflow steps                         │
│  • Orchestrates tool calls                       │
│  • Validates output                              │
├─────────────────────────────────────────────────┤
│                  SKILL.md (rich)                  │
│  • Domain knowledge & rules                      │
│  • Templates & examples                          │
│  • Golden references                             │
│  • Design system & palettes                      │
└─────────────────────────────────────────────────┘
```

**Pattern**: Lean Agent + Rich Skill. Agents define **what to do**, skills contain **how to do it well**.

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for new plugins, skills, or improvements:

1. **Fork** this repository
2. Create a **branch** for your feature (`git checkout -b feat/new-skill`)
3. **Commit** your changes (`git commit -m 'Add: awesome new skill'`)
4. **Push** to the branch (`git push origin feat/new-skill`)
5. Open a **Pull Request**

### Guidelines for new plugins

- Follow the existing folder structure
- Include `README.md` and `CONNECTORS.md`
- Each command should be a standalone `.md` file
- Skills should have their own folder with `SKILL.md`

### Guidelines for new skills

- Use `.skill` or `.md` as the file extension
- Include description, rules, templates, and examples
- Document dependencies (MCPs, external tools)

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file in each plugin for details.

---

<div align="center">

**Made with 💜 by [Paula Silva](https://github.com/paulasilva)**

*Supercharging workflows with AI Agents, one skill at a time.*

<br/>

<sub>⭐ If you find this useful, give the repo a star — it helps others discover it!</sub>

</div>

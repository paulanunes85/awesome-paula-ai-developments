<div align="center">

# 💬 Prompts

### Dialog Boxes That Start the Action

*In Super Mario World, every adventure starts with a **dialog box** — "Princess Toadstool is being held captive!" It tells you exactly what needs to happen. Without it, you'd just be wandering aimlessly.*

*Prompts are the **Dialog Boxes** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: Copilot Ecosystem](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | Prompt Equivalent |
|--------------|------------------|
| 💬 **"Save the Princess!"** | A clear task that sets the agent in motion |
| 📋 **Level Objective** | The expected outcome described upfront |
| 🗺️ **World Select Screen** | A prompt with options — lets you choose what to do |
| 🔁 **Retry Screen** | A reusable prompt — same task, different context |
| 🏆 **Score Display** | The output format you expect back |

**Without a dialog box, Mario doesn't know the mission. Without a prompt, the agent doesn't know the task.**

---

## 🧠 What is a Prompt?

A **Prompt** is a reusable, pre-written request that you can invoke to perform a specific task. Instead of typing out a complex instruction every time, you write it once and reuse it.

### Prompt vs. Typing it Yourself

```
Without a prompt:
  "Can you analyze this code for security issues, specifically looking for
   SQL injection, XSS, CSRF, and insecure deserialization? Format the output
   as a table with severity, location, description, and suggested fix."

With a prompt file:
  /security-review
  (Same result, every time, consistently)
```

---

## 📂 Prompt Structure

Prompts are `.prompt.md` files:

```
prompts/
├── security-review.prompt.md
├── refactor-plan.prompt.md
├── explain-code.prompt.md
└── generate-tests.prompt.md
```

### Anatomy of a Prompt File

```markdown
---
name: security-review
description: Performs a security-focused code review for OWASP Top 10 vulnerabilities.
---

# Security Review

Analyze the provided code for security vulnerabilities. Focus on:

1. **SQL Injection** — Parameterized queries vs. string concatenation  
2. **XSS** — Output encoding and CSP headers
3. **CSRF** — Token validation
4. **Auth** — Authentication and authorization flaws
5. **Secrets** — Hardcoded credentials or API keys

## Output Format

| # | Severity | Location | Vulnerability | Fix |
|---|----------|----------|--------------|-----|
| 1 | 🔴 Critical | file:line | Description | Suggested fix |

## Rules
- Rate severity: 🔴 Critical, 🟠 High, 🟡 Medium, 🔵 Low
- Include code snippets for each finding
- If no issues found, explicitly say so (don't invent problems)
```

---

## 🔑 Key Concepts

### Prompts vs. Commands vs. Skills

| Component | Persistence | Invocation | Contains |
|-----------|------------|------------|----------|
| **Prompt** | Reusable file | User invokes directly | A specific task request with format |
| **Command** | Part of a plugin | User types `/command` | Workflow steps that chain skills |
| **Skill** | Reference knowledge | Agent reads automatically | Domain expertise and templates |

Think of it in Mario terms:

```
Prompt  = "Go save the Princess"         (the mission)
Command = Jump, Run, Shoot Fire          (the actions in sequence)  
Skill   = Knowing HOW to jump precisely  (the expertise)
```

### Types of Prompts

| Type | Purpose | Example |
|------|---------|---------|
| **Task Prompt** | Performs a specific action | "Review this code for security issues" |
| **Generation Prompt** | Creates new content | "Generate unit tests for this function" |
| **Analysis Prompt** | Evaluates and reports | "Analyze performance bottlenecks" |
| **Transformation Prompt** | Converts input to output | "Convert this SQL to a TypeORM query" |
| **Explanation Prompt** | Teaches or clarifies | "Explain this regex step by step" |

### Variables in Prompts

Prompts can use variables to be context-aware:

```markdown
# Explain Code

Explain the following code in {{language}}:

- Target audience: {{audience}}  
- Detail level: {{detail}}

Focus on:
1. What it does (purpose)
2. How it works (mechanism)
3. Why it's written this way (design decisions)
```

Variables like `{{language}}` are filled in at invocation time.

---

## 🛠️ How to Create a New Prompt

### Step 1: Identify the repeating task

If you've typed the same kind of request more than twice — it's a prompt.

### Step 2: Create the file

```bash
touch prompts/my-prompt.prompt.md
```

### Step 3: Write the prompt

Follow this structure:
1. **Clear instruction** — What should the agent do?
2. **Context constraints** — What should it focus on? What should it ignore?
3. **Output format** — Exactly how should the response look?
4. **Rules** — Hard constraints (severity levels, required sections, etc.)

### Step 4: Test and iterate

Run the prompt 3-5 times with different inputs. Refine until the output is consistently good.

---

## 💡 Best Practices

1. **Be specific** — "Review for OWASP Top 10" beats "Review for security"
2. **Define the output format** — Tables, bullet lists, code blocks — tell the agent exactly what you want
3. **Include rules** — "If no issues found, say so" prevents the agent from fabricating problems
4. **Use variables** — Make prompts adaptable with `{{placeholders}}`
5. **One prompt, one task** — Don't combine "review + fix + test" in one prompt
6. **Name files clearly** — `security-review.prompt.md` not `prompt1.prompt.md`

---

## 📦 Prompts in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*💬 In Mario, the dialog box tells you the mission.*
*In AI, the prompt tells the agent the task.*
*Clear missions lead to clear victories.*

</div>

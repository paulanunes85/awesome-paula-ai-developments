<div align="center">

# 🪝 Hooks

### ? Blocks That Trigger Automatically

*In Super Mario World, **? Blocks** activate the moment Mario hits them — no extra input needed. Jump into one and you get a coin, a mushroom, or a fire flower. They're positioned at exactly the right moment in the level to give you what you need.*

*Hooks are the **? Blocks** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 6: Hooks](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | Hook Equivalent |
|--------------|----------------|
| ❓ **? Block** | A hook that triggers automatically when a specific event happens |
| 🪙 **Coin from ? Block** | The automatic action — linting, formatting, validation |
| 🍄 **Mushroom from ? Block** | A hook that upgrades your work — auto-fix, auto-format |
| 🔴 **! Switch Block** | A one-time hook that permanently changes the world — setup hooks |
| 👻 **Boo (ghost house blocks)** | An invisible hook — runs silently in the background |
| 💀 **P-Switch** | A hook with a timer — runs before a deadline (pre-commit, pre-push) |

**Without ? Blocks, Mario has to find power-ups manually. Without hooks, developers have to remember every check themselves.**

---

## 🧠 What is a Hook?

A **Hook** is an **automatic action** that triggers before or after a specific event in the development workflow. You don't invoke hooks — they invoke themselves.

### The Hook Concept

```
EVENT happens (e.g., agent is about to save a file)
    ↓
HOOK triggers automatically
    ↓
ACTION runs (e.g., lint the file, validate the format)
    ↓
RESULT: file is clean before it's saved
```

### Why Hooks Matter

Without hooks:
```
Developer writes code → Saves file → Pushes → CI fails → Fix → Push again → Wait again
```

With hooks:
```
Developer writes code → Hook auto-lints → Hook auto-tests → Saves clean file → Push succeeds
```

**Hooks catch problems at the earliest possible moment, before they propagate.**

---

## 📂 Hook Structure

```
hooks/
├── pre-save/
│   ├── lint.md              # Lint before saving
│   └── format.md            # Auto-format before saving
├── pre-commit/
│   ├── validate-specs.md    # Validate SPEC.md syntax before commit
│   └── check-secrets.md     # Scan for hardcoded secrets
├── post-save/
│   └── sync-specs.md        # Re-sync DESIGN.md when SPEC.md changes
└── post-commit/
    └── update-changelog.md  # Auto-update CHANGELOG.md
```

### Anatomy of a Hook File

```markdown
---
name: validate-specs
description: Validates SPEC.md files use correct EARS notation before commit.
trigger: pre-commit
applyTo: "**/specs/**/SPEC.md"
---

# Validate Specs Hook

## Trigger
Runs automatically before every commit that includes a SPEC.md file.

## What it Does
1. Reads all staged SPEC.md files
2. Validates each requirement uses EARS notation (When/While/Where/If)
3. Checks that every requirement has ≥ 2 acceptance criteria
4. Verifies sequential numbering (FR-1, FR-2, NFR-1, NFR-2)
5. If validation fails: BLOCK the commit and show errors

## Pass Criteria
- [ ] All requirements use EARS notation
- [ ] All requirements have ≥ 2 acceptance criteria  
- [ ] Numbering is sequential with no gaps
- [ ] No duplicate requirement IDs

## On Failure
```
❌ SPEC.md validation failed:
  - FR-3 is missing EARS notation (line 42)
  - FR-5 has only 1 acceptance criterion (need ≥ 2)
  
Fix these issues before committing.
```
```

---

## 🔑 Key Concepts

### Hook Types by Timing

| Timing | When it runs | Use case | Mario Equivalent |
|--------|-------------|----------|-----------------|
| **pre-save** | Before a file is saved | Lint, format, validate | ? Block you hit before moving forward |
| **post-save** | After a file is saved | Sync related files, trigger builds | Coin that appears after hitting a block |
| **pre-commit** | Before a git commit | Validate, check secrets, run tests | Gate before a boss room |
| **post-commit** | After a git commit | Update changelog, notify team | Victory fanfare |
| **pre-push** | Before pushing to remote | Run full test suite, quality gate | Final check before the castle flag |
| **post-push** | After pushing | Deploy, notify CI, update dashboard | Flag at the end of the level |

### How Hooks Interact with Agents

```
Agent is about to save a file
    ↓
[pre-save hooks] → lint.md runs → format.md runs
    ↓
File is saved
    ↓
[post-save hooks] → sync-specs.md runs
    ↓
Agent continues working
```

The agent doesn't call hooks manually — they trigger based on the event type.

### Hooks vs. Instructions vs. Prompts

| Component | When it runs | Who controls it | What it does |
|-----------|-------------|----------------|-------------|
| **Instruction** | Always active in scope | Agent reads it passively | Sets behavioral rules |
| **Prompt** | When user invokes it | User triggers it | Performs a specific task |
| **Hook** | When an event occurs | Triggers automatically | Validates, transforms, or guards |

**Instructions are passive rules. Prompts are active requests. Hooks are automatic guardians.**

### Blocking vs. Non-Blocking Hooks

| Type | Behavior | Example |
|------|----------|---------|
| **Blocking** | If the hook fails, the action is prevented | Pre-commit check finds secrets → commit blocked |
| **Non-blocking** | If the hook fails, it warns but allows the action | Post-save linter warns about style issues but doesn't prevent save |

---

## 🛠️ How to Create a New Hook

### Step 1: Identify the automation opportunity

Ask yourself: "Is there something I check manually before saving, committing, or pushing?"

If yes → it's a hook.

### Step 2: Choose the trigger timing

- Catching errors early? → `pre-save` or `pre-commit`
- Syncing related files? → `post-save`
- Final quality check? → `pre-push`

### Step 3: Create the hook file

```bash
mkdir -p hooks/pre-commit
touch hooks/pre-commit/my-hook.md
```

### Step 4: Define pass/fail criteria

Every hook needs clear criteria for:
- What constitutes **success** (allow the action to proceed)
- What constitutes **failure** (block or warn)
- What **error messages** to show on failure

---

## 💡 Best Practices

1. **Fast hooks** — Pre-save hooks must be fast (< 2 seconds). Don't run the full test suite on save
2. **Clear error messages** — When a hook blocks, tell the developer exactly what's wrong and how to fix it
3. **Fail loud, not silent** — A blocking hook that gives no feedback is worse than no hook at all
4. **Layer your hooks** — Quick checks on save, thorough checks on commit, full validation on push
5. **Don't duplicate CI** — Hooks catch obvious issues locally; leave complex checks for CI/CD
6. **Scope with applyTo** — Don't run a SPEC.md validator on JavaScript files

---

## 📦 Hooks in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*❓ In Mario, ? Blocks are positioned at exactly the right moment to help you.*
*In AI, Hooks trigger at exactly the right moment to protect your code.*
*The best levels — and the best workflows — have ? Blocks in all the right places.*

</div>

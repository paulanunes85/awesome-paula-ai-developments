<div align="center">

# 🔗 MCPs

### Warp Zones That Connect Worlds

*In Super Mario World, **Warp Zones** (pipes) let Mario travel instantly between worlds — from Green Plains to Sky World, from Underground to Bowser's Castle. Without them, you'd be stuck in one world forever.*

*MCPs are the **Warp Zones** of the Agentic DevOps world.*

> 📖 Learn more: [Super Agentic DevOps World — World 5: MCP](https://github.com/paulanunes85/super-agentic-devops-world)

</div>

---

## 🎮 The Mario Analogy

| Mario Concept | MCP Equivalent |
|--------------|---------------|
| 🌀 **Warp Pipe (green)** | An MCP server that connects the agent to an external service (GitHub, Slack, DB) |
| 🌍 **World you warp TO** | The external service the MCP connects to |
| 🟢 **Entering the pipe** | The agent calling an MCP tool |
| 🏁 **Arriving in a new world** | The agent receiving data back from the external service |
| 🔗 **Pipe Network** | Multiple MCPs working together — agent can reach any world |
| 🏭 **Pipe Factory** | An MCP builder skill — creates new warp pipes on demand |

**Without warp pipes, Mario can only explore one world. Without MCPs, an agent can only work with local files.**

---

## 🧠 What is MCP?

**MCP (Model Context Protocol)** is a standard protocol that lets AI agents communicate with external tools and services. It's the bridge between the AI (which lives in your editor) and the outside world (APIs, databases, SaaS tools).

### The Problem MCP Solves

```
WITHOUT MCP:
  Agent can read/write local files ✅
  Agent can search your codebase ✅
  Agent can access GitHub issues ❌
  Agent can query your database ❌
  Agent can post to Slack ❌
  Agent can read Figma designs ❌

WITH MCP:
  Agent can do ALL of the above ✅
```

### How MCP Works

```
┌──────────┐     MCP Protocol     ┌──────────────┐     API Calls     ┌──────────────┐
│  Agent   │ ◄──────────────────▶ │  MCP Server  │ ◄──────────────▶ │   External   │
│ (Copilot)│    JSON-RPC / stdio  │  (local app)  │   REST/GraphQL   │   Service    │
└──────────┘                      └──────────────┘                   └──────────────┘
```

1. **Agent** wants to do something external (e.g., "list GitHub issues")
2. Agent calls an **MCP Server** running locally
3. MCP Server translates the request into the external service's API
4. External service returns data
5. MCP Server returns structured data to the agent
6. Agent uses the data to continue its work

### The MCP Server Concept

An MCP Server is a small application that:
- **Listens** for requests from the AI agent
- **Exposes tools** — functions the agent can call
- **Exposes resources** — data the agent can read
- **Translates** between the agent protocol and external APIs

Think of it as a **translator** that speaks both "AI" and "external service".

---

## 📂 MCP Server Structure

```
mcps/
├── github-mcp/
│   ├── README.md           # What this MCP does, setup instructions
│   ├── src/
│   │   ├── index.ts        # Entry point
│   │   ├── tools/          # Tool definitions
│   │   └── resources/      # Resource definitions
│   ├── package.json
│   └── tsconfig.json
└── database-mcp/
    ├── README.md
    ├── src/
    │   ├── index.ts
    │   ├── tools/
    │   └── resources/
    └── package.json
```

### Tools vs. Resources

| Component | What it is | Direction | Example |
|-----------|-----------|-----------|---------|
| **Tool** | An action the agent can perform | Agent → External service | `create_issue`, `send_message`, `run_query` |
| **Resource** | Data the agent can read | External service → Agent | `list_issues`, `get_user_profile`, `read_table_schema` |

```
Tools    = Actions (verbs)    → "Create an issue", "Send a message"
Resources = Data (nouns)       → "List of issues", "Database schema"
```

### Anatomy of an MCP Tool

```typescript
// tools/create-issue.ts
{
  name: "create_issue",
  description: "Create a new GitHub issue in a repository",
  inputSchema: {
    type: "object",
    properties: {
      owner:  { type: "string", description: "Repository owner" },
      repo:   { type: "string", description: "Repository name" },
      title:  { type: "string", description: "Issue title" },
      body:   { type: "string", description: "Issue body (markdown)" },
      labels: { type: "array",  items: { type: "string" } }
    },
    required: ["owner", "repo", "title"]
  }
}
```

The agent reads this schema and knows:
- What the tool does
- What parameters it needs
- Which parameters are required

---

## 🔑 Key Concepts

### MCP vs. Direct API Calls

Why not just let agents call APIs directly?

| Concern | Direct API | MCP |
|---------|-----------|-----|
| **Security** | Agent needs raw API keys | MCP server handles auth securely |
| **Consistency** | Each API has a different format | MCP provides a standard protocol |
| **Safety** | Agent could call dangerous endpoints | MCP server controls what's available |
| **Discovery** | Agent doesn't know what APIs exist | MCP server lists available tools |

**MCP is the security guard at the warp pipe — it controls what goes through.**

### MCP Server Languages

MCP servers can be built in any language, but the two most common are:

| Language | Best for | Ecosystem |
|----------|---------|-----------|
| **TypeScript** | Web APIs, SaaS integrations | `@modelcontextprotocol/sdk` |
| **Python** | Data services, ML tools, databases | `mcp` package |

### How Agents Discover MCPs

When an MCP server starts, it advertises its tools and resources:

```json
{
  "tools": [
    { "name": "create_issue", "description": "Create a GitHub issue" },
    { "name": "list_issues", "description": "List issues in a repo" }
  ],
  "resources": [
    { "uri": "github://repos/{owner}/{repo}", "description": "Repository info" }
  ]
}
```

The agent reads this catalog and knows what it can do — like Mario seeing the available warp pipes on the world map.

### MCP in the Ecosystem

```
┌─────────────────────────────────────────────────┐
│                  YOUR AGENT                      │
│                                                  │
│  Skills (knowledge) + Instructions (rules)       │
│  + Tools (MCPs) = Full Capabilities              │
│                                                  │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│   │GitHub MCP│  │ DB MCP   │  │Slack MCP │     │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘     │
└────────┼──────────────┼──────────────┼──────────┘
         │              │              │
    ┌────▼────┐   ┌────▼────┐   ┌────▼────┐
    │ GitHub  │   │PostgreSQL│   │  Slack  │
    │   API   │   │ Database │   │   API   │
    └─────────┘   └─────────┘   └─────────┘
```

---

## 🛠️ How to Build an MCP Server

### Step 1: Identify what you want to connect to

"I want my agent to be able to read and write to my company's project management tool."

### Step 2: Choose a language

- TypeScript for web APIs
- Python for data/ML services

### Step 3: Define your tools and resources

List every action and data source:
- Tools: `create_task`, `update_status`, `assign_user`
- Resources: `list_projects`, `get_task`, `get_user`

### Step 4: Use the MCP Builder skill

This repo includes a complete [MCP Builder skill](../skills/mcp-builder/) that guides you through all 4 phases:

1. **Research** — Understand the external service's API
2. **Implement** — Build the MCP server with proper patterns
3. **Test** — Verify all tools and resources work
4. **Evaluate** — Create evaluation tests for quality

### Step 5: Configure in VS Code

Add the MCP server to your `.vscode/settings.json` or `mcp.json`:

```json
{
  "mcpServers": {
    "my-mcp": {
      "command": "node",
      "args": ["./mcps/my-mcp/dist/index.js"],
      "env": {
        "API_KEY": "${env:MY_SERVICE_API_KEY}"
      }
    }
  }
}
```

---

## 💡 Best Practices

1. **Never expose raw credentials** — Use environment variables, not hardcoded keys
2. **Validate all inputs** — MCP servers are security boundaries; sanitize everything
3. **Scope tools narrowly** — `create_issue` is better than `do_anything_on_github`
4. **Return structured data** — JSON with clear field names, not raw HTML or blobs
5. **Handle errors gracefully** — Return clear error messages the agent can act on
6. **Document every tool** — Clear descriptions help the agent know when to use each tool
7. **Rate limit** — Don't let the agent make 1000 API calls per second

---

## 📦 MCPs in This Collection

*Coming soon — contributions welcome!*

---

<div align="center">

*🌀 In Mario, warp pipes connect worlds — making the impossible journey instant.*
*In AI, MCPs connect agents to services — making the impossible integration seamless.*
*The best players know every pipe. The best developers know every MCP.*

</div>

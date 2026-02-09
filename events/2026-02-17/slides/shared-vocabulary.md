# Building the State of the Art: Claude Code Edition

*Shared Vocabulary Presentation — February 17, 2026*
*Presenter: Everett Kleven*
*10 minutes. Hard stop.*

---

## Slide 1: Welcome

**Building the State of the Art of Claude Code**

We're collectively building the state of the art.
No one of us has all the answers.
Together we'll figure it out.

- Everything tonight gets recorded, transcribed, and saved to the repo
- This repo grows with every event — your learnings are the content
- Even if you're brand new, you're a core contributor to what this becomes

---

## Slide 2: Tonight's Scope

We're scoping this event to **Claude Code** specifically.

Other tools and frameworks exist (Cursor, Windsurf, Copilot, Codex, etc.) — we acknowledge them. We start here because Claude Code is accessible, widely used, and currently leading in agentic terminal capability.

The broader vision: **agentic computing** — human-governed work executed through evolving agent abstractions.

---

## Slide 3: The Claude Code Ecosystem

**Five surfaces, one model:**

| Product | What it is |
|---------|-----------|
| **Claude** (the model) | The LLM from Anthropic — the intelligence behind everything |
| **Claude Code** (terminal) | Agentic coding tool in your terminal — reads, writes, executes |
| **Claude Code on the Web** | Browser-based — same capabilities, no local setup |
| **Claude Cowork** (Desktop) | Desktop app with collaborative workflows |
| **Claude Agent SDK** | Programmatic SDK for building custom agents |
| **Anthropic API** | Direct API access for custom integrations |

---

## Slide 4: How Claude Code Works

Claude Code operates as an **agentic loop**:

1. You give it a task (or it continues from context)
2. It reads your codebase, understands the state
3. It plans a sequence of actions
4. It executes — with your permission at each step
5. It observes the results and adjusts

This is not autocomplete. This is an agent that can hold a multi-step plan.

→ https://code.claude.com/docs/en/how-claude-code-works

---

## Slide 5: The Extension Points

This is where the techniques live. Six ways to customize and extend Claude Code:

| Extension | What it does |
|-----------|-------------|
| **Tools** | Built-in actions: read files, write files, run commands, search |
| **Skills** | Reusable markdown prompts — teach Claude domain-specific patterns |
| **CLAUDE.md** | Project-level persistent context — your coding standards, architecture |
| **MCP** | Model Context Protocol — connect external data sources and tools |
| **Hooks** | Lifecycle callbacks — run custom code at specific execution points |
| **Plugins** | Packaged extensions — combine hooks + skills + config into installable units |

These are the building blocks. Most techniques exploit one or more of these.

---

## Slide 6: Tools

The actions Claude can take on your behalf:

- Read files, write files, edit files
- Run shell commands
- Search the web
- Navigate your codebase
- Manage git operations

You control which tools are allowed via permissions.

---

## Slide 7: Skills

Markdown files that teach Claude how to do something specific.

```
.cursor/skills/my-skill/SKILL.md
```

Examples:
- Code review following your team's standards
- Generating commit messages in a specific format
- Project-specific deployment procedures

Skills are the most accessible extension point — just write markdown.

---

## Slide 8: CLAUDE.md

A file at your project root that gives Claude persistent context.

Put your:
- Coding standards
- Architecture decisions
- Project conventions
- Common commands
- "Always do X, never do Y" rules

Claude reads this every session. It's your instruction manual for the agent.

---

## Slide 9: MCP (Model Context Protocol)

An open protocol for connecting Claude to external systems.

```json
// .mcp.json — project-level MCP configuration
{
  "servers": {
    "my-database": { ... },
    "my-api": { ... }
  }
}
```

MCP servers give Claude access to databases, APIs, custom tools — anything you can serve over the protocol.

→ https://code.claude.com/docs/en/mcp

---

## Slide 10: Hooks

Run your own code at specific moments in Claude's execution:

- **PreToolUse** — Before Claude uses a tool
- **PostToolUse** — After a tool completes
- **SessionStart** — When a session begins
- **SubagentStart** — When a subagent is spawned

Use cases: logging, validation, custom automation, injecting context.

→ https://code.claude.com/docs/en/hooks-guide

---

## Slide 11: Plugins

The distribution format. A plugin packages hooks + skills + config into something installable.

→ https://code.claude.com/docs/en/plugins
→ https://code.claude.com/docs/en/discover-plugins

---

## Slide 12: Agent Patterns

Beyond single-agent usage:

- **Subagents** — Claude spawns specialist agents for subtasks
  - https://code.claude.com/docs/en/sub-agents
- **Agent Teams** — Coordinated groups with defined roles
  - https://code.claude.com/docs/en/agent-teams

These are the emerging abstractions. The question of single agent vs. coordinator vs. swarm vs. mission control is still being discovered.

---

## Slide 13: Session Management

Techniques for managing long sessions:

| Command | What it does |
|---------|-------------|
| **Rewind** | Roll back to a previous point |
| **Summarize** | Condense history to free context |
| **Compact** | Compress context, preserve key info |
| **Restore** | Return to a saved checkpoint |

Also: **Interactive** (conversational) vs **Programmatic** (scripted/headless/CI) usage.

---

## Slide 14: The .claude Folder

Your project-level Claude Code configuration:

```
.claude/
├── settings.json        # Shared project settings (committed)
├── settings.local.json  # Local settings (NOT committed)
└── skills/              # Project-specific skills
```

Also contains your session data. This is where your history lives.

---

## Slide 15: State of the Art — What People Are Doing Right Now

**Gastown** — Steve Yegge's advanced patterns
→ https://github.com/steveyegge/gastown

**OpenClaw** — Community-driven agentic terminal project

**Mission Control Interfaces** — Custom dashboards for governing agent work
→ [Example 1](https://x.com/pbteja1998/status/2019324750724755632)
→ [Example 2](https://x.com/mark_a_phelps/status/2020308641992016068)

**Session Mining** — The biggest trend: mining previous sessions for learnings and training data
→ [Thread](https://x.com/avilesrafa/status/2019184992929059137)

**Latest: Fast Mode** — https://code.claude.com/docs/en/fast-mode

---

## Slide 16: What's Next

Now we want to hear from you.

**Word cloud poll (2 questions):**
1. What technique are you most excited to learn about?
2. What technique do you exploit most currently?

The results will shape the rest of the evening.

---

*End of presentation. 10 minutes. Transition to poll.*

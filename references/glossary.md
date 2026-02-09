# Shared Vocabulary

A reference for the terminology used across the Claude Code ecosystem. This is the shared language we use at events so everyone starts from the same foundation.

---

## Core Concepts

### Claude (the model)
The large language model built by [Anthropic](https://www.anthropic.com/). Claude is the intelligence behind Claude Code. Current frontier models include Claude Sonnet 4 and Claude Opus 4.

### Claude Code (agentic terminal)
An agentic coding tool that runs in your terminal. Claude Code can read your codebase, edit files, run commands, search the web, and manage multi-step tasks autonomously. It operates with your explicit permission at each step.

- Docs: https://code.claude.com/docs/en/how-claude-code-works

### Claude Code on the Web
A browser-based version of Claude Code that provides the same agentic coding capabilities without a local terminal setup.

### Claude Cowork (Desktop App)
A desktop application that provides Claude Code capabilities in a more visual interface, including collaborative workflows.

### Claude Agent SDK
A programmatic SDK for building custom agents powered by Claude. Use this when you need Claude's capabilities embedded in your own applications and workflows.

### Anthropic API
The underlying API that powers all Claude applications. Direct access for custom integrations.

---

## Extension Points

### Tools
Built-in capabilities that Claude Code can use to interact with your system — reading files, writing files, running shell commands, searching the web, etc. Tools are the actions Claude can take.

- Docs: https://code.claude.com/docs/en/features-overview

### Skills
Reusable prompt files (markdown) stored in `.cursor/skills/` or `~/.claude/skills/` that extend Claude's capabilities with domain-specific knowledge, workflows, or patterns. Skills teach Claude how to perform specific tasks.

- Docs: https://code.claude.com/docs/en/skills

### CLAUDE.md
A project-level markdown file that provides persistent context to Claude Code. Place it at your project root to define coding standards, architecture decisions, project conventions, and instructions that Claude should always follow.

### MCP (Model Context Protocol)
An open protocol that allows Claude Code to connect to external data sources and tools. MCP servers provide additional capabilities — database access, API integrations, custom tools — that extend what Claude can do.

- Docs: https://code.claude.com/docs/en/mcp

### Hooks
Lifecycle callbacks that let you run custom code at specific points during Claude Code's execution — before/after tool use, at session start, when subagents launch, etc. Hooks enable automation and custom workflows.

- Guide: https://code.claude.com/docs/en/hooks-guide
- Reference: https://code.claude.com/docs/en/hooks

### Plugins
Packaged extensions that combine hooks, skills, and configuration into installable units. Plugins are the distribution mechanism for Claude Code customizations.

- Reference: https://code.claude.com/docs/en/plugins-reference
- Docs: https://code.claude.com/docs/en/plugins
- Discovery: https://code.claude.com/docs/en/discover-plugins
- Marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

---

## Agent Patterns

### Subagents
Specialized agents that Claude Code can spawn to handle specific subtasks. Subagents run in their own context and return results to the parent agent.

- Basic subagents: built-in task delegation
- Custom subagents: user-defined specialist agents
- Docs: https://code.claude.com/docs/en/sub-agents

### Agent Teams
Coordinated groups of agents working together on complex tasks, with defined roles and communication patterns.

- Docs: https://code.claude.com/docs/en/agent-teams

---

## Session Management

### Interactive vs Programmatic Usage
Claude Code can be used interactively (conversational terminal) or programmatically (scripted, headless, CI/CD pipelines).

### Checkpointing
Mechanisms for managing session state:

- **Rewind** — Roll back to a previous point in the session (command)
- **Summarize** — Condense session history to free context (prompt)
- **Compact** — Compress context while preserving key information (command)
- **Restore** — Return to a saved checkpoint (command)

### Sandboxes
Isolated execution environments. Two types:
- **Code execution sandboxes** — Isolated environments for running generated code safely
- **Agent environments/containers** — Full containerized environments for agent execution

---

## The `.claude` Folder

The `.claude` folder is a project-level directory used by Claude Code for configuration and customization.

### Key files in `.claude/`:
- `settings.json` — Project settings checked into source control and shared with your team
- `settings.local.json` — Local project settings that are NOT committed (auto-ignored by git)
- `skills/` — Reusable prompt files (markdown) that extend Claude's capabilities

### Related files at project root:
- `.mcp.json` — Project MCP server configurations (checked into source control)

### User-level configuration:
- `~/.claude/settings.json` — User settings that apply to all projects
- `~/.claude.json` — Global state (theme, OAuth, MCP servers)

The `.claude` folder also contains all your session data.

---

## State of the Art

### Gastown
A notable project by Steve Yegge exploring advanced Claude Code usage patterns.
- https://github.com/steveyegge/gastown

### OpenClaw
A community project pushing the boundaries of agentic terminal capabilities.

### Mission Control Interfaces
Emerging pattern where users build custom dashboards and control interfaces on top of agent systems, providing oversight and governance over autonomous work.

### FastMode
A recent Claude Code feature enabling faster execution for routine operations.
- Docs: https://code.claude.com/docs/en/fast-mode

---

*This glossary is a living document. It grows with the community. If something is missing or wrong, open a PR.*

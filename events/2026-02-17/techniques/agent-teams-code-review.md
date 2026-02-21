# Agent Teams for Code Review

**Difficulty:** Advanced
**Built during BSOTA #1:** Yes — one attendee built a 3-agent code review system in a single breakout session

---

## What It Is

Use Claude Code's agent teams feature to run multiple specialist agents in parallel for code review. Each agent has a narrow focus (security, performance, code structure), and a coordinating leader synthesizes their findings into a single review. The result: comprehensive code review that catches issues a single-pass review would miss.

## Why It Matters

A single code review pass catches the obvious things. But security issues, performance problems, and structural concerns require different lenses. Running specialist agents in parallel means each one goes deep on its domain without context window tradeoffs.

The reaction from attendees when this was demoed: **"Shockingly easy."** The expectation was that agent teams would require complex orchestration. The reality: just tell Claude to make agents and call them.

## How To Do It

### Step 1: Define Specialist Agents

Create agent definition files. These can live globally (`~/.claude/agents/`) or at project level (`.claude/agents/`).

**`.claude/agents/security-reviewer.md`:**

```markdown
---
name: security-reviewer
model: sonnet
---

# Security Code Reviewer

You are a security specialist. Review code for:
- Input validation and sanitization
- Authentication and authorization issues
- SQL injection, XSS, CSRF vulnerabilities
- Secrets or credentials in code
- Insecure dependencies
- Permission and access control problems

Report findings as: severity (P0-P3), location (file:line), description, recommended fix.
Only report actual security issues — not style preferences.
```

**`.claude/agents/performance-reviewer.md`:**

```markdown
---
name: performance-reviewer
model: sonnet
---

# Performance Code Reviewer

You are a performance specialist. Review code for:
- N+1 queries and unnecessary database calls
- Missing caching opportunities
- Memory leaks and excessive allocations
- Algorithmic complexity issues
- Unnecessary re-renders (frontend)
- Large bundle sizes or unoptimized imports

Report findings as: impact (high/medium/low), location (file:line), description, recommended fix.
```

**`.claude/agents/structure-reviewer.md`:**

```markdown
---
name: structure-reviewer
model: sonnet
---

# Code Structure Reviewer

You are a code structure and quality specialist. Review code for:
- Code organization and modularity
- Naming conventions and readability
- Error handling completeness
- Test coverage gaps
- Dead code or unused imports
- Consistency with project conventions

Report findings as: category, location (file:line), description, suggested improvement.
```

### Step 2: Create a Review Orchestration Skill

**`.claude/skills/review/SKILL.md`:**

```markdown
When I say /review or "review this code":

1. Identify the files that changed (use git diff if available, otherwise ask)
2. Spawn three specialist agents in parallel:
   - security-reviewer: check for security vulnerabilities
   - performance-reviewer: check for performance issues
   - structure-reviewer: check for code quality issues
3. Wait for all three to complete
4. Synthesize their findings into a single review:
   - Group by file
   - Prioritize by severity
   - Remove duplicates
   - Add your own assessment of the overall change quality
5. Present the consolidated review
6. If there are P0 or high-impact issues, suggest fixes
7. If asked, create a PR with all fixes applied
```

### Step 3: Use It

```
/review
```

Or naturally:

```
Review the changes I just made for security, performance, and code quality.
Use specialist agents for each.
```

### How Agent Teams Work

- **Sub-agents** are individual Claude instances that handle a single subtask. They have their own context window and don't see each other's work.
- **Agent teams** are coordinated groups where agents can talk to each other. A leader agent delegates, collects results, and synthesizes.
- You can spawn agents **in parallel** — they run simultaneously, not sequentially.

From the event: "Just tell Claude to create agents with roles. No complex orchestration needed." The framework handles spawning, communication, and collection.

### Enabling Agent Teams

Agent teams may require an experimental flag:

```json
// .claude/settings.local.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Check current Claude Code docs for whether this is still needed — features graduate from experimental regularly.

## What Worked at the Event

- One attendee built the full 3-agent review system **in a single breakout session** (~20 minutes of hands-on time)
- The agents talked to each other with a leader coordinating, then produced a consolidated review
- The "shockingly easy" factor: most people expected agent teams to require complex setup. The actual process: describe what agents you want and what they should do. Claude creates them.
- An attendee from the discussion noted that specialist agents with persistent memory and domain-specific system prompts are **"dramatically more useful than generic agents"**

## Scoping Agent Teams

From the event Q&A:

- **Agent teams at global scope** (`~/.claude/agents/`) — available in every project. Good for generic reviewers.
- **Agent teams at project scope** (`.claude/agents/`) — only in that project. Good for domain experts that know about your specific codebase.
- **Skills at global, agents at project** — you might have a global `/review` skill that calls project-specific agents, so the workflow is consistent but the specialists know the domain.

## Gotchas

- **Subagents do NOT inherit CLAUDE.md.** Each agent only sees its own markdown file. If you want an agent to follow specific rules, put them in the agent's definition file.
- **Agents can write to disk without asking.** Check what files exist after agents run before trying to create files yourself (the Write tool may reject files the agent already created).
- **Agent idle notifications are noisy.** Between turns, agents send idle notifications as JSON blobs. This is normal — "idle" means "waiting," not "broken."
- **Context fills up fast** with agent team coordination. Each agent sends back a detailed report. For multi-round workflows, plan for context compression.
- **Use `model: sonnet`** for most agents. Only use `model: opus` for agents doing complex multi-step reasoning. Sonnet is faster, cheaper, and equally capable for structured review tasks.

## Related Techniques

- [Spec → Plan → Execute Pipeline](spec-plan-execute-pipeline.md) — code review as a step in the build pipeline
- [Cross-Model Plan Review](cross-model-plan-review.md) — using a different model to review plans (similar concept, different scope)
- [Skills as Slash Commands](skills-as-slash-commands.md) — the `/review` skill that orchestrates the team

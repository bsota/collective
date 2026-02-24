# CLAUDE.md Architecture & Scoping

**Difficulty:** Intermediate
**Built during BSOTA #1:** Discussed extensively — the most persistent question of the evening

---

## What It Is

CLAUDE.md is a file at your project root (or globally at `~/.claude/CLAUDE.md`) that gives Claude persistent context about how to work in that environment. The architecture question — what goes where, global vs. project, how to keep it from bloating — was the most frequently raised topic at the event.

## Why It Matters

Organization anxiety was the #1 unresolved pain point at BSOTA #1. Multiple attendees asked variations of the same question: "Where do things go? Root vs. project CLAUDE.md? Skills vs. hooks? Global vs. local? What if they conflict?"

A bloated CLAUDE.md wastes context tokens. A disorganized one creates confusion. Getting the architecture right means Claude loads the right context at the right time without you thinking about it.

## The Index Pattern

**Everett's recommendation (and the consensus from the event):** Keep CLAUDE.md small. Use it as an index — a directory pointing to skills and tools, not a monolithic manual.

```markdown
# CLAUDE.md

## Project
This is [project name]. [One sentence description.]

## Skills
- `/commit` — see `skills/commit/SKILL.md`
- `/spec` — see `skills/spec/SKILL.md`
- `/review` — see `skills/review/SKILL.md`

## Rules
- Always run typecheck before committing
- Never modify files in `config/production/`
- Use conventional commit messages

## Context
- Architecture decisions: `docs/architecture.md`
- API conventions: `docs/api-conventions.md`
```

Claude reads CLAUDE.md every session. If it's small and structured, Claude loads the index quickly and knows where to find detailed instructions when needed. If it's a 500-line monolith, it burns context on instructions that may not be relevant to the current task.

## Global vs. Project Scoping

| Location | Scope | Use For |
|----------|-------|---------|
| `~/.claude/CLAUDE.md` | All projects | General preferences, global workflow rules, cross-project skills |
| `<project>/.claude/CLAUDE.md` or `<project>/CLAUDE.md` | This project only | Project-specific conventions, architecture context, domain-specific skills |

### What Goes Global

- Code review preferences
- Commit message format
- General coding standards you use everywhere
- Communication style preferences
- Safety rules (never delete without confirmation, etc.)

### What Goes Project-Level

- Project architecture and conventions
- Domain-specific terminology
- Project-specific skills (e.g., deployment procedures for this app)
- Context about the codebase that only matters here

### Conflict Resolution

**Convention: most local wins.** If your global CLAUDE.md says "use tabs" and your project CLAUDE.md says "use spaces," the project-level instruction takes precedence.

From the event discussion:
- Claude will usually flag obvious conflicts and ask which to follow
- Specify project overrides explicitly with reasoning: "For this project, override the global preference because [reason]"
- Don't create conflicts intentionally — it wastes time resolving them every session

## Skills Scoping

Skills follow the same pattern:

| Location | Scope |
|----------|-------|
| `~/.claude/skills/commit/SKILL.md` | Available as `/commit` in ALL projects |
| `.claude/skills/deploy/SKILL.md` | Available as `/deploy` in this project only |

**From the event discussion on what to put where:**

A code reviewer agent makes sense at global scope — you want it available everywhere. A domain expert agent that knows about your specific app's data model makes sense at project scope — it's only useful in that project.

Lee's approach: "My global skills are things I use across every project — commit workflows, code review, general writing. My project-specific skills are domain-specific — like content generation for a particular product. If it only makes sense in one context, it lives at the project level."

## Hooks Scoping

Hooks in `~/.claude/settings.json` apply globally. Hooks in `.claude/settings.json` (project-level) apply to that project.

Like skills, **most local wins** on conflict. But hooks are more dangerous to conflict on because they're mandatory — they fire whether you want them to or not. Be especially careful about conflicting hooks.

## Signs Your CLAUDE.md Needs Refactoring

- It's over 100 lines
- You have instructions in it that only apply to specific tasks (move them to skills)
- Claude is loading context you don't need for most sessions
- You have the same instructions duplicated across multiple files
- `/insights` tells you Claude is ignoring or misinterpreting your instructions

**The fix:** Ask Claude to assess and refactor it. From the event: "Have you asked Claude to assess what's wrong or what could be optimized about your root CLAUDE.md?"

## Gotchas

- CLAUDE.md consumes context tokens every session. Bloat directly reduces the context available for your actual work.
- Subagents do NOT inherit CLAUDE.md. If you use agent teams, each agent only sees its own markdown file. You need explicit workflow rules in each agent's prompt.
- Don't worry about getting the architecture perfect on day one. Start with a simple CLAUDE.md and refactor when it gets unwieldy.
- The `.claude` folder at root stores session data too — it's not just configuration. Don't manually reorganize it.

## Related Techniques

- [Skills as Slash Commands](skills-as-slash-commands.md) — the skills that CLAUDE.md indexes
- [Context Routing](context-routing.md) — automated context updates that keep your files current
- [Insights-Driven Workflow](insights-driven-workflow.md) — discover what rules to add to CLAUDE.md

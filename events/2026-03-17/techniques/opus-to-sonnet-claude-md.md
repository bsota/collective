# Opus-to-Sonnet CLAUDE.md Technique

**Difficulty:** Intermediate
**Source:** Breakout share-back discussion

---

## What It Is

Use Claude Opus to write a detailed CLAUDE.md that's explicitly designed for Claude Sonnet. Tell Opus that the target model is less capable and needs more explicit instructions. Sonnet then operates closer to Opus quality at Sonnet cost.

## Why It Matters

Opus is more capable but slower and more expensive. Sonnet is faster and cheaper but needs more guidance. This technique captures Opus-level judgment in a CLAUDE.md file that Sonnet can follow — giving you most of the quality at a fraction of the cost for ongoing work.

This is especially valuable for:
- Projects where you've done the initial architecture with Opus and want Sonnet to handle implementation
- Consulting work where you want to minimize token costs across multiple client projects
- CI/CD agents that run frequently and benefit from lower per-run costs

## How To Do It

### Step 1: Prompt Opus to Write the CLAUDE.md

Open Claude Code with Opus (or use the API) and give it this kind of prompt:

```
I need you to write a CLAUDE.md file for this project. The file will be read by
Claude Sonnet, which is a less capable model than you. Write the instructions
assuming the reader needs more explicit guidance — spell out patterns that you
would intuit, explain the reasoning behind architectural decisions, and include
concrete examples for ambiguous situations.

The project is [describe your project]. The key patterns are [describe patterns].
The common mistakes to avoid are [describe pitfalls].
```

### Step 2: Review and Refine

Opus will produce a CLAUDE.md that's more explicit and detailed than what you'd normally write. Review it for:
- Are the instructions clear enough that someone unfamiliar with the project could follow them?
- Are common edge cases addressed?
- Are the "why" explanations included, not just the "what"?

### Step 3: Use Sonnet with the CLAUDE.md

Switch to Sonnet for day-to-day work. The detailed CLAUDE.md compensates for the capability gap.

### Reusable Baseline

Daniel's consulting approach: build a CLAUDE.md that captures your code preferences (not company IP) and use it as a baseline across new projects and clients. The general-purpose section stays the same; project-specific sections get added on top.

## Example: What Opus Adds

A CLAUDE.md you'd write yourself might say:

```markdown
## API Patterns
- Use REST conventions
- Return proper status codes
```

Opus writing for Sonnet might produce:

```markdown
## API Patterns
- All endpoints follow REST conventions: GET for reads, POST for creates,
  PUT for full updates, PATCH for partial updates, DELETE for removals
- Status codes: 200 for success, 201 for created, 400 for client errors
  (include a `message` field explaining what's wrong), 404 for not found,
  500 for server errors (log the full error, return a generic message)
- NEVER return 200 with an error in the body — use proper HTTP status codes
- Pagination: use cursor-based pagination with `next_cursor` and `limit` params
- Example: GET /api/users?limit=20&next_cursor=abc123
```

The extra specificity prevents Sonnet from making judgment calls that Opus would get right but Sonnet might not.

## What to Watch Out For

- **Don't include company IP.** The reusable baseline should capture *your* code preferences, not proprietary patterns.
- **Update as Sonnet improves.** Model capabilities change. What Sonnet needs spelled out today, it may handle implicitly in 3 months. Revisit periodically.
- **This doesn't replace Opus for everything.** Novel architectural decisions, complex debugging, and ambiguous requirements still benefit from Opus-level reasoning. Use this technique for well-understood implementation work.

## Related Techniques

- [CLAUDE.md Architecture](../2026-02-17/techniques/claude-md-architecture.md) — How to structure CLAUDE.md files (BSOTA #1)

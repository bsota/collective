# Context Routing

**Difficulty:** Intermediate
**Built during BSOTA #1:** Demoed by Lee — core technique in her personal command center workflow

---

## What It Is

Use hooks to automatically route information to the right context files after specific events. When a feature is built, documentation updates go to the right folder. When a decision is made, it gets logged in the decision log. When security changes happen, the security context file gets updated. No manual filing — the system routes information to where it belongs.

## Why It Matters

The value of persistent context (CLAUDE.md, skills, project docs) degrades if the information is stale. Context routing keeps your files current without manual effort. Every completed task automatically updates the relevant documentation, so the next session starts with accurate context.

Lee described this at the event as central to her personal command center workflow: "When my spec skill has been fully executed, I have a hook that triggers the documentation skill. It routes context to specific folders — security, user permissions, whatever. It gives a day-by-day log of what has been completed."

## How To Do It

### Basic Pattern: Post-Execution Documentation

After Claude finishes building a feature, automatically update documentation:

**Create a documentation skill** (`.claude/skills/document/SKILL.md`):

```markdown
After completing a feature implementation:

1. Identify which domain areas were affected (security, API, database, UI, etc.)
2. For each affected area, update the corresponding documentation file:
   - Security changes → `docs/security.md`
   - API changes → `docs/api.md`
   - Database changes → `docs/database.md`
   - UI changes → `docs/ui.md`
3. Add a timestamped entry describing:
   - What was changed
   - Why it was changed
   - Any decisions made during implementation
4. Update `CHANGELOG.md` with a summary entry
5. If any new dependencies were added, update `docs/dependencies.md`
```

**Wire it up with a hook** — after execution completes, Claude runs the documentation skill:

You can add to CLAUDE.md:

```markdown
## Post-Build Rules
After completing any feature implementation, automatically run the documentation
skill to update all affected context files. Do not wait to be asked.
```

Or use a PostToolUse hook for more deterministic behavior.

### Decision Logging

Track decisions made during implementation:

```markdown
## Decision Log Rules
When a non-trivial decision is made during implementation (choosing between
approaches, selecting a library, defining an API contract), log it to
`docs/decisions.md` with:
- Date
- Decision made
- Alternatives considered
- Reasoning
```

This creates an audit trail. When you or a future collaborator asks "why did we do it this way?", the decision log has the answer.

### Session End Context Sync

Lee's personal command center uses an end-of-session skill that wraps all context:

```markdown
At the end of each work session:

1. Summarize what was accomplished this session
2. Update affected project context files with new information
3. Update the task list (close completed items, add new ones discovered)
4. Note any open questions or blockers for the next session
5. Write a session log entry to `context/sessions/YYYY-MM-DD.md`
```

The result: every session's learnings persist into the next session automatically.

### Cross-Project Context Routing

If you work on multiple projects, your global CLAUDE.md can route information across them:

```markdown
## Cross-Project Context
When working in Project A and discovering information relevant to Project B,
note it in `~/projects/project-b/context/incoming.md` with the source and date.
```

This is how a personal command center becomes genuinely useful — information from any context routes to where it's needed.

## Advanced: Hook-Triggered Documentation

For fully automated routing, use hooks that fire when specific tools complete:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'File written — check if documentation needs updating'"
          }
        ]
      }
    ]
  }
}
```

This is a lightweight nudge. For full automation, combine with skills:

1. PostToolUse hook detects a file was written
2. Hook injects a reminder: "Check if this change needs documentation"
3. Claude reads the documentation skill and updates the right files

## What Worked at the Event

- Lee demonstrated context routing as the backbone of her personal command center — after any substantive exchange, all affected context files get updated automatically
- The spec → execute → document → commit pipeline uses context routing for the documentation step
- Multiple attendees identified this as the technique that turns a one-time project into a system that compounds over time

## Gotchas

- Context routing only works if your folder structure is sensible. If everything is in one giant file, there's nowhere to route to. Start with separate files per domain.
- Don't over-route. Not every small change needs documentation. Set thresholds: only log decisions, not implementation details.
- Automated documentation can get verbose. Periodically review and clean up auto-generated entries.
- The session-end skill needs to be invoked — it's not truly automatic unless you wire it to a hook. Consider a Stop hook that triggers a lightweight context sync.

## Related Techniques

- [CLAUDE.md Architecture](claude-md-architecture.md) — the file structure that context routing targets
- [Spec → Plan → Execute Pipeline](spec-plan-execute-pipeline.md) — context routing as a step in the build pipeline
- [Personal Command Center](personal-command-center.md) — the system that benefits most from context routing

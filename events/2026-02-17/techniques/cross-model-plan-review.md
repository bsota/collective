# Cross-Model Plan Review

**Difficulty:** Advanced
**Built during BSOTA #1:** Discussed — identified as high-potential but not fully implemented during the event

---

## What It Is

Before executing a plan that Claude Code creates, send it to a second model (Codex, Gemini, etc.) for review. The second model critiques the plan, identifies blind spots, and suggests improvements. You iterate on the plan before any code is written.

## Why It Matters

One attendee at the event described spending 40+ minutes in planning mode per session. The planning phase is where the most important decisions happen — and a single model reviewing its own plan has inherent blind spots. A second model brings a different perspective, catches assumptions the first model made, and often identifies edge cases that were missed.

The broader pattern: use the strengths of multiple models. Claude for planning, Codex for critique, then back to Claude for execution.

## How To Do It

### Manual Approach

1. Tell Claude to create a detailed plan:
   ```
   Plan how to implement [feature]. Don't write any code yet — just the plan.
   ```

2. Copy the plan output. Open Codex (or another model):
   ```
   Review this implementation plan. What's missing? What could go wrong?
   What would you change?

   [paste plan]
   ```

3. Take Codex's feedback back to Claude:
   ```
   Here's feedback on your plan from a second review:
   [paste feedback]

   Revise the plan to address these concerns, then present the updated version.
   ```

4. Review the revised plan. When satisfied: "Execute."

### Semi-Automated Approach

Create a skill that automates the review step:

```markdown
When I say /review-plan:

1. Take the current plan (from plan mode or the most recent spec file)
2. Run Codex in headless mode to review it:
   - "What's missing from this plan?"
   - "What edge cases aren't handled?"
   - "What could go wrong during implementation?"
3. Present Codex's feedback alongside the original plan
4. Ask me whether to revise the plan based on the feedback
5. If yes, update the plan and present the revised version
```

### Headless Codex Integration

If Codex has CLI support, Claude can call it programmatically:

```bash
codex exec "Review this implementation plan and identify blind spots: $(cat plan.md)"
```

The output goes to stdout, which Claude can read and incorporate.

**Note from the event:** As of Feb 2026, Codex's API availability varies. Check current docs for programmatic access options.

### Fully Automated Pipeline (Aspirational)

The most ambitious version discussed at the event:

1. Claude writes a plan (triggered by "let's build" keyword)
2. A hook detects plan completion
3. The hook automatically sends the plan to Codex for review
4. Codex's feedback is injected back into Claude's context
5. Claude revises the plan
6. The revised plan is presented for human approval
7. On approval, Claude executes

No one built this end-to-end during the event, but the pieces exist. The missing piece is a reliable "plan finished" hook — `SubagentStop` with a `Plan` matcher is the closest available event.

## When This Is Worth It

- **Large features** that will take significant implementation time. A 30-minute plan review can save hours of rework.
- **Security-sensitive code** where a second perspective catches vulnerabilities.
- **Unfamiliar domains** where you're less able to evaluate the plan yourself.
- **High-stakes changes** — migrations, auth systems, payment flows.

For small changes or well-understood patterns, the overhead of cross-model review isn't worth it. Use judgment.

## What Didn't Work / Limitations

- **No dedicated "plan finished" hook** in Claude Code yet. Automating the handoff from Claude's plan to Codex requires workarounds.
- **Context transfer** between models is manual (copy-paste) unless you build scripting around it.
- **Models may disagree** on approach without clear resolution. The human still needs to decide whose advice to follow.
- **Token costs double** (or more) when you're running plans through multiple models. Worth it for important features; overkill for routine changes.

## Gotchas

- Don't use this as a procrastination mechanism. If the plan is obviously fine, execute it. The review step should catch real issues, not generate theoretical concerns.
- Different models have different strengths. Claude tends to be thorough on architecture; Codex tends to catch practical implementation issues. Use both perspectives.
- The "review the review" loop can go infinite. Set a maximum of 2 revision rounds, then decide.

## Related Techniques

- [Spec → Plan → Execute Pipeline](spec-plan-execute-pipeline.md) — the pipeline that this review step plugs into
- [Agent Teams for Code Review](agent-teams-code-review.md) — similar concept applied to code review instead of plan review

# Audit the Harness When a New Model Ships

**Difficulty:** Beginner
**Built during BSOTA #5:** No — surfaced as a shared ritual

---

## What It Is

When a new frontier model drops, your first task isn't to use it on your real work — it's to point it at your own setup and have it tell you what's stale.

Your harness was tuned for the previous generation. A new model has different attention behavior, different tool-call preferences, different opinions about how much context to gather autonomously. Patterns you encoded as guardrails to compensate for the *old* model's failure modes may now be actively making the new model worse.

## Why It Matters

Multiple BSOTA #5 attendees described doing this independently. The shared shape:

1. New model drops
2. Update the binary / pick the new model in your tool
3. Open your harness — `~/.claude/`, CLAUDE.md files, skills, hooks, agent definitions — and ask the new model to audit it
4. Apply the easy wins immediately
5. *Then* let it touch your actual work

One attendee put it: **"As it went through and did an audit on the harness, it found some really good areas of optimization. So I fully took advantage of that right off the bat."** Then they had it audit the code itself — which turned up less, but gave them confidence that the harness layer was the leverage point.

## How To Do It

### Step 1: Run the harness audit

Open a fresh session in any project that's representative of your work. Pin the new model. Then:

```
Audit my Claude setup for things that may be stale or counter-productive
for your generation. Look at:
- The CLAUDE.md files in this repo and in ~/.claude/
- My skills in ~/.claude/skills/
- My hooks in ~/.claude/hooks/
- My agent definitions
- My settings.json

For each finding, tell me: what's there, why it may be stale,
and whether to remove, rewrite, or leave alone.
```

Read the report. Don't apply blindly — the model has been alive for a week and is generalizing.

### Step 2: Run the code audit (cheaper signal)

```
Audit this codebase for areas where the prior model generation's
patterns may have left low-hanging cleanup. Focus on:
- Over-defensive error handling
- Stale comments referencing the model
- Compatibility shims for behavior that's no longer needed
- Tests that exercise the old model's failure modes
```

Less likely to find much, but high-confidence when it does.

### Step 3: Re-run a task the old model couldn't do

If you've been holding a task the prior generation kept failing on — try it now. This is the test for whether the new tier *unlocks* something, not just whether it executes faster. One attendee's rule: **"If there's a new generation, I'll throw some older tasks that the previous models couldn't solve."**

### Step 4: Don't pre-optimize

Skip elaborate prompt-tuning experiments in the first few days. Your sense for the model is wrong; let it form by use.

## What Worked at the Event

- One attendee found multiple harness optimizations on Fable 5 day-1
- A side project that had grown unwieldy got a clean replan from Fable 5 (though the model was pulled mid-effort)
- Several people noticed Fable 5 was *more autonomous* — it would attempt rather than ask. That made some harnesses (which assumed clarifying questions) suddenly chatty when they shouldn't have been

## Gotchas

- **Don't burn the harness down.** First-impression audits over-recommend deletion. Sit with the findings for a day.
- **Cache invalidation.** If your skill or hook references a model name or behavior that's changed, the model will likely notice — but it'll happily rewrite working code that *isn't* stale. Be surgical.
- **The model may be wrong about itself.** Frontier models within their first week have weak self-knowledge. Treat the audit as a peer review, not a spec.

## Related

- [Conductor model-switching](conductor-model-switching.md) — how to actually escape stuck threads on deprecated models
- [Agent personas vs. skills](agent-personas-vs-skills.md) — what to think twice about keeping

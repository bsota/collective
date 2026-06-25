# Conductor Model-Switching (Escape Stuck Threads)

**Difficulty:** Beginner
**Built during BSOTA #5:** No — surfaced as a workaround for a real pain experienced by multiple attendees

---

## What It Is

Use a tool that lets you swap which model a session runs on, so that when a model gets deprecated, restricted, or pulled, you don't lose the conversation context.

The specific failure mode this addresses: Fable 5 was released and then pulled (export controls). Anyone whose long-running threads were anchored on Fable 5 — in Cloud Cowork or the Cloud Desktop app — found those threads stuck on a model they couldn't use anymore, with no migration path. **"I had to kinda start again on each one."**

Conductor solves this. Cursor solves a version of this. Cloud Cowork and the Anthropic chat app do not.

## Why It Matters

Frontier-model life cycles are short and unpredictable. Models get deprecated, restricted, throttled, or replaced — sometimes within a week of release. If your tool of choice doesn't let you swap the model under an existing session, the cost of a single deprecation is "every in-flight conversation, gone."

Beyond the survival case, mid-session switching also lets you:
- Drop to a cheaper model once a task narrows
- Promote a stuck task to a stronger model without losing context
- Run the same prompt across Claude, GPT, and an open-source model and compare side by side

## How To Do It

### Option A: Conductor (recommended at BSOTA #5)

1. Install [Conductor](https://conductor.build/) — Mac app, uses your existing Claude / Codex / Cursor subscriptions
2. Open any workspace
3. The model picker in each session lets you switch between Claude variants, Codex, and (newly) open-source models like GLM 5.2 via OpenCode
4. When a model goes away, pick a new one on the same workspace — your work tree, branch, and any session context Conductor manages all stay

Conductor uses the Claude Agent SDK under the hood. Anthropic had briefly blocked SDK access for client tools; that block was reversed roughly a week before BSOTA #5.

### Option B: Cursor

Cursor supports multi-model selection per chat. Less Git-oriented than Conductor, but covers the model-switching case.

### Option C: Roll your own with the Agent SDK

If you're building tooling, the SDK exposes the model selection per call. The cost is that you also own session persistence, work tree management, and everything else Conductor wraps.

## Trade-offs

Conductor is opinionated about Git. **"Everything is Git oriented."** That's a feature for code work and a tax for knowledge work.

The room consensus from BSOTA #5:

- **Use Conductor if:** your work revolves around branches, commits, and PRs
- **Don't use Conductor if:** you're working on knowledge work, single-file projects, or anything not headed for a merge

If you're non-technical and your workflow is "open Cursor, edit a couple of files," the Conductor switching cost may exceed the model-survival benefit. If you're juggling 4 work trees across 3 projects, it's the other way around.

## What Worked at the Event

- Everett demoed building a new feature live during BSOTA #5 by opening a fresh workspace in Conductor and dispatching it to Opus 4.7 while the demo continued
- Conductor opens directly into Cursor, VS Code, Xcode, or a terminal of your choice — so the "switch tools" question becomes "click a button," not "manage another set of paths"
- Spotlight feature (Conductor): for full-stack dev, a single Docker build at the repo root is shared across worktrees, so you don't spin up duplicate stacks per branch

## Gotchas

- Conductor is Mac-only currently
- The "personal command center" pattern from BSOTA #1 doesn't apply here — Conductor is project- and Git-anchored, not a general workspace
- If a model goes away mid-run *while it's executing*, you'll still lose the in-progress result. Switching saves the conversation, not the live tool call

## Related

- [Audit the harness when a new model ships](audit-the-harness-on-new-model.md) — what to do after the switch
- BSOTA #1: [personal-command-center.md](../../2026-02-17/techniques/personal-command-center.md) — a different mental model for non-Git work

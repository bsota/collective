# Techniques — BSOTA #1 (Feb 17, 2026)

Standalone technique guides extracted from the event transcript and breakout sessions. Each guide is self-contained — you can implement any technique without reading the others.

## Index

| Technique | Difficulty | What It Does |
|-----------|-----------|-------------|
| [Insights-Driven Workflow](insights-driven-workflow.md) | Beginner | Use `/insights` to discover repeated friction, then build skills and hooks to eliminate it |
| [Personal Command Center](personal-command-center.md) | Beginner | Set up a personal project folder with task tracking, notes, and context routing — no coding background needed |
| [Skills as Slash Commands](skills-as-slash-commands.md) | Beginner | Turn repeated prompts into reusable `/command` shortcuts |
| [Audio Notification Hooks](audio-notification-hooks.md) | Intermediate | Play different sounds when Claude finishes a task vs. needs permission |
| [CLAUDE.md Architecture](claude-md-architecture.md) | Intermediate | How to scope CLAUDE.md, skills, and hooks across global and project levels |
| [Context Routing](context-routing.md) | Intermediate | Use hooks to trigger documentation skills and route context to specific folders |
| [Spec → Plan → Execute Pipeline](spec-plan-execute-pipeline.md) | Intermediate | Automate the full build loop: spec writing → plan review → execution → code review → documentation |
| [Sandboxing Claude Code](sandboxing-claude-code.md) | Intermediate | Restrict Claude Code to a single directory using OS-level permissions |
| [Agent Teams for Code Review](agent-teams-code-review.md) | Advanced | Build a multi-agent code review system with specialist roles |
| [Cross-Model Plan Review](cross-model-plan-review.md) | Advanced | Use a second model (Codex) to review Claude's plans before execution |

## How to Use These

1. Pick a technique that matches your current workflow pain
2. Read the guide — each one includes working config/code you can copy
3. Implement it in your own setup
4. If you improve on it, open a PR

## Difficulty Levels

- **Beginner** — Works if you just installed Claude Code today. No terminal expertise needed.
- **Intermediate** — Assumes you're comfortable with Claude Code basics and can edit JSON config files.
- **Advanced** — Requires understanding of multi-agent patterns and willingness to experiment with emerging features.

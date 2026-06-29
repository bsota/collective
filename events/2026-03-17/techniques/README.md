# Techniques — BSOTA #2 (Mar 17, 2026)

Standalone technique guides extracted from Daniel's LunchTable.ai case study, the Conductor live demo, and group discussion. Each guide is self-contained — you can implement any technique without reading the others.

## Index

| Technique | Difficulty | What It Does |
|-----------|-----------|-------------|
| [Parallel Agents with Conductor](parallel-agents-with-conductor.md) | Intermediate | Run 3–5 Claude Code agents simultaneously on isolated branches using Conductor |
| [Test Harnesses as AI Bumpers](test-harnesses-as-ai-bumpers.md) | Intermediate | Write tests that prevent AI agents from drifting off-intent during implementation |
| [Instant Local Dev](instant-local-dev.md) | Intermediate | Docker Compose + Tilt setup for 30-second local environments that support parallel agents |
| [Voice-to-Text Workflow](voice-to-text-workflow.md) | Beginner | Replace typing prompts with voice dictation for faster, less taxing agent interaction |
| [Opus-to-Sonnet CLAUDE.md](opus-to-sonnet-claude-md.md) | Intermediate | Use Opus to write detailed instructions that make Sonnet perform closer to Opus quality |
| [Task Decomposition for Parallel Agents](task-decomposition-for-parallel-agents.md) | Advanced | Break work into structurally independent tickets that agents can safely execute in parallel |
| [Mental Health for AI Practitioners](mental-health-for-ai-practitioners.md) | Beginner | Practical strategies for avoiding burnout when working with parallel AI agents |

## How to Use These

1. Pick a technique that matches your current workflow pain
2. Read the guide — each one includes working config/code you can copy
3. Implement it in your own setup
4. If you improve on it, open a PR

## Difficulty Levels

- **Beginner** — No special tools needed. Applicable to any Claude Code user.
- **Intermediate** — Assumes you're comfortable with Claude Code and basic dev tooling (Docker, Git branches).
- **Advanced** — Requires understanding of project management patterns and parallel execution tradeoffs.

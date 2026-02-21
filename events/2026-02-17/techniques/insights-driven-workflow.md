# Insights-Driven Workflow

**Difficulty:** Beginner
**Built during BSOTA #1:** Yes — multiple attendees ran this live and built skills from the results

---

## What It Is

The `/insights` command analyzes your Claude Code session history and generates personalized recommendations for skills, hooks, and workflow improvements based on your actual usage patterns. The technique is using those recommendations as the starting point for building your customized setup — not guessing what you need, but letting your own history tell you.

This was the single highest-leverage activity of the BSOTA #1 evening. Every attendee who ran it got immediately actionable feedback.

## Why It Matters

Most people set up Claude Code and just use it. They don't know what they're doing repeatedly, where they're losing time, or what patterns they've developed unconsciously. `/insights` surfaces all of that:

- Prompts you type over and over (→ turn them into skills)
- Behaviors you correct Claude on repeatedly (→ add rules to CLAUDE.md)
- Places where you use sub-agents when agent teams would be better (or vice versa)
- Test-driven development patterns that could be improved
- Workflow friction you've normalized

## How To Do It

### Step 1: Run /insights

Open Claude Code in any project and type:

```
/insights
```

Claude will analyze your `.claude` folder — your session history, configuration, and usage patterns. It generates a shareable report covering:

- What you do well
- Where things go wrong
- Recommended rules, hooks, and skills
- Suggestions for agent usage improvements

**Minimum requirement:** At least one Claude Code project with some session history. Even a month of casual usage produces useful results.

### Step 2: Identify Repeated Friction

Look for patterns in the report like:

- "You frequently ask Claude to write commit messages with specific formatting" → build a `/commit` skill
- "You often run typecheck and ask Claude to fix all errors" → build an `/errors` skill
- "You correct Claude's file organization in 40% of sessions" → add rules to CLAUDE.md
- "You use sub-agents where agent teams would be more efficient" → adjust your delegation patterns

### Step 3: Build Skills from Insights

For each repeated friction point, ask Claude to build a skill:

```
Based on my /insights report, I repeatedly ask you to [specific pattern].
Build me a skill that handles this automatically as a slash command.
```

Claude will create a markdown file in `.claude/skills/` that encodes the behavior. From then on, you call it with a slash command instead of re-explaining every time.

### Step 4: Build Hooks from Insights (Advanced)

For patterns that should fire automatically (not on-demand), create hooks:

```
I want a hook that fires whenever I [trigger event] and automatically [desired behavior].
```

Or use the **Hookify** plugin:

```
Run insights, derive recommendations, create hooks with Hookify.
```

This pipeline — insights → recommendations → hooks — was described during the event as producing a "10x workflow improvement" in a single sitting.

## What Worked at the Event

- **Emily** ran `/insights` for the first time and discovered she was always asking Claude for commit messages. She built her first skill (`/commit`) in the breakout session directly from that insight.
- **Another attendee** built an `/errors` skill for repeated `npm run typecheck` prompts.
- **One attendee's insights report** revealed misuse of sub-agents vs. agent teams and suggested improvements to test-driven development prompts.
- **An attendee analyzed Cursor's SQLite database** using Claude Code — cross-tool meta-learning beyond what `/insights` covers natively.

## Gotchas

- `/insights` only analyzes a subset of your sessions if you have a very long history. It won't look at hundreds of sessions — but the most recent ones are usually the most relevant.
- The recommendations are suggestions, not commands. Use judgment about which ones to implement.
- If you're brand new and have no session history, run `/insights` after a few working sessions — even a week of usage produces useful data.

## Related Techniques

- [Skills as Slash Commands](skills-as-slash-commands.md) — how to build the skills that insights recommends
- [Audio Notification Hooks](audio-notification-hooks.md) — one type of hook insights might suggest
- [CLAUDE.md Architecture](claude-md-architecture.md) — where to put the rules insights recommends

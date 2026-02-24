# Personal Command Center

**Difficulty:** Beginner
**Built during BSOTA #1:** Yes — Lee walked multiple first-time users through this setup

---

## What It Is

A personal project folder managed by Claude Code that serves as your central hub for task tracking, notes, project context, and decision logs. Think of it as a personal operating system — Claude knows what you're working on, stores context between sessions, and can make recommendations based on everything it knows about your work.

This was the primary technique taught to attendees who had never opened a terminal before.

## Why It Matters

Most people use AI through chat windows. Each conversation starts from zero — no memory of past work, no context about your projects, no accumulated knowledge. A personal command center fixes this by giving Claude persistent context about your work, stored in files on your computer.

The result: instead of re-explaining your projects every session, you say "what should I work on today?" and Claude already knows.

## How To Do It

### For Non-Technical Users: Start with Cursor

If you've never used a terminal, **do not start with the terminal.** Start with Cursor:

1. Download [Cursor](https://cursor.com)
2. Create a new folder on your computer called `projects` (or whatever makes sense)
3. Open that folder in Cursor (File → Open Folder)
4. Open the terminal inside Cursor (View → Terminal, or `` Ctrl+` ``)
5. Type `claude` to start Claude Code

You now have the file system visible on the left sidebar and Claude Code running in the terminal. This was the setup that made the difference for beginners at the event — seeing the files removes the anxiety of working blind in a terminal.

### Step 1: Tell Claude to Set Up the System

In Claude Code, type something like:

```
Help me create my personal command center. I want:
- Task tracking
- Notes and journaling
- Project context routing — store context about my projects so you remember what I'm working on
- An end-of-session skill that wraps up what we did

Here are three things I'm working on right now:
1. [Your first project]
2. [Your second project]
3. [Your third project]
```

Claude will create a folder structure, CLAUDE.md file, and initial context files. Let it work — say yes to file creation prompts.

### Step 2: Seed It with Real Content

The system gets useful fast when you give it real information. Ways to seed it:

- **Copy-paste email threads** about a project directly into the chat. Tell Claude: "Start a context folder for this project based on these emails."
- **Describe your projects** in natural language. Claude will organize the information into structured files.
- **Drop PDFs** into a folder and tell Claude to go read them: "I put a PDF in my downloads folder about [topic]. Go grab it and add it to my project context."

### Step 3: Use It Daily

The power comes from accumulation. Each session, Claude reads your context files and knows what you're working on. Useful daily patterns:

- "What should I work on today?" — Claude recommends based on your task list and project context
- "Write me an email about [topic]" — Claude drafts based on all the context it has about the project and people involved
- "Catch me up on [project]" — Claude summarizes what's happened based on stored context

### Step 4: End-of-Session Skill

Ask Claude to create an end-of-session skill:

```
Create a skill that I can run at the end of each work session. It should:
- Summarize what we worked on
- Update relevant context files with new information
- Add any new tasks to my task list
- Note any decisions we made
```

This is what makes the system compound. Every session's learnings get stored for next time.

## What Worked at the Event

- Lee helped one attendee with zero coding experience set up a full personal command center in ~15 minutes using Cursor
- The most powerful teaching moment: Lee saying **"I have no coding background either"** — establishing that this isn't a developer tool, it's a personal productivity system
- Seeding with 3 real projects immediately made the system feel useful rather than abstract
- Lee's key question to get started: **"What kind of things do you do all the time, in your day to day?"** — anchoring the system to real workflow pain

## Gotchas

- Don't overthink the folder structure. Let Claude recommend it based on your projects. You can always reorganize later.
- The system needs a few sessions of seeding before it becomes genuinely useful. Don't expect magic on day one — expect it by day five.
- If you're using Cursor, you're running Claude Code in the terminal panel inside Cursor. It's the same thing. The terminal is just the text interface at the bottom.
- Token costs during exploration are worth it. The value of discovering a workflow that saves hours outweighs experimentation cost.

## Related Techniques

- [CLAUDE.md Architecture](claude-md-architecture.md) — how to structure the CLAUDE.md file that powers your command center
- [Context Routing](context-routing.md) — advanced technique for automatically routing information to the right context files
- [Insights-Driven Workflow](insights-driven-workflow.md) — use `/insights` after a few sessions to discover what to improve

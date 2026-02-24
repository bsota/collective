# Skills as Slash Commands

**Difficulty:** Beginner
**Built during BSOTA #1:** Yes — Emily built `/commit`, another attendee built `/errors`

---

## What It Is

Skills are markdown files that teach Claude Code how to do something specific. When placed in `.claude/skills/<name>/SKILL.md`, they become available as `/name` slash commands. Instead of re-explaining a workflow every session, you encode it once and call it with a shortcut.

## Why It Matters

Every Claude Code user has prompts they type repeatedly. "Commit with a good message." "Run typecheck and fix all errors." "Write a spec before building anything." Skills turn these into one-word commands that encode your exact preferences — file handling, formatting, workflow order, everything.

The difference between a skill and just typing the prompt again: skills encode your **workflow preferences** so you stop re-explaining them. The commit skill doesn't just commit — it knows which files to ignore, what message format you prefer, and whether to push automatically.

## How To Do It

### Step 1: Identify Repeated Prompts

Run `/insights` to see what you ask Claude repeatedly. Or just think about the last week — what prompts did you type more than twice?

Common candidates:
- Commit workflows
- Typecheck/lint → fix cycles
- Code review patterns
- Documentation generation
- Spec/PRD writing before building

### Step 2: Ask Claude to Build the Skill

```
Build me a skill called "commit" that I can call with /commit. It should:
- Run git diff to see changed files
- Group changes into logical commits by feature/area
- Write conventional commit messages
- Never touch untracked files
- Ask me to approve the grouping before committing
- Push after committing
```

Claude will create `.claude/skills/commit/SKILL.md` with the instructions encoded in markdown.

### Step 3: Use It

```
/commit
```

That's it. Claude reads the skill file and follows the instructions.

### Global vs. Project Skills

- **Global skills** in `~/.claude/skills/<name>/SKILL.md` → available in ALL projects as slash commands
- **Project skills** in `.claude/skills/<name>/SKILL.md` → only available in that project
- If names conflict, **project-level overrides global**

**Rule of thumb from the event discussion:**
- Reviewer agents, commit workflows, error-fixing → global (useful everywhere)
- Domain-specific patterns, project-specific conventions → project-level

### Keyword Triggers (Advanced)

You can add trigger words so skills fire automatically without a slash command:

```
Create a skill that triggers whenever I start a prompt with "let's build" or "let's create".
When triggered, automatically write a detailed spec before doing any implementation.
```

This means typing "let's build a login page" automatically invokes your spec-writing skill instead of jumping straight to code.

## Examples from the Event

### Emily's `/commit` Skill

Built from her `/insights` report showing she always asks for formatted commits:

```markdown
Run `git diff --stat` to see changed files (do NOT read file contents).
Group tracked changes into logical commits by feature/area.
Present proposed groups as a numbered list and wait for approval.
After approval: stage files, commit each group with a conventional commit message.
Never touch untracked files. Never re-read diffs you've already seen.
```

### `/errors` Skill

For repeated typecheck fix cycles:

```markdown
Run `npm run typecheck` and fix all errors.
If you have any questions about intended behavior before fixing, ask them first.
Otherwise fix everything and confirm when clean.
```

### Spec-Writing Skill with "let's build" Trigger

```markdown
When triggered by "let's build" or "let's create":
1. Write a detailed spec/PRD for the requested feature
2. Include: requirements, acceptance criteria, technical approach, edge cases
3. Present the spec for review
4. Do NOT write any code until the spec is explicitly approved
5. When approved, execute the full implementation
```

## Skills vs. Hooks

This distinction came up repeatedly at the event:

| | Skills | Hooks |
|---|---|---|
| **Behavior** | Optional — Claude may or may not consult them | Mandatory — fire deterministically every time |
| **Trigger** | Slash command or keyword | Tool execution events (PreToolUse, PostToolUse, Stop, etc.) |
| **Use case** | Workflows you invoke on demand | Safeguards, notifications, automatic context injection |
| **Complexity** | Just markdown | Shell scripts or commands |

**Everett's summary:** "Skills are optional; hooks are mandatory. Use hooks for guaranteed behavior."

## Gotchas

- Skills are markdown files — Claude reads them as instructions, not code. Write them in plain language describing what you want.
- If a skill isn't being followed, it might be too long or buried in a large CLAUDE.md. Keep skills focused on one workflow each.
- Don't create skills for things you only do occasionally. Skills are for **repeated** patterns — if you do it twice a week or more, it's worth a skill.
- Project-level skills override global ones with the same name. Be intentional about naming.

## Related Techniques

- [Insights-Driven Workflow](insights-driven-workflow.md) — discover which skills to build
- [CLAUDE.md Architecture](claude-md-architecture.md) — how skills fit into the broader configuration
- [Spec → Plan → Execute Pipeline](spec-plan-execute-pipeline.md) — a skill-powered build workflow

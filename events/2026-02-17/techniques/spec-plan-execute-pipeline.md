# Spec → Plan → Execute Pipeline

**Difficulty:** Intermediate
**Built during BSOTA #1:** Demoed by Lee and discussed by multiple groups

---

## What It Is

A fully automated build loop: trigger a spec-writing skill → review the spec → say "execute" → Claude builds the entire feature → commits → triggers code review → triggers documentation. You spend most of your time *reading* instead of *building*, because the building is automated.

## Why It Matters

Without this pipeline, building with Claude Code is a back-and-forth conversation: you describe what you want, Claude makes something, you correct it, repeat. With the pipeline, you front-load the thinking into a detailed spec, approve it once, and Claude executes the entire plan end-to-end.

Lee described her current workflow at the event: "A lot of the time building is just spent reading, because I've automated the actual building process to where I really trust what the outcome is going to be."

## How To Do It

### Step 1: Create a Spec-Writing Skill

Ask Claude to build you a skill that writes detailed specifications:

```
Build me a skill called "spec" that triggers whenever I say "let's build" or "let's create".
When triggered, it should:
1. Ask clarifying questions about the feature
2. Write a detailed spec including:
   - Requirements and acceptance criteria
   - Technical approach
   - Edge cases and error handling
   - Security considerations
   - Files that will be created or modified
3. Save the spec as a markdown file
4. Present it for my review
5. Do NOT write any code until I explicitly approve
```

This creates `.claude/skills/spec/SKILL.md` (or at `~/.claude/` for global access).

### Step 2: Review the Spec

This is where you spend your time. Read the spec carefully:

- Are the requirements complete?
- Does the technical approach make sense?
- Are edge cases covered?
- Any security concerns?

If something's off, tell Claude to revise. Iterate on the spec — not the code. It's much cheaper to fix a spec than to fix an implementation.

### Step 3: Execute

When the spec looks right:

```
Execute.
```

Claude builds the entire feature according to the spec. Because the spec is detailed and approved, Claude knows exactly what to do top-to-bottom without stopping to ask questions.

### Step 4: Automated Post-Execution (Optional)

Chain additional steps with hooks:

**After execution completes → trigger code review:**

```
Create a hook that fires after Claude finishes a large implementation.
It should automatically run a code review checking for:
- Security issues
- Performance problems
- Code structure/syntax quality
```

**After code review → trigger documentation:**

```
Create a hook that fires after a code review completes.
It should update the project's documentation files with:
- What was built
- Architecture decisions made
- Change log entry
```

**After documentation → trigger commit (using Emily's /commit skill):**

The full chain: spec → approve → execute → review → document → commit. You only intervene at the approval step.

### Using Plan Mode as an Alternative

Claude Code has a built-in plan mode that accomplishes a similar goal with less setup:

```
/plan
```

Or just describe what you want and Claude will enter plan mode, create a detailed plan, and ask for approval before executing.

**When to use plan mode vs. a spec skill:**
- **Plan mode** — good for one-off features where you don't need a persistent spec
- **Spec skill** — good for repeated workflows where you want consistent spec format and want the spec saved as a file for future reference

### Using Codex to Review Plans

An advanced pattern discussed at the event: before approving Claude's plan, have a second model review it.

```
Take the plan you just created. Run it through Codex for review.
Ask Codex: "What's missing? What could go wrong? What would you change?"
Update the plan based on Codex's feedback, then present the revised version.
```

See [Cross-Model Plan Review](cross-model-plan-review.md) for more on this approach.

## What Worked at the Event

- Lee demonstrated the full pipeline to a group working on a relay race website — within the breakout session, they had a spec skill built and a feature specced
- Multiple attendees were already using plan mode but hadn't considered automating the post-execution steps (review, documentation, commit)
- The "let's build" keyword trigger was a hit — it feels natural to type and automatically invokes the right workflow

## Gotchas

- The spec skill is only as good as the instructions you give it. If your specs are consistently missing something (like security considerations), update the skill.
- Don't skip the review step to save time. A bad spec executed perfectly produces a perfectly wrong feature.
- For very large features, break the spec into phases. Claude can execute one phase at a time with review between each.
- The post-execution hooks (review → document → commit) can be chained, but test each one individually first before connecting them.

## Related Techniques

- [Skills as Slash Commands](skills-as-slash-commands.md) — how to build the spec skill
- [Cross-Model Plan Review](cross-model-plan-review.md) — using a second model to review plans
- [Context Routing](context-routing.md) — the documentation step uses context routing to put information in the right files
- [Agent Teams for Code Review](agent-teams-code-review.md) — the code review step can use multiple specialist agents

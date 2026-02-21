# BSOTA #1 — Full Event Recap

**Building the State of the Art of Claude Code**
February 17, 2026 | The Commons, Hayes Valley, San Francisco
Hosted by Lee Flannery & Everett Kleven

---

## Event Overview

| Field | Value |
|-------|-------|
| **Registered** | 93 |
| **Attended** | ~35–45 |
| **Show rate** | ~38–48% (rain impacted arrivals) |
| **Duration** | 2 hours 19 minutes |
| **Format** | Presentation → breakout building → debrief demos |
| **Recording** | Full audio transcript (Circleback) |

BSOTA #1 was the inaugural event in the Building the State of the Art series — a practitioner community for people working with agentic tools. The premise: everyone works with AI in isolation, but we learn faster together. The event brought ~40 people into a single room at The Commons to share techniques, build together, and contribute learnings to this shared repository.

The scope was strictly **Claude Code in the terminal**. Future events will expand to other tools and agentic paradigms.

---

## How the Evening Went

### Pre-Event Mingling (0:00–18:00)

Attendees arrived through rain. Conversation topics included OpenClaw's recent massive launch event, local gym overlap (several attendees are neighbors in Hayes Valley), and initial experience levels. The room was a genuine mix — from people who had never opened a terminal to daily Claude Code power users with unlimited Codex budgets.

Lee and Everett set up recording equipment on multiple devices to capture all conversations. This was a deliberate part of the event design: record everything, organize it into the shared repo, so nobody misses what others discover.

### Welcome & Framing (18:00–30:00)

Lee set the tone: **"This isn't a lecture. This isn't a workshop. It's a place for us to all come together and share our respective knowledge."**

Key framing:
- Everyone works with these tools in siloed, segmented boxes at home or work. Tonight we fix that.
- We're recording. Everything gets captured and shared in the repo.
- Scope is strictly Claude Code. Future events will be co-created by the group.
- Clapping call-and-response established a lightweight facilitation rhythm that carried through the evening.

Everett's framing: **"The models are good enough. The limitation is us."** He traced the arc from Claude 3.7 Sonnet through GPT-5, Claude 4.5 Opus (December — "something changed"), and the current 4.6 generation. The argument: long-trajectory tasks are now possible, models have good taste, and the bottleneck has shifted to human technique.

### Shared Vocabulary Presentation (30:00–52:00)

Everett delivered a rapid-fire overview of the Claude Code ecosystem. Explicitly not meant to be memorized — everything was already in the repo for Claude to reference. Key concepts covered:

- **Tools** — Actions the AI uses (bash, web search, file read/write). "These are just generic verbs."
- **Commands** — User-initiated slash commands. Shortcuts in the chat terminal.
- **Hooks** — Background code that fires when specific tools run. Safeguards, context injection, deterministic behavior.
- **CLAUDE.md** — "A readme for Claude." Describes how the agent should work in a specific context.
- **Skills** — Markdown files Claude Code can reference. A step past CLAUDE.md for organizing instructions.
- **MCP** — Model Context Protocol for packaging external tools and resources. Everett's assessment: "slow and dumb" — on the downward trend compared to plugins.
- **Plugins** — The preferred way to extend Claude Code. Faster than MCP (standard in/standard out), easier to install, no JSON serialization overhead.
- **Sub-agents & Agent Teams** — Running multiple Claude instances in parallel for research, review, or delegating context window management.
- **The .claude folder** — Where all configuration, session history, and data lives. Root (`~/.claude/`) or project-level.
- **Insights** — Recently released feature that analyzes your `.claude` folder and suggests rules, hooks, and improvements based on usage patterns.

The presentation ran ~7–10 minutes long for the non-technical segment of the audience. One attendee's feedback: "All the keywords are just bouncing off my forehead." This was expected — the slides exist in the repo for Claude to reference, not for humans to memorize.

### Interest Poll (45:00–52:00)

Lee ran a show-of-hands poll on which techniques people wanted to explore:

| Technique | Interest Level |
|-----------|---------------|
| Skills | HIGH — multiple hands, strongest signal |
| Sub-agents | HIGH — "a lot of us love that" |
| Plugins | HIGH — strong enthusiasm |
| Insights | HIGH — added after an attendee asked; universal excitement |
| Hooks | MODERATE |
| CLAUDE.md | LOW-MODERATE — but the organization anxiety in the room suggested this was actually the biggest need |
| Agent teams | LOW-MODERATE — low interest but generated the most impressive demos |
| MCP | LOW — "on the decline" |

### Breakout Building Sessions (59:00–1:56:00)

Groups self-organized by interest. Maximum team size of 4–5. Each group was asked to record their conversations and learnings.

**What happened in the breakouts:**

**Beginner Installation Group** — Everett and Lee walked 3–4 people through installing Claude Code for the first time. For non-technical participants, the pivot to Cursor was critical — seeing the file system sidebar removed the terminal anxiety. Lee helped one attendee set up a "personal command center" from scratch: create a project folder, tell Claude to set up task tracking, notes, and context routing, seed it with 3 real projects, run an end-of-session skill. The most powerful teaching moment: Lee saying "I have no coding background either."

**Skills & Insights Group** — Emily ran `/insights` for the first time and discovered she was repeatedly asking Claude to write commit messages. She built her first skill directly from that insight — a `/commit` slash command that creates reasonable commit messages, respects `.gitignore`, ignores specified files, and pushes automatically. Another attendee built a `/errors` skill for `npm run typecheck` fixes. The pattern: **Insights → identify repeated friction → build a skill → never repeat that friction again.**

**Hooks & Notifications Group** — One group programmed differentiated audio notification hooks. Different macOS system sounds for permission requests vs. task completion. The practical value: you can walk away from your terminal and *hear* whether Claude finished (heroic chime) or needs your approval (glass ping). This was one of the most immediately useful techniques of the evening.

**Agent Teams Group** — One attendee built a 3-agent code review team in a single breakout session: one agent for security flaws, one for performance, one for code structure/syntax. A coordinating leader synthesizes their findings and submits a PR. The room's reaction when this was demoed: **"Shockingly easy."** Just tell Claude to make agents and call them — no complex orchestration required.

**Sandboxing & Security Group** — A startup founder demonstrated sandboxing Claude Code with a dedicated OS-level user. Only one folder (`~/github/`) has permissions that Claude can access. Everything else on the machine is off-limits. This creates a hard boundary — Claude can do whatever it wants within the sandbox, but can't access the rest of your filesystem.

**Spec → Execute Pipeline Group** — Lee demonstrated her workflow: a skill triggers whenever she says "let's build" → it writes a detailed spec/PRD → she reviews it → says "execute" → Claude builds the entire feature → commits → triggers code review → triggers documentation. The entire build loop is automated except the review/approval step.

**Cross-Model Plan Review Discussion** — Several attendees discussed using Codex to review Claude's plans before execution. One attendee spends 40+ minutes in planning mode per session. The idea: automate the review step by having a second model critique the plan, then iterate before any code is written. No one implemented this during the event, but it was identified as high-potential.

### Debrief & Demos (1:56:00–2:13:00)

This was the highest signal-to-noise portion of the evening. Each group shared what they built:

1. **Emily's commit skill** — Built from `/insights` recommendation. Slash command that handles commit messages, file ignoring, and pushing. Direct insight → skill pipeline.

2. **Repeated prompt skills** — Attendee built skills for prompts they run constantly (`/errors` for typecheck fixes). Skills as "encoded workflow preferences you stop re-explaining every session."

3. **Audio notification hooks** — Different sounds for different hook events. Permission request vs. task completion. Multitask without watching the terminal.

4. **3-agent code review team** — Security, performance, and syntax specialists with a coordinating leader. Submits a PR with all fixes. "Shockingly easy" to set up.

5. **Insights analysis** — One attendee's report showed where they misused sub-agents vs. agent teams, plus test-driven development prompt improvements. Another analyzed Cursor's SQLite chat database with Claude Code — cross-tool meta-learning.

6. **Scoping discussion** — Skills and hooks at `~/.claude/` (global) are accessible everywhere. Project-level overrides global. "Most local wins." Reviewer agents make sense at global scope; domain experts at project scope.

### Key Audience Questions (Throughout)

**"Is there any collection of CLAUDE.md or skills you recommend?"**
Keep CLAUDE.md small — use it as an index/glossary linking to skills and tools. Don't store everything in one file. Vercel has a public skills repo (`npx skills`). Search GitHub for user-generated collections.

**"What if I have conflicting instructions between root and project CLAUDE.md?"**
Convention: most local wins. Claude will likely flag the conflict. Recommendation: don't create conflicts — specify project overrides explicitly with reasoning.

**"How do I handle long documents that don't fit in context?"**
"Hard problem" — acknowledged but unresolved. Base approach: write a script to parse/chunk the data, pre-aggregate in code, pass compact summaries to Claude. RAG and re-ranking for larger datasets. This is an active area of development.

**"Should I worry about token costs during exploration?"**
Everett: "I wouldn't care about that right now. Each time I've spent time worrying about the budget, I ended up distracting myself with engineering that didn't end up mattering."

**"Skills vs. hooks — when do I use which?"**
Skills are optional — the agent may or may not consult them. Hooks are mandatory — they fire deterministically. Use hooks for guaranteed behavior (safety guards, notifications, context injection). Use skills for reference material the agent should have available but doesn't always need.

### Future Planning (2:13:00–2:19:00)

Lee asked the room what to explore next. Responses:

- **Dig deeper on Claude Code** — strong consensus over exploring new tools
- **Personal command center demos** — attendees requested a demo of a mature personal command center setup, showing the progression from a few files to a fully organized system with context routing
- **Claude bot interaction** — proposed having Claude bots interact with each other in Telegram/Discord groups, exchanging skills and insights daily
- **Best practices CLAUDE.md repository** — central file of collective mistakes and recommendations
- **Demo-focused sessions** — "What did you build, and what was the hardest part?"
- **Productionalization** — taking Lovable mockups and adding real functionality (auth, payments, marketplace) using Claude Code in Cursor

---

## Techniques Covered

Every technique discussed or built during the event has been documented as a standalone guide in the [`techniques/`](techniques/) folder:

| Technique | Guide | Built During Event? |
|-----------|-------|-------------------|
| /insights → skills → hooks pipeline | [insights-driven-workflow.md](techniques/insights-driven-workflow.md) | Yes |
| Personal command center for beginners | [personal-command-center.md](techniques/personal-command-center.md) | Yes |
| Spec → plan → execute → review pipeline | [spec-plan-execute-pipeline.md](techniques/spec-plan-execute-pipeline.md) | Demoed |
| Custom skills as slash commands | [skills-as-slash-commands.md](techniques/skills-as-slash-commands.md) | Yes |
| Audio notification hooks | [audio-notification-hooks.md](techniques/audio-notification-hooks.md) | Yes |
| Sandboxing Claude Code | [sandboxing-claude-code.md](techniques/sandboxing-claude-code.md) | Discussed |
| Multi-agent code review teams | [agent-teams-code-review.md](techniques/agent-teams-code-review.md) | Yes |
| CLAUDE.md architecture & scoping | [claude-md-architecture.md](techniques/claude-md-architecture.md) | Discussed |
| Cross-model plan review | [cross-model-plan-review.md](techniques/cross-model-plan-review.md) | Discussed |
| Context routing with hooks | [context-routing.md](techniques/context-routing.md) | Demoed |

---

## Participant Session Notes

Three attendees contributed their own session notes within 48 hours of the event:

- [Ankit Shah](sessions/ankit-shah.md) — Hooks, subagent consolidation (121→31), security patterns, audio notifications, CLAUDE.md configuration
- [Kyle](sessions/kyle.md) — Hooks, global skills, Cursor SQLite data mining, cross-tool workflow analysis
- [Eric Munsing](sessions/eric-munsing.md) — Multi-agent architecture design with specialist teams for a full-stack Python app

---

## Community Signals

**Strong signals from the evening:**
- Spontaneous volunteering — recording breakouts, offering blog posts for the repo
- Future plans and proposals generated organically by attendees, not organizers
- Peer-to-peer connections forming (neighborhood overlap, shared gym, Commons membership)
- Shared identity language — Everett's "we" language, the repo as "our" collective knowledge
- Repeat attendance — one attendee came two nights in a row (Builders Night + BSOTA)
- 3 PRs merged within 48 hours — contribution model validated

**Open questions for BSOTA #2:**
- Will the community stay active on Discord between events?
- Will the first cohort retain AND new people come?
- Can the format sustain monthly cadence?
- Does intimacy break beyond 50 people?
- How do we lower the contribution bar? (Discord-first → curate into repo)

---

## What Worked About the Format

- **"Just tell Claude" as pedagogy.** The most effective teaching was NOT explaining how to do something, but telling people to ask Claude directly. Lee typed "help me create my personal command center" as the instruction for beginners. The tool teaches itself.
- **Insight-driven discovery.** Running `/insights` was the single highest-leverage activity. Personalized, immediately actionable recommendations that converted directly into skills and workflow improvements.
- **Over-the-shoulder learning.** The most transformative moments happened when people could see someone else's screen. Emily watching someone's insights report. Lee showing a beginner the file system. Hearing the actual audio difference between notification sounds.
- **Anchoring to personal problems.** Learning stuck when attached to something a participant was already working on. Abstract explanations bounced off; personal workflow pain activated engagement.
- **Single large breakout vs. planned multiple groups.** Worked better than planned: people self-organized by interest, insights traveled fast across groups, no awkward group formation.

## What to Adjust for Next Time

- Shorten the pre-event social (10 min down from 18)
- Shorten the overview (12 min covering only: what is Claude Code, skills, hooks, `/insights`)
- Start with "everyone run `/insights` right now" as the first activity
- Add a 30-minute checkpoint during the 60-minute breakout
- Structured 20-minute debrief with demos
- 10-minute future planning with voting

---

*This recap was compiled from the full 2h19m event transcript, organizer debrief notes, and the three community-contributed session notes. If you attended and want to add your perspective, open a PR to `sessions/`.*

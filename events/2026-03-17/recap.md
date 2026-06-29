# BSOTA #2 — Full Event Recap

**Building the State of the Art: AI Orchestration with Conductor**
March 17, 2026 | The Commons, Hayes Valley, San Francisco
Hosted by Lee Flannery & Everett Kleven | Featured Presenter: Daniel

---

## Event Overview

| Field | Value |
|-------|-------|
| **Attendees** | ~17 |
| **Duration** | 2 hours 10 minutes |
| **Format** | Presentation → fireside chat → live demo → group build → share-back |
| **Recording** | Full audio transcript (Circleback) |
| **Featured Tool** | Conductor (YC-backed, free) |

BSOTA #2 stepped up from individual Claude Code usage to the orchestration layer — running multiple agents in parallel on isolated branches. Daniel, an Apache Airflow PMC chair and AI consultant, presented a case study rebuilding LunchTable.ai with 2 developers in 2 months, then demoed Conductor live. The session surfaced practical techniques for parallel agent workflows, test-driven AI development, and staying sane while running multiple agents.

---

## How the Evening Went

### Pre-Event Conversations (0:00–5:30)

Attendees shared what they were building: a quant strategies platform pivoting to RL-based reskilling, a product analyst agent that progressively automates data science workflows, and tools for access control in AI development. Lee framed the evening's purpose — social validation from practitioners who live and breathe this work is fundamentally different from asking Claude what works.

### Welcome & Framing (5:30–10:00)

Lee opened with the core thesis behind BSOTA: most AI/agent learning happens alone, and IRL knowledge sharing surfaces signal that online resources can't. This session's scope moved from Claude Code (BSOTA #1) to the orchestration/coordination layer. Everything discovered would be captured in the shared repo.

### Model Landscape & Cognitive Overhang (10:00–20:00)

Everett traced the arc from Claude 3.7 through GPT-5, Claude 4 Opus, and Claude 4.5 Opus — calling December 2025 a potential inflection point where models became "good enough" that capability is no longer the bottleneck.

He introduced the concept of **cognitive overhang**: the intelligence we can extract from current models with existing harnesses is well below what the models are actually capable of. The orchestration/coordination layer — tools like Conductor — is where the leverage is now.

He cited Marc Andreessen on the "Mexican standoff" between designers, PMs, and engineers (each now feels they don't need the others) and Naval's framing that most software is now trivially producible given the right specs.

### Case Study: LunchTable.ai Rebuild (20:00–45:00)

Daniel presented the event's centerpiece — a production rebuild that demonstrated what's possible with the right techniques:

**The situation:** LunchTable connects micro-influencers with brand ambassador deals. $2M spent on offshore dev work produced a broken WordPress site, 2 months from a major client launch (AAA insurance, requiring a full security review). No technical co-founder.

**The approach:** Daniel was given 1 contractor (Will Schultz, SF-based) and 2 months to rebuild from scratch.

**His estimate:** A year ago, this would have taken 6–8 engineers working nights and weekends for 3–4 months. Two developers did it in 2 months and kept most of their weekends.

**The 4 pillars:**

1. **Test harnesses first** — Tests are bumpers for the AI. They prevent agents from finding the local minimum and following the letter of a request rather than the intent. They turned off PR reviews to move fast enough, which made comprehensive tests the only safety net.

2. **Instant local dev** — Docker Compose + Tilt. Full local app in ~30 seconds. CI/CD in 5–6 minutes using cached base images. LocalStack for AWS services. Each parallel agent got its own fully running local environment.

3. **Parallel environments** — Conductor managed Git worktrees so 3–5 agents ran simultaneously, each on an isolated branch with the full app live. Merging one ticket would unlock the next batch of parallelizable work.

4. **Context engineering** — Started with a Lovable mock for product buy-in, then used Claude to reverse-engineer it into failing tests and GitHub tickets. For complex features, Daniel wrote architecture docs and fed them into Conductor to generate epics broken into 20–40 tickets. Better type safety and contracts between front end and back end created smaller, cleaner context for the AI.

Infrastructure was all Terraform so Claude could generate it without anyone touching the AWS console directly. They also ran nightly smoke tests using Claude in Chrome mode — behavioral prompts like "create a user account, try to become a brand ambassador" to catch UX bugs that Playwright wouldn't find.

### Fireside Chat: Judgment, Burnout, and Consulting (45:00–1:15:00)

**AI as a multiplier:** Daniel's central thesis — AI makes good engineers 10x better and bad engineers 10x worse. The ability to produce code is now equal, but judgment is not. The scarce resource is knowing what good code looks like, building proper test harnesses, and understanding what you're deploying.

He referenced *Prediction Machines* (University of Toronto economists): when the cost of code goes down, the cost of good judgment goes up.

**Agent architecture insights:** Research in the past year showed that specialist agent personas (UX designer agent, PM agent, etc.) produce worse results than giving all agents the same context and well-scoped tickets. The right pattern: one orchestrator agent plus many narrow sub-agents that each do a single task or summarize data — keeps orchestrator context clean.

**Mental health:** Daniel cited Pydantic's article "The Human in the Loop is Exhausted" as required reading. His ADHD means he actively guards his dopamine — silences Slack, checks it only at designated times, uses Apple Watch reminders to walk every 30 minutes. Overstimulation warning signs: constantly switching between Slack, Claude, and social media.

Everett raised the broader guilt loop — feeling behind on the state of AI compounds the burnout from coding with AI all day.

**Staying current without burning out:** Daniel's approach — ask Claude to make a single PDF on a new topic, feed it into NotebookLM, get a ~20-minute podcast. Lets you assess whether something is worth a deep dive without the mental cost of going all in.

**"Embrace the stupid":** Pick a tool and run with it until there's significant evidence to switch, rather than constantly evaluating alternatives.

**Junior engineer lesson from LunchTable:** Adding someone more junior mid-sprint failed because there wasn't time to properly onboard them. If adding junior talent, account for real training time.

### Conductor Live Demo (1:15:00–1:35:00)

Daniel demoed Conductor on his personal consultant site using real GitHub issues:

- **Ctrl+N** creates a new workspace — select a GitHub issue and Conductor handles the branch and worktree automatically
- **Built-in shortcuts:** create PR, review PR, fix failing CI/CD (reads logs and reruns automatically)
- **Parallel execution:** Daniel ran 3 workspaces simultaneously — spoke a title change via voice, triggered a code review with a hotkey, merged one while the others kept running
- **Isolation:** Each workspace is a fully isolated directory — no way for one agent to accidentally affect another
- **Multi-repo support:** Can view multiple repos at once and filter/group by repo or status

**Voice-to-text workflow:** Daniel uses a lapel mic at coffee shops. Speaking a prompt takes 10–15 seconds vs. typing, and is far less mentally taxing. "Set and forget" discipline — resist watching agents run. Context-switching to check on them costs more time than an occasional bad outcome that needs a revert.

**Cost discussion:** Daniel is on the $200/month Claude plan and stopped hitting rate limits. His response to client pushback on cost: "Would you rather hire another engineer?" One attendee noted models get ~10x cheaper every few months, so context engineering (max ~2x improvement that changes every model) is usually not worth optimizing hard.

### Group Build & Share-Back (1:35:00–2:05:00)

Attendees split into groups to install and experiment with Conductor:

- **Half-RALF setup** — One attendee is working toward AI autonomously chipping away at a backlog with human review gates in the middle. Goal: get as close to fully automated PR merging as possible with good test coverage.

- **Parallel client demos** — An attendee is using Conductor to run parallel agents for custom client demos, one agent researching each client simultaneously.

- **Task independence challenge** — An attendee raised the key planning challenge for parallel agents: tasks need to be structurally independent so agents don't conflict on shared state. Proper ticket decomposition is the prerequisite.

- **Opus-to-Sonnet CLAUDE.md technique** — Use Opus to write a detailed CLAUDE.md for Sonnet, explicitly telling Opus that the target model is less capable. Sonnet then operates closer to Opus quality at Sonnet cost.

### Future Topics (2:05:00–2:10:00)

Attendees requested:
- **Context engineering** — deeper dive on how to structure prompts and context for maximum agent quality
- **OpenClaw skills** — what skills an agent needs at minimum, where to find free ones, how to manage per-skill subscription costs
- **Agent architectures** — Luke Buckville is giving a dedicated talk at The Commons on March 24th
- **Full RALF** — autonomous backlog loop with minimal human intervention
- **Domain judgment** — how to build judgment fast enough to use Claude Code effectively in unfamiliar verticals

---

## Techniques Covered

Every technique discussed or demonstrated during the event has been documented as a standalone guide in the [`techniques/`](techniques/) folder:

| Technique | Guide | Source |
|-----------|-------|--------|
| Parallel agents with Conductor | [parallel-agents-with-conductor.md](techniques/parallel-agents-with-conductor.md) | Live demo + case study |
| Test harnesses as AI bumpers | [test-harnesses-as-ai-bumpers.md](techniques/test-harnesses-as-ai-bumpers.md) | Case study |
| Instant local dev for parallel agents | [instant-local-dev.md](techniques/instant-local-dev.md) | Case study |
| Voice-to-text agent workflow | [voice-to-text-workflow.md](techniques/voice-to-text-workflow.md) | Demo + discussion |
| Opus-to-Sonnet CLAUDE.md | [opus-to-sonnet-claude-md.md](techniques/opus-to-sonnet-claude-md.md) | Breakout share-back |
| Task decomposition for parallel agents | [task-decomposition-for-parallel-agents.md](techniques/task-decomposition-for-parallel-agents.md) | Case study + discussion |
| Mental health for AI practitioners | [mental-health-for-ai-practitioners.md](techniques/mental-health-for-ai-practitioners.md) | Fireside chat |

---

## Key Quotes

> "AI is a multiplier — a good engineer becomes 10x better, a bad engineer becomes 10x worse."
> — Daniel

> "The intelligence we can extract from these models with current harnesses is well below what the models are actually capable of."
> — Everett, on cognitive overhang

> "Would you rather hire another engineer?"
> — Daniel, on the $200/month Claude plan cost

> "Embrace the stupid — pick a tool and run with it."
> — Daniel, on tool evaluation paralysis

---

## Community Signals

**What worked about this format:**
- Smaller group (~17 vs ~40 at BSOTA #1) enabled deeper technical discussion
- Featured presenter with a real case study gave concrete, evidence-based techniques
- Live demo with real GitHub issues (not slides) made the workflow tangible
- Fireside chat format allowed the room to steer the conversation toward their actual questions
- Mental health discussion was unexpected but highly valued — practitioners needed permission to talk about it

**Signals for future events:**
- Attendees are building sophisticated workflows (half-RALF, parallel client demos, RL-based reskilling)
- The community is ready for deeper dives on specific techniques rather than broad overviews
- Upcoming events already seeded: Luke Buckville talk (Mar 24), MOX hackathon (Apr 4)

---

*This recap was compiled from the full 2h10m event transcript (Circleback). If you attended and want to add your perspective, open a PR to `sessions/`.*

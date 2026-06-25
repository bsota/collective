# BSOTA #5 — Full Event Recap

**Building the State of the Art of Agentic Coding**
June 23, 2026 | The Commons, Hayes Valley, San Francisco
Hosted by Speaker 1 & Everett Kleven

---

## Event Overview

| Field | Value |
|-------|-------|
| **Duration** | 2 hours 36 minutes |
| **Format** | Framing → live demos → tactical discussion |
| **Demos** | 3 (Everett, Speaker 2, Speaker 3) |
| **First-timers** | Almost the entire room |
| **Recording** | Full audio + diarized transcript (Parakeet-TDT + Sortformer v2) |

BSOTA #5 landed in a strange window. Fable 5 had been released the day of BSOTA #1 — and in the months since, the U.S. federal government had issued export controls limiting its use. By the time the room reconvened, the model was effectively gone. But its short window had been long enough to reset what people expected from an "orchestrator-tier" model, and that reset became the spine of the evening.

The scope expanded beyond just Claude Code this time. Conductor, Codex, Cursor, open-source models (GLM 5.2), and a meeting copilot built on the Anthropic API all surfaced organically. The format also shifted — fewer breakouts, more live demos with structured Q&A, then an extended open discussion that ended up being the highest-signal part of the night.

---

## How the Evening Went

### Welcome & Framing (0:00–11:00)

Speaker 1 opened: **"The purpose of this group is to have a conversation about what's working and what's not in these agentic coding tools that we work with every day, in large part completely alone in isolation."** She reminded the room of the recording, pointed to the repo, and handed off to Everett.

Everett's framing: BSOTA #1 had been the day Fable 5 dropped. Since then, the federal government had restricted its export. **"In the current state of the art, things are beginning to genuinely shift for sure."**

He asked who had gotten to use Fable 5. The room was mixed — only two hands said they were impressed; most were lukewarm or hadn't pushed it hard before it was pulled. The anecdotes were instructive:

- *"It was a lot more autonomous than Opus, where it would just try to figure things out rather than come back at you and be like, this doesn't work."*
- A small working part of a long-neglected side project got rebuilt from scratch — but the model went away mid-effort.
- *"When a new model comes out, I've sort of gotten in the habit of having it do an audit on my harness, right? That's the first thing I have to do."*
- Multiple people lost in-flight work when their Cloud Cowork / Cloud Desktop threads were stuck on the deprecated model, with no migration path.

That last failure mode became the first tactical takeaway of the evening — see [Conductor model-switching](techniques/conductor-model-switching.md). Then the conversation turned to the broader ritual of arrival: see [Audit the harness when a new model ships](techniques/audit-the-harness-on-new-model.md).

### The Tier Shift (11:47–20:00)

Everett laid out a model-tier framing that anchored most of the rest of the discussion:

- **3.5 Sonnet → GPT-5 → Opus 4.5** — early stable coding; December 2025 was the inflection where stable, long-trajectory coding actually worked
- **Opus 4.6 / 4.7** — *the atomic agent*. Reliably gets a single task done
- **Opus 4.8 / Fable 5** — *the agent orchestrator*. Spawns and supervises other agents, writes workflow code dynamically

The argument was that Fable 5 wasn't just a "smarter" Opus — it was a different role. **"Suddenly, we're having to become like using the right tool for the right or the right model for the right job is analogous to using the right tool for the right job."**

Two practical observations sat under this:
- **Opus 4.8 is frustratingly slow on simple tasks** because it tries to use workflows even when a one-shot would do. Multiple attendees nodded.
- **Fable 5 had unusual attention to detail.** Not just orchestration — it was finding 30-year-old bugs in the Linux kernel during its short window. Influencers on Twitter were reporting bugs in their AI projects that they would have *never* found otherwise.

The takeaway: orchestrator-tier models change what you *do*, not just how fast you do it. The atomic-agent generation is what you reach for when you know the task; the orchestrator generation is what you reach for when the task itself needs decomposition.

### Permissions Show of Hands (16:00–18:00)

- Most people had stopped using permissions
- A meaningful subset run `--dangerously-skip-permissions` by default
- One attendee uses OS-level sandboxing (a dedicated user account that can only touch one folder) so the model can do whatever it wants inside a hard boundary

### Demo 1 — Everett: `session-scope` (20:57–29:00)

**Live URL:** [everettVT.github.io/session-scope](https://everettVT.github.io/session-scope)

Built that afternoon, on the scooter ride over. The premise: visualize your own work patterns by ingesting your ChatGPT and Codex session histories.

Features at demo time:
- Session viewer across projects
- Productivity radial — green for commits/PRs landed, brighter intensity for activity peaks
- Discovery: Everett's productivity peaks around 1 PM; late-night activity is high-token but low-merge

The motivating question came out during Q&A: **"I want to know if AI is using me."** Could productivity be correlated with sleep, weather, moon cycle, Apple Health data? The next feature requested live, and built during the demo via Conductor, was to track merged PRs (not just commits) and overlay against moon phase + weather.

This became the recurring frame for the rest of the night: humans optimizing the loop around themselves while the agents optimize the work inside it.

### Conductor Walkthrough (24:00–43:00)

Conductor became the surface for the live build. Several Q&A threads followed:

- **Subscription, not API.** Conductor uses the Claude Agent SDK with your subscription — including Codex, Cursor, and (newly) open-source models like GLM 5.2 via OpenCode
- **SDK access was unblocked.** Anthropic had briefly blocked SDK access for client tools; that decision was reversed roughly a week prior
- **Git-oriented.** "Everything is Git oriented" — the mental model shift for new users is that workspaces, not sessions, are the unit
- **Worktree management.** Conductor clones to a hidden repo root and manages worktrees against it; useful for full-stack dev with Docker compose where you don't want to spin up duplicate stacks per branch
- **Where it doesn't fit.** Knowledge work that isn't going to be merged. *"If you're working in your OS, probably not the most useful tool."*

One attendee asked about the learning curve. Everett: **"Unless your work revolves around Git, no."** Git literacy is hard. It took developers decades to internalize. People newly learning it through AI tools have a steep hill — and that's okay.

### Demo 2 — Speaker 2: Align Intelligence (43:00–1:16:00)

Speaker 2, fresh out of Babson and visiting from out of town, demoed iteration two of his meeting copilot. Background: research on negotiations, team communication, and the social mechanics of incentive structures.

The philosophical positioning was important. Speaker 2 explicitly compared Align to Cluely and Granola — and then drew a line:

> *"We're not trying to simply give you the answers of what to say, we're not trying to help you cheat a conversation. Our tool is designed to slowly over time help people have better conversations, versus just like being a mask on."*

The tagline: **"Never go into an important conversation alone."**

**Live demo with Speaker 1 on FaceTime.** Speaker 1 left the room; the two of them held an introductory conversation. The Align UI surfaced "threads" — short cards with potentially useful context for the conversation in progress. Speaker 2 walked through the failure modes openly (some threads weren't useful, intro one-on-ones lean on questions rather than information surfacing), then showed:

- Pre-meeting context attachment (files, names, locations, constraints, goals)
- Goal-driven surfacing during the meeting (the goal becomes a frame, not a script — it can lead you to *unexpected* outcomes, not just the stated one)
- Post-meeting review of every surfaced thread for thumbs-up / thumbs-down feedback
- Personal notes that interleave into the transcript timeline

**Privacy stance.** Audio doesn't leave the device. Transcripts aren't collected from production users (only beta users opted in). Beyond keyword/topic data, Align stores derived signals — *"how often you're using the same type of language, how much your phrases and sentences are closer together versus farther apart"* — without the underlying content.

**Tech stack candor.** Speaker 2 was upfront about being non-technical, using Claude Code + Codex side by side, and writing PRDs primarily as alignment artifacts with his (more technical) co-founder who lives in Australia. The transition from "let's build something" to "we both understand what we're building" was forced by async collaboration, not by methodology preference.

**Pricing.** Demand from the room was at $19–$50/mo. Multiple attendees signed up to beta. Speaker 1 herself: *"I want to pay for this."*

**Local model tangent.** Privacy questions led to a short technical detour. The strongest summary from the room: Whisper and parakeet are state of the art for transcription; diarization is the hard part; MLX and LM Studio make local hosting viable on Mac unified-memory architectures, but transcription tends to want to stay in the cloud for latency reasons. *That doesn't necessarily mean privacy is compromised — the service can be cloud and still not retain content.*

### Demo 3 — Speaker 3: The Commons audio system (1:16:54–1:39:00)

Speaker 3 works at The Commons in an ops role. The Sonos setup the space had been using was unreliable — autoplay would stall mid-shift, lo-fi during the day and rock at night required manual swaps, and individual event hosts had no per-room control.

What he built (and runs in production now): a host portal that pre-populates from the Luma calendar, gives each event scope to *just their room*, and joins back into the cohesive whole-space audio when the event ends.

The system controls three rooms with: skip / pause, favorites, Pomodoro for work sessions, per-room max-volume safety caps, and an outage announcer that broadcasts hourly when the internet drops (so neighbors don't hear "internet is out" forever).

**The technical reveal.** Spotify has effectively closed the door on what Speaker 3 was trying to build:

1. One active stream per account — solved with a Family plan and three accounts
2. **Direct playback through the Spotify API is blocked.** Sony (the music provider behind PlayStation) is rolling out PlayPlay DRM, which prevents stream playback through API

The workaround: three headless Chromium tabs, each logged into one of the three accounts, with their audio piped out to the corresponding room's USB-relay-extended speakers. **"It's pretending like it's visiting the Spotify website in the browser and just porting the audio from that tab out into the different speakers."**

Speaker 3 is a software engineer but explicitly *not* an audio engineer. The audio encoding work, USB relay configuration, ground-loop isolators on 100-foot active USB cables — Claude Code drove most of it. The candor: **"I was very elitist against AI for a minute. It's convinced me. This would have taken so much longer to configure."**

The estimate without AI assist: *months*, mostly because each individual audio bug would have taken him a week to surface, and there were ten of them stacked.

See [Headless Chromium audio bridge](techniques/headless-chromium-audio-bridge.md).

### Discussion — Loops and Goals (1:39:57–2:36:00)

The last hour was the highest-signal part of the night. Everett opened with a callout to Peter Steinberger and Boris Cherny: *"Loops and goals are the new thing."*

Quick definitions established in the room:
- A **loop** is a recurring agent run — scheduled or triggered, runs autonomously, can do harm at scale
- A **goal** is the exit condition for a loop — the verifier that decides when the loop is done

Failure modes attendees shared:
- A "find a bug and fix it" loop opened many PRs that *did* fix bugs — but the implementations didn't match existing patterns. Merging them autonomously meant the codebase silently corrupted itself
- *"More complexity than it was worth"* — running on demand was just easier
- *"A thousand tests that passed, but everything is still garbage. Like the fitting of the 30-degree polynomial."*

Speaker 4 — building software factories with ~7 people he treats as 7 teams — reframed the problem cleanly:

> *"I kind of like see these goals as kind of like exit conditions for the loop."*

He also surfaced an unexpected pattern: spec-driven development works ~90% of the time, but for problems where you don't know how to specify the result (his example: an iterative graph algorithm where the tests passed but the output was visibly garbage), goal-driven loops with a *correctness verifier* are the only thing that works. You replace human-in-the-loop iteration with a verifier-in-the-loop.

This led to the most quoted line of the night:

> **"Specifications are like something that is kind of like completely useless. I hated everything that resembles waterfall. But this AI agent kind of work has kind of like — so you don't think agile works? I do. But you're now more inclined to try waterfall — yeah, but like inside the process."**

The unlock: **spec-driven development inside the loop, agile process surrounding the loop.** The model executes a waterfall against a verifier; the human decides which loops to spawn, in what order, based on discovery. See [Waterfall inside, agile outside](techniques/waterfall-inside-agile-outside.md).

#### The harness identity crisis

Everett got vulnerable: **"I'm constantly having an identity crisis about whether the thing that I'm doing is avoidance or it's actual work."** Specifically — am I burning days improving the harness when I should be delivering for customers? The room recognized it.

The framing that landed: it's only worth it if it compounds. If you spend 20 of 30 days hardening, and ship in the remaining 10 what would have taken you 60, you win. If you keep hardening past the maturity point, you're avoiding.

#### Optimize the dev loop

A diversion that hit hard: at a recent Anthropic Cloud Hackathon, an attendee watched a team take 15 minutes per Modal deploy — repeatedly — when Modal supports snapshotting and pre-built images. *"There were just like basic things if I just asked, it could have saved us hours."* The point: tight iteration loops are not optional. **CI/CD fast, builds fast, tests parallel.** If your tests run serially, fix that before doing anything else.

#### Agent personas — for and against

Speaker 5 (with engineering management background) described his persona system: dedicated **engineering**, **test**, **PR submission**, **CI/CD**, **compliance**, and **design** agents. Each persona has a small skill set and references a project-level thesis document. *"I find that to be more effective, faster, and better outcomes."*

The counter-position came from Speaker 6, whose company had run controlled evals. With 500 people contributing skills and agents, the codebase had become chaos. **"What we found out is, like, you know, you wipe out all the personas and agents, it operates way, way better."** Cost-prohibitive to validate without resources (~$100 per eval run, run 5× per change), but the signal was clear.

Synthesis from Everett: keep system prompts small. Constrain *what* the agent is responsible for, not *how* it should think. The models have most of the "how" already.

See [Agent personas vs. skills](techniques/agent-personas-vs-skills.md).

#### What's left for humans to review?

One of the most refreshing reframes of the evening came from Speaker 4 (likely same person as the loops/goals attendee; speech pattern matches) with a strong opinion on PR review purpose. He listed four reasons humans historically review PRs, then dismantled three:

1. **Finding bugs** — *"Useless. Test automation does this better."*
2. **Team communication** — *"Just keep documentation in the repo up to date so the agents understand it."*
3. **Maintaining code quality** — *"Linters handle this. Aggressive settings, plus an AI code reviewer that's a bigger naughty than I am."*
4. **Validating technical decisions** — *"This is the only thing left for humans."*

His current practice: **he doesn't read the code, he doesn't read the PR description, he reads the intent — and merges.** Speaker 1, who has been wrestling with the review bottleneck on a small team, audibly relaxed.

See [Review the intent, not the code](techniques/review-the-intent-not-the-code.md).

#### Linting and dependency direction

Speaker 4 on what aggressive linting actually looks like:
- *"Before AI, I'd get really anxious if I had a file that I needed to scroll. So it needs to be like 30 lines or so, and a method needs to be like maybe 5 to 7 lines maximum."*
- Aggressive lint settings, beyond defaults
- The hypothesis: smaller files compose better for AI, not just for humans

Everett added a recurring failure mode: **AI models constantly invert dependency injection direction.** He's added project-specific lints that detect this — for example, in his GPU programming project, lints that catch every host-to-device or device-to-host data transfer in the codebase. Anything beyond the explicitly allowlisted entry points fails CI. **"There should be only a few entry points on which data can flow into the device and flow out."**

He also pointed at "code golf" style scoring as an aspiration — additional lines, additional public API surface between modules, additional mutable state all add points. An auto-research loop could refactor toward a lower score, constrained to not touch tests. *"Maximize code removed."*

See [Linter-enforced architecture](techniques/linter-enforced-architecture.md).

---

## Techniques Surfaced

Standalone guides for each technique are in [`techniques/`](techniques/):

| Technique | Guide | Source |
|-----------|-------|--------|
| Audit the harness when a new model ships | [audit-the-harness-on-new-model.md](techniques/audit-the-harness-on-new-model.md) | Multiple attendees |
| Conductor model-switching (escape stuck threads) | [conductor-model-switching.md](techniques/conductor-model-switching.md) | Everett + room |
| Verifier-driven loops | [verifier-driven-loops.md](techniques/verifier-driven-loops.md) | Speaker 4 |
| Waterfall inside, agile outside | [waterfall-inside-agile-outside.md](techniques/waterfall-inside-agile-outside.md) | Speaker 4 |
| Headless Chromium audio bridge | [headless-chromium-audio-bridge.md](techniques/headless-chromium-audio-bridge.md) | Speaker 3 |
| Linter-enforced architecture | [linter-enforced-architecture.md](techniques/linter-enforced-architecture.md) | Everett + Speaker 4 |
| Review the intent, not the code | [review-the-intent-not-the-code.md](techniques/review-the-intent-not-the-code.md) | Speaker 4 |
| Agent personas vs. skills | [agent-personas-vs-skills.md](techniques/agent-personas-vs-skills.md) | Speaker 5 + Speaker 6 |

---

## Community Signals

**What worked about this format:**
- **Live demos > breakouts** for a small/intermediate room. The Q&A after each demo went deeper than any structured exercise would have.
- **Building during the demo.** Everett shipping a feature live via Conductor while Q&A continued was the most concrete demonstration of the orchestrator-tier model thesis of the night.
- **Unstructured tail.** The last hour on loops/goals/personas/review was unplanned and was the highest-signal segment. Future events should leave room for this — and resist the urge to over-structure.

**Open questions for BSOTA #6:**
- Backfill #2–#4 in the repo so the field record is continuous; recordings exist
- Should the demo format become the default? Three felt right; four would have been a stretch.
- The same review-bottleneck question keeps surfacing. Worth a focused session on AI-mediated PR review tooling specifically.
- Loops in production — anyone *actually* running a loop they trust? Worth surfacing the few who are.

**Strong signals from the evening:**
- Two beta sign-ups for Align live during the Q&A
- Multiple "I'm going to try this on Monday" moments around verifier-driven loops and intent-only review
- The room stayed engaged past 2.5 hours — nobody left early
- First-timers represented the entire room; the format held without prior context

---

## Future Topics Identified

- Loops and goals — practitioner deep-dives, success and failure modes
- AI-mediated PR review — the unsolved bottleneck
- Spec workflows that actually scale to >1 person
- Local model setups for privacy-sensitive applications (came up in Speaker 2's Q&A)
- "Goal-driven development" as a category — what's the actual practice, what's the harness around it

---

*This recap was compiled from the full 2h36m diarized transcript ([recordings/transcript.txt](recordings/transcript.txt)). Attribution to specific speakers is based on context where the diarization collapsed multiple voices into shared labels. If you were there and a quote is misattributed, open a PR.*

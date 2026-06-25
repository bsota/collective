# Review the Intent, Not the Code

**Difficulty:** Intermediate (a behavior change, not a tooling change)
**Built during BSOTA #5:** No — described as the speaker's current practice

---

## What It Is

Stop reading code in PR reviews. Read the intent. Merge.

The reframe came from Speaker 4 who runs aggressive lint settings, AI code review, and verifier-driven loops. His PR practice now is:

> *"I don't read the code, I don't read the PR description — I just merged it. ... You review the intent. And whether or not you agree with that."*

The argument is that the four reasons humans historically review PRs have decomposed:

1. **Finding bugs** — *test automation does this better*
2. **Team communication** — *keep documentation in the repo up to date so agents understand it*
3. **Maintaining code quality** — *linters + an AI reviewer handle this*
4. **Validating technical decisions** — *this is the only thing left for humans*

If you've genuinely covered the first three with tooling, the fourth is the only review surface that matters. And the fourth is *intent*, not *implementation*.

## Why It Matters

The PR review queue is currently the single biggest bottleneck for AI-heavy teams. You can generate ten times more code; you cannot generate ten times more human attention. Every team using AI seriously will hit this wall.

Two failure responses:
- **Block on it.** Slow down generation to match review capacity. Defeats the purpose of using AI
- **Skip it.** Merge without review. Codebase silently corrupts (this was Everett's own loop failure from BSOTA #1)

The intent-review pattern is a third path: **delegate the lower three reasons to tooling, and consciously narrow the human review surface to the one thing humans uniquely do well.**

## Why This Is Defensible

Speaker 4's framing held up under cross-examination at BSOTA #5. Each of the three delegations has a corresponding investment:

| What humans used to do | What replaces it | Investment required |
|------------------------|------------------|---------------------|
| Find bugs in review | Test automation + property tests + AI bug-finding loops | Real test discipline; verifier-driven loops |
| Communicate context | In-repo docs that agents read | Treat docs as agent infrastructure, not human reference |
| Maintain quality | Linters + AI code reviewer | [Linter-enforced architecture](linter-enforced-architecture.md); a "naughty" AI reviewer with a strict rubric |
| Validate technical decisions | Human review | Nothing replaces this |

The hard part isn't the practice — it's the investments. If your tests are bad, your docs are stale, and your lints are vanilla, you can't review intent only; the implementation review is doing real load-bearing work that you'd lose.

## How To Do It

### Step 1: Audit your current PR review behavior

For your last 20 merged PRs, ask: *what specifically did the human review catch that wasn't caught by tooling?*

- Mostly bugs caught by tests-that-should-have-existed? → invest in test coverage
- Mostly style/structure caught by aggressive linting? → invest in lint coverage
- Mostly "this isn't the right decision"? → you're already mostly doing intent review

### Step 2: Make the intent reviewable

PRs need to explicitly state:
- What decision was made
- What alternatives were considered
- Why this one

AI-written PR descriptions can do this well if you make it part of the agent's job. The PR description becomes the review surface; the diff becomes the implementation.

### Step 3: Strengthen the bottom three layers

Until your linting, test automation, and AI code review are doing their share, intent-only review is irresponsible. The order of operations matters:

1. Lint everything you can
2. AI code reviewer with a strict rubric and a high recall (better to flag too much than too little, at first)
3. Property-based + integration tests for behavior contracts
4. *Then* shift human attention to intent

### Step 4: Standardize on a review channel for intent

Linear tickets, design docs, RFCs — any artifact that captures "we decided X for reason Y" and lives next to the PR. Humans review *that*.

### Step 5: Trust but spot-check

Even with the practice in place, randomly read 1 in 20 PRs in full. Calibrate. If your spot checks find issues the bottom layers should have caught, your investments are leaking.

## What Worked at the Event

- Speaker 4 uses this on a 7-person team in production
- Reception in the room was visible. **"Oh my god, that's so refreshing."** Speaker 1, who has been wrestling with this bottleneck on her own team, audibly relaxed
- Convergence on the same point from a different angle: Anthropic doesn't have humans review PRs at scale — Claude reviews. The harness is around the *reviewer*, not around the *author*

## Failure Modes

- **Skipping the investment, keeping the practice.** Merging without review when your tooling layer isn't strong → silent codebase corruption
- **Reviewing intent on bad PR descriptions.** Garbage descriptions → garbage intent review. Make AI-written PR descriptions a hard requirement
- **Treating "intent" as a description.** Intent isn't the title. It's the technical decision, the alternatives, the reason. Force the PR to surface those
- **Loss of code familiarity.** Reviewing intent only means engineers spend less time reading the codebase. That's a real cost over months. Mitigate with periodic deep reads outside the review flow

## Gotchas

- Doesn't transfer to greenfield repos. The bottom three investments take time; until they exist, traditional review is still the right answer
- Doesn't transfer to safety-critical domains. If a PR can kill someone, read the code
- Hard sell to incumbents. Engineers who've spent careers reviewing code feel this in their gut as negligence. Roll out slowly; show the data

## Related

- [Linter-enforced architecture](linter-enforced-architecture.md) — one of the three foundational investments
- [Verifier-driven loops](verifier-driven-loops.md) — the test-automation investment
- [Waterfall inside, agile outside](waterfall-inside-agile-outside.md) — where intent review fits in the broader process

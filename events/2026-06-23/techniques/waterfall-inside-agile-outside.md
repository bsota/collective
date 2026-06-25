# Waterfall Inside, Agile Outside

**Difficulty:** Intermediate (mental model, not a recipe)
**Built during BSOTA #5:** No — surfaced as the synthesis of the loops/goals discussion

---

## What It Is

The process model that emerged from the back half of BSOTA #5:

- **Inside a loop** — execute waterfall. Spec the task fully, define the verifier, let the agent grind. No mid-flight replanning. Done is binary: verifier passes or it doesn't
- **Around the loop** — execute agile. The human decides which loops to spawn next based on what discovery turned up. Replanning happens at this layer, not inside the loop

This is the inverse of the prevailing wisdom for human teams over the last 20 years. Specs were bureaucratic overhead because humans replan in their heads constantly. Agents don't. Agents do better with a complete spec and worse with mid-stream ambiguity. So the spec gets denser, but its scope shrinks to one loop.

## Why It Matters

Speaker 4's experience put the tension cleanly:

> *"I've always felt that specifications are something that is kind of like completely useless. I've never in my career — I've written code for almost 30 years. I hated everything that resembles waterfall. But this AI agent kind of work has kind of like — so you don't think agile works? I do. But you're now more inclined to try waterfall — yeah, but inside the process."*

The shift is that the unit of waterfall got smaller. The 18-month requirements doc is still useless. The 30-minute requirements doc for one loop is exactly right.

The frustration of trying to do agile inside a loop is real and named. **"The model just over-indexes on my tech stack choice and gives me a shittier outcome because I told it I wanted to use Python."** Mid-loop replanning thrashes context, accumulates contradictory constraints, and produces worse outcomes than committing to a spec up front.

The frustration of trying to do waterfall around the loop is also real. You don't know enough about the next loop until the current one finishes. You can't commit to a 6-month plan because the discovery from loop #1 will reshape loop #2.

The combination — waterfall inside, agile outside — resolves both.

## How To Do It

### Step 1: Identify what level you're operating at

Ask: *"For the work I'm about to do, do I know how to verify it's correct?"*

- **Yes** → that's a loop. Spec it, verify it, ship it
- **No** → that's outer work. Discover, prototype, decide. Don't try to verify it; you're doing it precisely because verification isn't yet possible

### Step 2: Inside the loop — commit to the spec

- Define the goal precisely (the verifier)
- Define the constraints precisely (the lints, the tests, the patterns, the prohibited operations)
- Let the agent grind. Don't open the session every 10 minutes to "check in" and re-steer

The agent's job inside the loop is to satisfy your spec, not to argue with it. If it can't satisfy the spec, the loop fails — and that's information for the outer layer.

### Step 3: Outside the loop — be promiscuous about replanning

After each loop completes (pass or fail), step back:

- What did this loop teach me about the next one?
- Was my spec the right spec?
- Did the verifier actually verify what I cared about?
- Should I split, merge, reorder, or abandon the planned next loops?

This is where agile lives. Sprint-style cadence, retrospectives, replanning — all at the orchestration layer, not the execution layer.

### Step 4: Make the boundary explicit

If you're confused about whether a given task is "inside a loop" or "outside one," the spec probably isn't tight enough. Tighten it until the question disappears.

## What This Looks Like in Practice

Speaker 4, running this on a 7-person team, is using Linear as the coordination layer. AI agents write the tickets (with structured definition-of-done and verifiers). Humans review intent. The team treats each developer as a one-person team — agile-at-scale methodologies, just compressed.

Everett's QTile project at the loop-execution layer:
- The "loop" is "match the reference inference engine's byte-exact output for this layer, at or below this latency"
- The "outside" work is figuring out which layer to attack next, what the next architectural decision is, whether to add a new abstraction

## What's Hard About This

- **Knowing when a problem is loop-ready.** Most problems start at the outside layer and get pulled inward as they become well-defined. There's no clean handoff
- **Resisting in-loop replanning.** When you watch a loop run and you're tempted to intervene, sit with the discomfort. Either let it fail (information!) or stop the loop and tighten the spec
- **Documentation churn.** Specs proliferate. You'll iterate the spec a lot at first. *"Spec-driven development also has a half-life where I'm iterating on the spec a lot. It's mostly additive — but eventually I'll realize I'm missing something and I'll need an abstract and concrete swap."* That refactor moment is real and it's the price of admission

## Failure Modes

- **Treating the outside as a loop.** Premature verifier on undefined problem → either it never exits or it exits with garbage
- **Treating the inside as agile.** Mid-loop replanning → context thrash, lower-quality output
- **No discovery.** Skipping the outside layer entirely → you ship the wrong thing efficiently

## Related

- [Verifier-driven loops](verifier-driven-loops.md) — what to put inside each loop
- [Review the intent, not the code](review-the-intent-not-the-code.md) — what the outer layer reviews
- [Agent personas vs. skills](agent-personas-vs-skills.md) — how to scope an agent to one loop

# Verifier-Driven Loops

**Difficulty:** Intermediate
**Built during BSOTA #5:** No — described by Speaker 4, running this in production with a small team

---

## What It Is

A *loop* is an autonomous agent run that you start and walk away from. A *goal* is the exit condition that decides when the loop is done. The technique: **design the verifier first, then let the loop run against it.**

The reframe from Speaker 4 was direct:

> *"I kind of see these goals as kind of like exit conditions for the loop."*

Verifier-driven loops are not a substitute for spec-driven development. They're for the cases where you *can* check the output but you *can't* fully specify the path to it — graph algorithms, GPU kernels, generative content, anything where "did it work" is easier to ask than "what should it have done."

## Why It Matters

The naive shape of a loop is "find a problem, fix it, commit, push, repeat." The naive shape almost always fails. Everett's own failure mode at BSOTA #5:

> *"The first loop I ever wrote was 'find a bug and fix it.' And that comes up with a lot of bugs that open a lot of PRs. But most of those PRs are either finding bugs that didn't necessarily exist, or when they implemented the solution it didn't keep the patterns that I was already had in my code base. And so each time I merged something autonomously, my code base silently corrupted itself."*

The verifier-driven version fixes this by inverting the question. Instead of "let the agent decide when it's done," **the loop continues until an external check passes**. The agent's incentive becomes: satisfy the check, don't accumulate edits.

Speaker 4 characterized it as "software factories" — and noted that the global shift toward industrialized software production isn't here yet, but is obvious in retrospect.

## How To Do It

### Step 1: Pick a problem with a checkable output

Good candidates:
- "Reproduce the byte-exact outputs from this reference implementation, layer by layer"
- "Hit this latency target on this hardware"
- "Make these property-based tests pass"
- "Refactor without changing observable behavior — verify with the existing integration tests"

Bad candidates:
- "Design the data model" (no verifier)
- "Improve the UX" (verifier is human)
- "Fix bugs" (verifier doesn't exist for unknown bugs)

### Step 2: Build the verifier *before* the loop

This is the work. Verifiers tend to be cheap once written and expensive to write. The point of pulling the verifier out front is forcing you to define what "done" means before you spend tokens trying to reach it.

If the verifier is unit tests, integration tests, byte-comparison, latency profiling, lint score — codify it.

If the verifier is "an LLM reads the output and decides if it's garbage" — that's a real verifier too. It's noisier than deterministic checks but better than no exit condition. **"Obviously if you can have deterministic verifiers that's better, but there are plenty of cases where you cannot get these verifiers."**

### Step 3: Structure the loop as small inner loops with their own verifiers

> *"You basically have this big implementation loop that is kind of like split into smaller steps, and these smaller steps also are like these loops. So it's basically doing one thing and looping that thing until all of the verifiers pass."*

Each inner verifier defines a small "done." When all inner verifiers pass, the outer verifier becomes the test for whether the inner decomposition was correct.

### Step 4: Decide where to gate humans in

Two natural gates:
1. **At loop start** — human writes the goal and the verifier, then walks away
2. **At loop end** — human reviews the *technical decisions* made during the loop (not the code itself; see [Review the intent, not the code](review-the-intent-not-the-code.md))

The pattern works particularly well when each loop produces a Linear ticket or PR with a clear description of what it did and why, so the human review surface is "did the right thing get built" rather than "is the code correct."

## Failure Modes

- **No verifier, just an LLM judge with no rubric.** The judge drifts, and you don't notice
- **"A thousand tests that passed, but everything is still garbage."** Over-fitting the verifier — you wrote tests that the model can satisfy without actually solving the problem. The 30-degree polynomial fits all the dots but doesn't generalize
- **Verifier too narrow.** Loop satisfies the check but breaks an unstated constraint (style, performance, dependency direction). Fix by tightening the verifier — see [Linter-enforced architecture](linter-enforced-architecture.md)
- **Loop runs in the wrong context.** A loop that's right locally is wrong when run against a clean snapshot of the repo. **"Cloud places versus locally just adds that more complexity from that perspective."**

## What Worked at the Event

- Speaker 4 runs this on a 7-person team that he treats as 7 teams (one developer per team, agile-at-scale methodologies applied to one-person units)
- Everett's QTile project uses this: ~200K lines of code, 90–120K of which are tests and evals — the harness is most of the work
- Linear tickets as the coordination layer — agents write structured tickets, humans review intent

## Gotchas

- The verifier is the bottleneck. If you can't write it, the loop won't work
- Spec-driven development still handles ~90% of cases. Verifier-driven loops are for the long tail where specification breaks down
- Beware "hill climbing without understanding" — Everett: *"I actually have to understand how the library works."* The verifier won't teach you the domain; it just stops the agent from wasting tokens

## Related

- [Waterfall inside, agile outside](waterfall-inside-agile-outside.md) — where verifier-driven loops fit in a larger process
- [Linter-enforced architecture](linter-enforced-architecture.md) — verifiers for code quality, not just correctness
- [Review the intent, not the code](review-the-intent-not-the-code.md) — what humans do after the loop exits

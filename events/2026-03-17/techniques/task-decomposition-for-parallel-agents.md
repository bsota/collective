# Task Decomposition for Parallel Agents

**Difficulty:** Advanced
**Source:** Daniel's case study + group discussion

---

## What It Is

Break work into structurally independent tickets that multiple AI agents can safely execute in parallel without conflicting on shared state. This is the prerequisite for getting value out of Conductor or any parallel agent setup.

## Why It Matters

An attendee raised the key insight: parallel agents only work if tasks are structurally independent. If two agents touch the same file, modify the same database table, or depend on each other's output, you'll get merge conflicts, race conditions, or broken builds. The decomposition step is where parallel execution succeeds or fails.

Daniel's workflow for LunchTable.ai: he wrote architecture docs, fed them into Conductor, and had it generate GitHub epics broken into 20–40 tickets — each designed to be parallelizable.

## How To Do It

### Principles for Parallel-Safe Tickets

1. **One ticket, one concern.** Each ticket should touch a distinct area of the codebase. If two tickets need to modify the same file, they aren't independent.

2. **Define interfaces first.** Before parallel work begins, establish the contracts between components — API schemas, type definitions, database schemas. These are the "walls" that let agents work independently.

3. **Vertical slices, not horizontal layers.** A ticket that says "build the API endpoint for user signup" is parallelizable. A ticket that says "add validation to all API endpoints" touches everything and serializes the work.

4. **Explicit dependencies.** If ticket B depends on ticket A being merged first, mark it. Conductor (and GitHub) can model these dependencies. Merging A unlocks B for the next batch.

5. **Include acceptance criteria.** Each ticket should have clear, testable criteria so the agent knows when it's done — and so the test harness can verify it.

### Workflow: Architecture Doc → Tickets

Daniel's approach for complex features:

1. **Write an architecture doc** describing the feature, its components, and how they interact
2. **Feed the doc into Claude** with a prompt like: "Break this into GitHub issues that can be worked on in parallel. Each issue should be independently testable and touch a distinct area of the codebase."
3. **Review the decomposition** — check for hidden dependencies, shared state, and file conflicts
4. **Create a dependency graph** — which tickets can run in parallel, which must be sequential
5. **Batch by dependency level** — Level 0 (no dependencies) runs first. Level 1 (depends on level 0) runs after merging. And so on.

### Example Decomposition

**Feature:** User authentication system

**Bad decomposition (shared state):**
- Ticket 1: Add user model
- Ticket 2: Add login API endpoint
- Ticket 3: Add signup API endpoint
- Ticket 4: Add auth middleware

(Tickets 2, 3, and 4 all depend on ticket 1 and may conflict with each other.)

**Good decomposition (parallelizable):**

*Batch 1 (parallel):*
- Ticket 1: Define user schema + migration
- Ticket 2: Define auth types + interfaces (no implementation)

*Batch 2 (parallel, after batch 1 merges):*
- Ticket 3: Implement signup endpoint + tests
- Ticket 4: Implement login endpoint + tests
- Ticket 5: Implement auth middleware + tests

*Batch 3:*
- Ticket 6: Integration tests across signup → login → protected routes

### The Lovable → Tests → Tickets Pipeline

For product-facing features, Daniel's team started with Lovable mocks:

1. **Lovable mock** — Get product buy-in from non-technical stakeholders
2. **Claude reverse-engineers into failing tests** — "What tests would verify this mock works as expected?"
3. **Tests become tickets** — Each test or test group becomes a parallelizable ticket

This ensures every ticket has built-in acceptance criteria (the test) and the decomposition is grounded in actual product requirements.

## What to Watch Out For

- **Hidden shared state.** Database tables, config files, shared utilities, and global CSS are common sources of conflict. Audit for these during review.
- **Over-decomposition.** Tickets that are too small create merge overhead and lose context. Aim for tickets that take an agent 5–15 minutes, not 30 seconds.
- **Dependency underestimation.** When in doubt, assume a dependency exists and serialize. A slow correct build beats a fast broken one.

## Related Techniques

- [Parallel Agents with Conductor](parallel-agents-with-conductor.md) — The orchestration layer that executes these tickets
- [Test Harnesses as AI Bumpers](test-harnesses-as-ai-bumpers.md) — The tests that validate each ticket's output

# Test Harnesses as AI Bumpers

**Difficulty:** Intermediate
**Source:** Daniel's LunchTable.ai case study

---

## What It Is

Write comprehensive tests *before* handing work to AI agents. The tests act as bumpers — they prevent agents from finding the local minimum and following the letter of a request rather than the intent.

## Why It Matters

When Daniel's team turned off PR reviews to move fast enough with parallel agents, comprehensive unit, integration, and end-to-end tests became the only safety net. Without them, agents will produce code that technically satisfies the prompt but misses the actual goal.

This is the same principle as bowling bumpers: the agent can still throw a bad ball, but it can't end up in the gutter.

## How To Do It

### 1. Start with Failing Tests

Daniel's workflow for the LunchTable.ai rebuild:

1. Create a Lovable mock for product buy-in from non-technical stakeholders
2. Use Claude to reverse-engineer the mock into failing tests
3. Use Claude to convert failing tests into GitHub tickets
4. Feed tickets into Conductor — agents write code to make tests pass

The tests define *what* the code should do. The agents figure out *how*.

### 2. Layer Your Tests

| Layer | What It Catches | Example |
|-------|----------------|---------|
| **Unit tests** | Logic errors in individual functions | "Calculate commission correctly for tier 3 ambassadors" |
| **Integration tests** | Contract violations between services | "Frontend sends the right payload to the API" |
| **End-to-end tests** | Workflow failures across the full stack | "User can sign up, apply as ambassador, and see their dashboard" |
| **Behavioral smoke tests** | UX bugs that automated tests miss | "Create a user account, try to become a brand ambassador" (Claude in Chrome mode) |

### 3. Tighten Contracts Between Services

Better type safety and contracts between front end and back end create smaller, cleaner context for the AI. This is the same principle as giving the AI the data you want parsed rather than a vague question — narrower scope produces better output.

### 4. Nightly Behavioral Smoke Tests

Daniel's team ran nightly smoke tests using Claude in Chrome mode with behavioral prompts:
- "Create a user account, try to become a brand ambassador"
- "Search for a brand deal, apply for it, check your status"

These catch UX bugs that Playwright wouldn't find — things like confusing button placement, unclear error messages, or broken flows that technically "work" but fail the user.

### 5. Hand-Test Rule of Thumb

For every feature, ask the AI: "How should I hand-test this?" Then do that spot validation before submitting the PR. This catches the gap between "tests pass" and "it actually works."

## What to Watch Out For

- **Don't skip the test-writing step.** It's tempting to go straight to implementation, especially under time pressure. Resist. Tests are what make parallel agents safe.
- **Tests encode intent, not implementation.** Write tests that describe what should happen, not how it should happen. This gives agents room to find creative solutions.
- **Update tests when requirements change.** Stale tests are worse than no tests — they give false confidence while the agent builds the wrong thing.

## Related Techniques

- [Parallel Agents with Conductor](parallel-agents-with-conductor.md) — The workflow that makes test harnesses essential
- [Task Decomposition for Parallel Agents](task-decomposition-for-parallel-agents.md) — How to break work into testable, independent tickets

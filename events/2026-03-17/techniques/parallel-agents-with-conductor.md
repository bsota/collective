# Parallel Agents with Conductor

**Difficulty:** Intermediate
**Source:** Daniel's live demo + LunchTable.ai case study

---

## What It Is

Conductor is a free, YC-backed tool that manages Git worktrees and runs multiple Claude Code agents in parallel, each on its own isolated branch. It integrates with GitHub issues so you can assign tickets to agents and have them work simultaneously without conflicts.

## Why It Matters

Running a single Claude Code agent is powerful but sequential. With Conductor, you can run 3–5 agents simultaneously — each working on a different ticket with the full app running locally. Daniel estimated the LunchTable.ai rebuild would have taken 6–8 engineers 3–4 months a year ago; 2 developers did it in 2 months using this approach.

The key insight: merging one ticket unlocks the next batch of parallelizable work. The throughput compounds.

## How To Do It

### Install Conductor

Conductor is free. Install from [conductor.dev](https://conductor.dev) or follow the instructions on their GitHub.

### Basic Workflow

1. **Create well-scoped GitHub issues** — Each issue should be a self-contained unit of work. Tasks must be structurally independent (see [Task Decomposition](task-decomposition-for-parallel-agents.md)).

2. **Open a new workspace** — `Ctrl+N` in Conductor. Select the GitHub issue. Conductor automatically creates a branch and worktree.

3. **Let the agent work** — Each workspace is fully isolated. The agent has its own branch, its own directory, and (with proper local dev setup) its own running instance of the app.

4. **Review and merge** — Conductor has built-in shortcuts:
   - Create PR
   - Review PR
   - Fix failing CI/CD (reads logs and reruns automatically)

5. **Repeat** — Merge one workspace, open the next batch. 3–5 running simultaneously is a practical ceiling.

### Running Multiple Environments

To run 3–5 agents with full local apps, you need:

- **Docker Compose + Tilt** for each workspace (see [Instant Local Dev](instant-local-dev.md))
- **Port range customization** so each agent's local app runs on different ports
- **Custom run and teardown scripts** to keep environments clean

### Voice-to-Text Integration

Daniel runs Conductor with a lapel mic and voice-to-text (Willow or Whisper). Speaking a prompt takes 10–15 seconds vs. typing. Combined with Conductor's hotkeys, the workflow becomes:

1. Speak the task description into a new workspace
2. Switch to another workspace, review its output
3. Merge completed work with a hotkey
4. Repeat

### The "Set and Forget" Discipline

Resist watching agents run. Context-switching to check on them costs more time than an occasional bad outcome that needs a revert. Compartmentalize: block out 5 similar issues and work through them together rather than switching between unrelated tasks.

## Cost

Daniel uses the $200/month Claude plan and stopped hitting rate limits. His framing for clients: "Would you rather hire another engineer?"

One attendee noted models get ~10x cheaper every few months, so optimizing token usage (max ~2x improvement that changes every model) is usually not worth the engineering effort.

## What to Watch Out For

- **Task independence is non-negotiable.** If two agents touch the same file or shared state, you'll get merge conflicts or worse. Proper ticket decomposition is the prerequisite for parallel execution.
- **Merge order matters.** Some tickets unlock others. Plan your dependency graph before launching agents.
- **Local dev must be instant.** If it takes 10 minutes to spin up a local environment, parallel agents become impractical. Target ~30 seconds.

## Related Techniques

- [Task Decomposition for Parallel Agents](task-decomposition-for-parallel-agents.md) — How to break work into independent tickets
- [Instant Local Dev](instant-local-dev.md) — Docker Compose + Tilt setup
- [Test Harnesses as AI Bumpers](test-harnesses-as-ai-bumpers.md) — The safety net that makes parallel execution safe

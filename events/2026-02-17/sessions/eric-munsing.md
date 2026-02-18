# Session Notes: Multi-Agent Architecture Design with Specialist Teams

**Contributor:** Eric Munsing
**Technique explored:** Agent teams for parallel architecture design and consensus-building

---

## What I Did

I used Claude Code's experimental agent teams feature to design the architecture for a full-stack Python web app (Supabase + FastAPI + HoloViz Panel + SQLAlchemy) using three specialist agents working in parallel, then synthesized their proposals into a consensus skeleton codebase.

The three agents were custom agents defined in `.claude/agents/`:
- **`auth-security-architect`** — OAuth/PKCE flows, session security, FastAPI auth dependencies
- **`db-security-architect`** — PostgreSQL schema, SQLAlchemy 2.x models, Alembic migrations, RLS
- **`panel-fastapi-architect`** — HoloViz Panel + FastAPI integration, Bokeh WebSocket patterns

Each agent was given the same codebase context and asked to independently propose their part of the architecture as skeleton Python stubs. After all three reported back, the team lead (me, in the main session) synthesized the proposals into consensus decisions and wrote the final skeleton files.

---

## What Worked

**Parallel specialist proposals surface real conflicts worth resolving.** The three agents independently reached different conclusions on several design choices:
- Primary keys: one used integers, one used UUIDs — the UUID argument was clearly stronger (Supabase-compatible, no sequential ID leakage), and the conflict forced an explicit decision
- Session secret: one agent used `os.urandom(32)` as a fallback (a P0 security bug — invalidates all sessions on restart, breaks multi-worker deployments); the specialist caught it
- Panel user identity: two different patterns proposed — "plain `user_email` cookie" vs. "make an HTTP `/api/me` call from Panel" — consensus landed on the cookie approach for simplicity

**Custom agents with persistent memory and domain-specific system prompts are dramatically more useful than generic agents.** Each agent had deep system prompts encoding specialist knowledge (e.g., the panel-fastapi-architect knew about tornado vs asyncio event loop conflicts, `pn.state.execute()` bridging patterns, why `pn.extension()` must be in the factory function not at module top-level). This surfaced gotchas that a generic agent would have missed.

**The team lead synthesis step is where value is created.** The three proposals alone aren't the output — the work of reconciling them, making explicit tradeoffs, and producing a single coherent design is what matters. The agents surface the option space; the human (or lead agent) owns the decision.

**Agent teams scale naturally to "proposal → review → implement" workflows.** The pattern of: spawn N specialists in parallel → collect proposals → synthesize → implement is a reusable template for any design-heavy task.

**`db-security-architect` wrote production-quality files to disk unprompted.** The agent took initiative and wrote its skeleton files directly (not just reported them in a message). This was a pleasant surprise — the files were complete enough that they needed only minor updates to fit the consensus.

---

## What Didn't Work / Gotchas

**Agents can write to disk without you asking them to.** The db-security-architect wrote files during its proposal phase. When I tried to create those files myself, the Write tool rejected them ("file has not been read yet"). Always check what's been written to disk after agents run before trying to create files yourself.

**The `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` env var is required** and must be in `.claude/settings.local.json` (as `"env": {"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"}`). Without it, the team tools aren't available.

**Agent idle notifications are noisy.** Between turns, agents send idle notifications as JSON blobs. This is expected behavior — idle just means "waiting for input," not done or broken. Don't react to them.

**Proposal messages can be long.** Each agent sent a detailed proposal (several hundred lines). The main session context fills up fast if you run several rounds of coordination. Plan accordingly for longer multi-round workflows.

---

## Key Takeaway

**Parallel specialist agents work best as a structured proposal process, not an autonomous build process.** The pattern that worked: give each agent a narrow, well-defined domain; ask them to produce interface contracts (stubs + docstrings), not implementations; collect their outputs; make explicit decisions where they conflict; then implement. Trying to have agents implement independently and merge the results would create integration chaos. Stubs first, synthesis second, implementation third.

---

## Technical Gotchas Surfaced (Shareable)

These were caught by the specialist agents and are worth knowing if you're building a similar stack:

1. **`os.urandom()` as SessionMiddleware secret key** — breaks on every restart and across multiple workers. Use a stable env var: `python -c "import secrets; print(secrets.token_hex(32))"`.

2. **Panel + FastAPI event loop conflict** — Panel runs on Bokeh's tornado IOLoop, FastAPI on asyncio. Bridge async DB calls from Panel callbacks using `pn.state.execute(coroutine)`. Never `asyncio.run()` inside a Panel callback.

3. **`pn.extension()` placement** — Must be inside the per-session factory function (called by `add_application()`), not at module top-level. Top-level calls break FastAPI worker imports.

4. **SessionMiddleware must be added before `add_application()`** — Panel reads the session cookie from the WebSocket upgrade request via `pn.state.cookies`. If middleware isn't registered first, the cookie isn't present.

5. **Supabase PKCE internal API** — `supabase.auth._storage_key` and `supabase.auth._storage` are private. Pin your supabase-py version if you depend on them; they may break on updates.

---

## Resources

- [Panel + FastAPI integration docs](https://panel.holoviz.org/how_to/integrations/FastAPI.html)
- [Supabase Python OAuth/PKCE docs](https://supabase.com/docs/reference/python/auth-signinwithoauth)
- Claude Code agent teams: enable via `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `.claude/settings.local.json`
- Custom agents: define in `.claude/agents/<name>.md` with YAML frontmatter (`name`, `model`, `color`, `memory`)

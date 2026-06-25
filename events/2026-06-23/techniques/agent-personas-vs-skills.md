# Agent Personas vs. Skills

**Difficulty:** Intermediate
**Built during BSOTA #5:** No — debated, both positions represented
**Verdict:** Unresolved; depends on scale

---

## What It Is

Two camps surfaced at BSOTA #5 on how to organize specialized agents:

**Camp A: Persona agents.** Define explicit named agents — `engineering-agent`, `test-agent`, `compliance-agent`, `design-agent`, `pr-submission-agent`, `ci-cd-agent`. Each has a persona, a small skill set, and a reference to a project-level thesis. You invoke them by name. The persona scopes attention.

**Camp B: Small system prompts, big skills library.** Don't give the model a personality. Define *what* the agent is responsible for in a sentence; let the model handle *how*. Use skills as reference material the model consults when relevant. Wipe personas entirely.

Neither side dismissed the other. Both reported real results — and the difference was scale.

## Why It Matters

Speaker 5 — Camp A, with engineering management background — reported:

> *"I find that to be more effective, faster and better outcomes ... I have a software engineering agent, a test agent, a PR submission agent, CI/CD agent, compliance agent. I've created all these agents with these personas. ... When I invoke my software engineering agent to go do something, it's using that persona."*

Speaker 6 — Camp B, with company-scale eval infrastructure — reported:

> *"My company has recently been getting into this whole system like, 'oh, you're the designer, you're the PR reviewer, you're the product manager.' ... So basically the evaluation: we have a frozen snapshot of the repository, we say here's the problem, go fix it. ... At all, like so much, like we had — it was all chaos, like 500 people all adding their own skills and agents thing. What we found out is, like, you know, you wipe out all the personas and agents, it operates way, way better."*

Same approach, different scales, opposite outcomes.

## The Synthesis That Emerged

Everett's take, which the room broadly agreed with:

> *"Adopting a personality that they're like nice, if they have particular identity traits, versus like 'this is your responsibility, this is your role and it's professional, strictly professional' — I think that's more sustainable than trying to tell them like how to do things. ... You need to let the agent leverage his intelligence. ... Keep your system prompts small."*

Translation:
- **Define responsibility (small).** "You handle test design and assertion writing."
- **Don't define personality (avoid).** "You are a meticulous senior test engineer who..."
- **Don't define methodology (avoid).** "First analyze, then write a test plan, then..."

The model has the *how* baked in already. Adding persona language constrains it without helping it; sometimes constrains it counterproductively.

## When Personas Help (Camp A)

- **Solo or small-team development** where workflow is the bottleneck. Personas double as a routing layer — *"my CI/CD agent investigates this failure"* — that gives the human a clearer mental model of who-does-what
- **Domain projects with a strong thesis.** The persona references a project-level "this is what I believe is true" document, creating a chain of thought through every invocation
- **Workflow chaining.** Having explicit agents (`design` → `engineering` → `compliance` → `test`) gives you something to compose into a pipeline. *"It's like a kind of software development team."*

## When Personas Hurt (Camp B)

- **Scale.** When 500 people are each adding personas, the system collapses into incoherence. Wiping personas measurably improved eval scores
- **Newer models.** Personas were calibrated to 4.4–4.5 era models that needed more steering. *"I built these at like 4.0 or 4.5 where it did work really well, but I, you know — today, over the context."* Frontier models internalize the persona without prompting; layering another one creates confusion
- **Cost of validation.** Per-run evals to validate persona effectiveness cost *real* money (~$100/run, run 5×). Without evals, you're pattern-matching on memory of when it "felt better" — and LLMs are non-deterministic enough that pattern-matching lies to you

## How To Choose

Ask three questions:

**1. What's the scale of the persona library?**
- One or two personas, maintained by one or two people → Camp A is fine
- Dozens of personas, contributed by many → Camp B; collapse them

**2. Can you afford to validate?**
- Yes → run evals, let the data decide
- No → bias toward Camp B; small system prompts are cheap to maintain and harder to make actively worse

**3. Is the persona naming a routing aid or a behavioral steering aid?**
- Routing → keep the names, drop the personality language
- Behavioral steering → it's probably not steering as much as you think; try removing it for a week

## A Middle Path

The synthesis the room landed on: **named agents for routing, small system prompts for behavior, skills for reference material.**

- Named agents = "this is the agent that owns testing" (clear routing)
- Small system prompt = "you handle test design and assertion writing. Use the testing skill" (one sentence, defines scope, points at reference)
- Skill = the reference material with patterns, examples, anti-patterns (model consults when relevant)

This gets you Camp A's mental model and Camp B's robustness, at the cost of skill curation discipline.

## What Worked at the Event

- Speaker 5's setup (Camp A) is real, in production, and produces better outcomes than vanilla agent calls *for him*
- Speaker 6's eval data (Camp B) is real and showed the opposite at company scale
- Both attendees agreed: **the models are good enough now that elaborate persona scaffolding hurts more than it helps for new projects**
- Skills (vs personas) were broadly viewed as net positive — *"this is like a long-lived opinion"* — when the skill is reference material the model consults, not a personality it adopts

## Failure Modes

- **Persona drift.** Skills attached to a persona evolve independently; the persona definition stops describing what the persona actually does
- **Persona confusion.** Anthropic's system prompt already addresses Claude as "you are Claude, a coding agent." Layering "you are a senior test engineer named TestBot" on top is genuinely confusing and can degrade output
- **No evals, just vibes.** *"You need to be able to step back and get an objective view of how good your skills and your personas and stuff would be."* Without evals, you're guessing
- **Skill explosion.** Too many skills, none consulted. Skills only help when they're discoverable and apt; an unmaintained skill library is worse than none

## Gotchas

- Personas were vogue in the 4.x era for a reason. The advice in this guide is calibrated to current frontier models; six months from now the answer may shift again
- "Strictly professional" doesn't mean "cold." It means "no embedded identity traits the model has to maintain coherence with." Friendly, helpful, clear — those are model defaults, not personality
- If you adopt Camp B and your outcomes get worse, your *skills* probably need work, not your personas. The model needs reference material to do its job well

## Related

- [Verifier-driven loops](verifier-driven-loops.md) — what each agent (persona or not) executes against
- [Review the intent, not the code](review-the-intent-not-the-code.md) — what the human-vs-agent boundary should be
- BSOTA #1: [agent-teams-code-review.md](../../2026-02-17/techniques/agent-teams-code-review.md) — Camp A approach in practice

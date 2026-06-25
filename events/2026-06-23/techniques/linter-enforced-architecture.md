# Linter-Enforced Architecture

**Difficulty:** Intermediate
**Built during BSOTA #5:** No — described and partially demoed by multiple attendees

---

## What It Is

Encode the architectural rules your AI agent *keeps breaking* as lint checks, so the build fails when they're violated. The lint becomes the agent's source of truth — not a CLAUDE.md note, not a code-review reminder. A failed CI run.

The rules worth lifting into lints are the ones models keep getting wrong even after you tell them, because they're statistical-prior violations: dependency injection direction, file-size limits, public API surface area, allowed boundary crossings.

## Why It Matters

Two patterns from BSOTA #5 converge here:

**1. Models invert dependency injection direction.**

> *"The dependency direction, like the dependency injection direction of code — the models are just constantly fucking that up."*

The model's prior is to take the shortest path: import the concrete thing, call it directly. But your architecture says the API facade should depend on abstract behavior, not on concrete state. CLAUDE.md telling the model "use dependency injection" doesn't help — the model believes it is, and the violation slips through review. A lint that catches forbidden imports between layers fails the build, every time.

**2. Files should fit on one screen.**

> *"Before AI I'd get really anxious if I had a file that I need to scroll. So it needs to be like 30 lines or so and a method needs to be like maybe 5 to 7 lines maximum."*

The motivation isn't aesthetic. Smaller files compose better for AI editing — less context to load, less likelihood of an accidental rewrite of unrelated logic, more chances for the model to leave the function alone when the change doesn't need it.

These rules are violated *constantly* without lint enforcement. With lint enforcement, the agent learns to design around them.

## How To Do It

### Step 1: Catalog what the model keeps getting wrong

Spend a week noting the architectural corrections you give to the model. Patterns will emerge:

- "You imported the concrete class instead of the interface"
- "You inlined that helper instead of extracting it"
- "You added a public method when it should have been private"
- "You crossed the device boundary unnecessarily" (in Everett's GPU case)
- "You put business logic in the controller"

Each of these is a candidate lint.

### Step 2: Write the lint, not the doc

For each pattern, ask: *can a deterministic check catch this?* If yes, prefer the lint. If no, fall back to docs — but tighten the docs to be one-line, declarative, and ideally co-located with the rule's enforcement.

Examples by stack:
- **Python:** `ruff` custom rules, `pylint` checks, AST grep
- **TypeScript:** ESLint custom rules, `eslint-plugin-boundaries`, `import/no-restricted-paths`
- **Rust:** `clippy` lints, dependency-graph checks via `cargo-deny`
- **GPU code:** custom AST traversal looking for forbidden boundary crossings (Everett's example: H↔D method calls outside an allowlist)

### Step 3: Run lints in CI and locally as a pre-commit

The lint only enforces if the agent *sees* it failing. Pre-commit and CI both. Agent-friendly: make the failure message tell the agent how to fix it, not just what failed.

### Step 4 (advanced): Optimize a code-golf score

Everett described a college professor's tool that scored a codebase like golf: every additional line in a function above 50 adds a point, every additional public API method between modules adds points, every mutable shared variable adds points. Lower is better.

The technique: build a score, then run an auto-research loop constrained to not touch tests, told to **maximize code removed** while keeping all tests green. The loop converges on minimal, cleanly-decoupled code.

This is verifier-driven refactoring; see [Verifier-driven loops](verifier-driven-loops.md).

## What Worked at the Event

- Speaker 4 runs aggressive linter settings beyond defaults — including formatting rules so strict that *humans* have to think about them. The model treats them as constraints; he treats them as a shared standard
- His PR practice: he doesn't read PRs anymore. The lint + AI reviewer handles code quality; he reviews intent only. See [Review the intent, not the code](review-the-intent-not-the-code.md)
- Everett's GPU lints: enforce that all data transfers between CPU and GPU happen only at the model input boundary, output boundary, and a small set of explicitly-named test scopes. Anything else fails the build

## What's Hard

- **Writing the lint is more work than writing the doc.** That's the point — the time investment compounds because the agent stops violating the rule, instead of violating it 100 more times and you correcting it 100 more times
- **Lints aren't free.** Aggressive lint settings can frustrate humans (and agents) on legitimate exceptions. Use ignore comments sparingly, never silently
- **Static analysis depth matters.** Most off-the-shelf linters work at the single-file level. To enforce dependency direction or boundary rules, you may need cross-file static analysis (which is real work to set up)
- **The model can fight back.** A confident agent will sometimes "fix" the lint by silencing it. Add a check that lint config changes require human approval

## Failure Modes

- **Lints that nobody can pass.** Tune to the codebase's actual structure, not an idealized one
- **Lints without rationale.** When the agent (or a new contributor) hits a failing lint, they should be able to read *why*. Comment the rule definition
- **Over-fitting.** If you start chasing every model failure into a new lint, you'll end up with hundreds of bespoke rules. Pick the ones that catch genuine architectural drift, not stylistic preference

## Gotchas

- Linter culture varies wildly between stacks. JS/TS communities are comfortable with it; Python culture is more permissive; C++ is fragmented. Adapt the technique to where the community already lives
- "Static analysis" is more than linting. As an attendee noted: *"You get into stack analysis, I think, is more of what you were playing with."* Linters look at one file at a time. The architectural rules you most want to enforce often need cross-file analysis — that's a step up in tooling complexity

## Related

- [Verifier-driven loops](verifier-driven-loops.md) — lints as verifiers for refactoring loops
- [Review the intent, not the code](review-the-intent-not-the-code.md) — once lints handle quality, what's left for humans

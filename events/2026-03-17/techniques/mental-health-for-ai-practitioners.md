# Mental Health for AI Practitioners

**Difficulty:** Beginner
**Source:** Fireside chat with Daniel + group discussion

---

## What It Is

Practical strategies for avoiding burnout when working with AI agents — especially when running multiple agents in parallel. This isn't abstract wellness advice. It's what practitioners working 8+ hours a day with AI have found necessary to sustain their output.

## Why It Matters

Daniel cited Pydantic's article ["The Human in the Loop is Exhausted"](https://pydantic.dev/articles/the-human-in-the-loop-is-exhausted) as required reading for anyone running parallel agents. The mental load of reviewing AI output, making judgment calls, and context-switching between workspaces is qualitatively different from traditional coding — and the tools don't have built-in guardrails for the human.

Everett raised the broader guilt loop: feeling behind on the state of AI compounds the burnout from coding with AI all day.

## Strategies

### 1. Guard Your Dopamine

Overstimulation warning signs:
- Constantly switching between Slack, Claude, and social media
- Checking agent output compulsively instead of letting it finish
- Feeling restless when you're not getting notifications

**What to do:**
- Silence Slack. Check it at designated times only. If someone urgently needs you, they'll call.
- Practice "set and forget" — launch an agent, move to the next workspace, resist watching it run.
- Block social media during deep work sessions.

### 2. Move Your Body

Daniel uses Apple Watch stand/walk reminders to step away every 30 minutes. Even a short walk improves long-term productivity and breaks the dopamine-checking cycle.

This sounds obvious. It's also the first thing that gets dropped when you're in flow with 3 agents running.

### 3. Compartmentalize Your Work

Block out 5 similar issues and work through them together rather than switching between unrelated codebases mid-session. Context-switching between problem domains is far more draining than context-switching between related tasks.

### 4. Stay Current Without Going All In

Daniel's approach to keeping up with the field:
1. Ask Claude to make a single PDF on a new topic
2. Feed it into NotebookLM
3. Get a ~20-minute podcast summary
4. Decide whether the topic is worth a deep dive

This lets you assess new tools and techniques without the mental cost of hands-on exploration for every new thing that launches.

### 5. "Embrace the Stupid"

Pick a tool and run with it until there's significant evidence to switch. Constantly evaluating alternatives is a form of procrastination that feels productive but drains your decision-making capacity.

This applies to models, editors, orchestration tools, hosting providers — everything. The cost of a slightly suboptimal tool is almost always lower than the cost of perpetual evaluation.

### 6. Recognize the Guilt Loop

Feeling behind on AI developments is itself a source of burnout. The field moves faster than any individual can track. Accept that you will always be "behind" on something and focus on depth in your actual workflow rather than breadth across the ecosystem.

## Required Reading

- [The Human in the Loop is Exhausted](https://pydantic.dev/articles/the-human-in-the-loop-is-exhausted) — Pydantic's article on the mental load of AI-assisted development
- *Prediction Machines* — University of Toronto economists on what happens when the cost of code goes down (the cost of good judgment goes up)

## Related Techniques

- [Voice-to-Text Workflow](voice-to-text-workflow.md) — Less mentally taxing than typing prompts
- [Parallel Agents with Conductor](parallel-agents-with-conductor.md) — The workflow that makes these strategies necessary

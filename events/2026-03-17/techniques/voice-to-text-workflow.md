# Voice-to-Text Agent Workflow

**Difficulty:** Beginner
**Source:** Daniel's live demo + discussion

---

## What It Is

Replace typing prompts with voice dictation. Speaking a prompt takes 10–15 seconds vs. typing, is far less mentally taxing, and pairs naturally with Conductor's keyboard shortcuts for a rapid multi-agent workflow.

## Why It Matters

When you're running 3–5 agents in parallel, the bottleneck shifts to *you* — how fast you can specify tasks and review output. Typing detailed prompts is slow and draining. Voice-to-text eliminates the friction of prompt composition so you can focus on judgment (what to build) rather than mechanics (how to type it).

Daniel runs Conductor at coffee shops with a lapel mic. His workflow: speak a task, hotkey to the next workspace, review, merge — cycling through workspaces every few minutes.

## How To Do It

### Hardware

A lapel mic produces cleaner audio than a laptop mic, especially in noisy environments. Any clip-on mic that connects via USB-C or Bluetooth works. Daniel uses one at coffee shops.

### Software Options

| Tool | Platform | Notes |
|------|----------|-------|
| **macOS Dictation** | macOS | Built-in. Press `Fn` twice (or customize) to start dictation. Works system-wide. |
| **Whisper** | Cross-platform | OpenAI's open-source speech recognition. Run locally for privacy. |
| **Willow** | Cross-platform | Open-source, designed for always-on voice interfaces. |
| **Superwhisper** | macOS | Paid. Low-latency, works in any text field. Popular with developers. |

### Workflow with Conductor

1. **`Ctrl+N`** — Open new Conductor workspace
2. **Speak** — Describe the task in 10–15 seconds
3. **Tab to next workspace** — Review output from a running agent
4. **Hotkey** — Create PR, merge, or fix CI/CD
5. **Repeat**

The rhythm becomes: speak, switch, review, merge. Each cycle takes 1–3 minutes.

### Tips for Better Voice Prompts

- **Speak in complete sentences.** Voice-to-text works best with natural language, not keyword fragments.
- **State the outcome first, then constraints.** "Fix the blog title to be shorter. Keep it under 60 characters. Don't change the slug."
- **Don't dictate code.** Speak the intent and let the agent write the implementation.
- **Pause before technical terms.** Gives the transcription model time to context-switch.

## The "Set and Forget" Discipline

Daniel's rule: resist watching agents run. Context-switching to check on them costs more time than an occasional bad outcome that needs a revert. Speak the prompt, move to the next workspace, and trust the test harnesses to catch errors.

Compartmentalize your work: block out 5 similar issues and work through them together rather than switching between unrelated codebases mid-session.

## What to Watch Out For

- **Transcription errors in technical terms.** Review the transcribed prompt before the agent starts, especially for function names, file paths, or config values.
- **Noise levels.** A lapel mic helps, but very noisy environments will still degrade quality.
- **Habit formation.** Voice-to-text feels awkward at first. Give it a full week before evaluating.

## Related Techniques

- [Parallel Agents with Conductor](parallel-agents-with-conductor.md) — The orchestration tool that voice-to-text pairs with
- [Mental Health for AI Practitioners](mental-health-for-ai-practitioners.md) — Voice-to-text is less mentally taxing than typing

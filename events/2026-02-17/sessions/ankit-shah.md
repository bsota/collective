# Ankit Shah — Session Notes

## Techniques Explored

**Hooks, Custom Subagents, Security Automation, and CLAUDE.md Configuration**

I focused on building a full Claude Code power-user setup: configuring global preferences via CLAUDE.md, creating lifecycle hooks for git safety, consolidating 121 custom subagents into 31 purpose-built agents, and building custom skills for content workflows.

---

## What I Tried

### 1. Hooks — Git Branch Safety Guard

Set up a `PreToolUse` hook in `~/.claude/settings.json` that fires before every Bash command. If the command contains `git push` or `git commit`, it prints the current branch name as a warning so you can catch wrong-branch commits before they happen.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT\" | grep -q 'git push\\|git commit'; then branch=$(git branch --show-current); echo \"⚠️  Current branch: $branch\"; fi"
          }
        ]
      }
    ]
  }
}
```

**What worked:** The hook fires reliably before every git operation, giving you a visual check before Claude commits to the wrong branch. Hook property names must be **PascalCase** (`PreToolUse`, not `preToolUse`) — the schema validation rejects camelCase.

**What didn't work:** The initial attempt used `preToolUse` (camelCase) which silently failed schema validation. The error message from Claude Code's settings validator was helpful once I read it carefully — it listed the valid enum values.

### 2. Custom Subagents — From 121 to 31 Consolidated Agents

Started with 121 individual agent files in `~/.claude/agents/` (one per narrow domain — `react-specialist.md`, `vue-expert.md`, `angular-architect.md`, etc.). This caused two problems:
- Agent selection was noisy — too many similar options for Claude to pick from
- Most agents were generic boilerplate never actually invoked

**Merge strategy:** Grouped agents by domain and consolidated:

| Merged Agent | Absorbed From | Model |
|---|---|---|
| `frontend-developer` | react-specialist, vue-expert, angular-architect, svelte-developer, nextjs-developer, ui-designer | sonnet |
| `backend-developer` | django, laravel, rails, spring-boot, dotnet, api-designer | sonnet |
| `data-scientist` | data-analyst, data-engineer, data-researcher, analytics-engineer | opus |
| `ml-engineer` | machine-learning-engineer, mlops-engineer, computer-vision-engineer, nlp-engineer | opus |
| `infrastructure-engineer` | cloud-architect, terraform, k8s, docker, devops, sre, network + 5 more | sonnet |
| `security-specialist` | security-engineer, security-auditor, penetration-tester, compliance-auditor | sonnet |
| `testing-specialist` | test-automator, qa-expert, performance-engineer, chaos-engineer, accessibility-tester | sonnet |
| `content-writer` | content-strategist, technical-writer, documentation-engineer, api-documenter | sonnet |
| `business-strategist` | business-analyst, product-manager, project-manager, scrum-master + 6 more | sonnet |

**New purpose-built agents created:**
- `substack-writer` — Substack-only content, no cross-platform leakage
- `latex-editor` — Preserves chronological ordering, won't add unauthorized formatting
- `pdf-processor` — Always splits before reading, never retries failed reads
- `social-media-writer` — Platform-specific content, one platform at a time

**What worked:** Adding a `## Workflow Rules` block to every agent's system prompt. Agents don't inherit CLAUDE.md — they only see their own markdown file. Without explicit rules in the agent prompt, subagents ignore your global preferences.

**Key insight:** Use `model: opus` only for agents doing complex multi-step reasoning (debugger, data-scientist, ai-engineer). Use `model: sonnet` for everything else — it's faster, cheaper, and equally capable for structured/routine tasks.

### 3. Audio Notification Hooks — Different Sounds for Different Events

Created a `~/.claude/hooks/notify.sh` script that plays **distinct macOS sounds** depending on what Claude Code needs:

- **Task complete** (`Stop` hook) → plays `Hero.aiff` + macOS notification "Task complete"
- **Permission needed** (`Notification` hook, type `permission_prompt`) → plays `Glass.aiff` + notification "Permission needed"
- **Waiting for input** (`Notification` hook, type `idle_prompt`) → plays `Glass.aiff` + notification "Waiting for input"

This means you can walk away from your desk and **hear** whether Claude finished its work (heroic chime) or is blocked waiting for approval (glass ping).

**Settings configuration:**

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify.sh stop",
            "timeout": 10
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/notify.sh notification",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

**The notify.sh script:**

```bash
#!/bin/bash
# Claude Code notification hook
# Usage: notify.sh <event_type>
#   event_type: "stop" or "notification"

set -euo pipefail

EVENT_TYPE="${1:-stop}"
INPUT=$(cat)

# --- Stop hook guard: prevent infinite loops ---
if [ "$EVENT_TYPE" = "stop" ]; then
  STOP_HOOK_ACTIVE=$(echo "$INPUT" | /usr/bin/python3 -c \
    "import sys,json; print(json.load(sys.stdin).get('stop_hook_active', False))" \
    2>/dev/null || echo "False")
  if [ "$STOP_HOOK_ACTIVE" = "True" ]; then
    exit 0
  fi
fi

# --- Build message and pick sound based on event type ---
case "$EVENT_TYPE" in
  stop)
    TITLE="Claude Code"
    MESSAGE="Task complete"
    SOUND="/System/Library/Sounds/Hero.aiff"
    ;;
  notification)
    TITLE="Claude Code"
    TYPE=$(echo "$INPUT" | /usr/bin/python3 -c \
      "import sys,json; print(json.load(sys.stdin).get('type', 'unknown'))" \
      2>/dev/null || echo "unknown")
    case "$TYPE" in
      permission_prompt) MESSAGE="Permission needed" ;;
      idle_prompt)       MESSAGE="Waiting for input" ;;
      *)                 MESSAGE="Needs attention" ;;
    esac
    SOUND="/System/Library/Sounds/Glass.aiff"
    ;;
  *)
    exit 0
    ;;
esac

# --- Send macOS notification + play sound concurrently ---
osascript -e "display notification \"${MESSAGE}\" with title \"${TITLE}\"" &
afplay "$SOUND" &
wait

exit 0
```

**Key details:**
- The `stop_hook_active` guard prevents infinite loops (Stop hooks can themselves trigger Stop events)
- `afplay` and `osascript` run concurrently with `&` so the hook completes quickly
- The 10-second timeout in settings prevents hung hooks from blocking Claude Code
- Works on macOS only (uses `afplay` and `osascript`) — Linux users would need `paplay` or `aplay` instead

### 4. Security & Safety Patterns

The hook approach creates a **lightweight security layer** without requiring external tools:

- **Branch verification** before every commit/push (prevents wrong-branch accidents)
- **Audio alerts** when permission is needed (so you never miss a blocked operation)
- **Exit code 2** from any hook blocks the tool execution entirely (useful for preventing destructive commands)
- **PreToolUse hooks** can inspect `$CLAUDE_TOOL_INPUT` to detect dangerous patterns like `rm -rf`, `git push --force`, or `DROP TABLE`

Potential extensions I'd like to explore:
- A hook that blocks commits containing `.env` files or credentials
- A PostToolUse hook that runs linters after every file edit
- A Stop hook that auto-commits work-in-progress when a session ends

### 4. Global CLAUDE.md Configuration

Created `~/.claude/CLAUDE.md` (global, applies to all projects) with rules derived from the `/insights` analysis of 68 sessions:

- **File Handling**: Always split large PDFs before reading
- **Workflow Preferences**: Draft immediately, don't over-ask, platform-specific content only
- **Git Operations**: Verify branch before commit/push
- **LaTeX**: Preserve chronological ordering, don't add unauthorized formatting

### 5. Custom Skills

Created a `/substack` skill at `.claude/skills/substack/SKILL.md` that enforces:
- Substack-only output (no Twitter/social media content mixed in)
- Immediate drafting with minimal research
- Auto-save to `drafts/substack/` with date prefix

---

## Key Takeaways

1. **Agents don't inherit CLAUDE.md** — this is the single most important thing to know about custom subagents. Your global rules are invisible to them unless you put the rules in each agent's system prompt.

2. **Fewer, broader agents > many narrow ones** — 31 consolidated agents with clear domain boundaries route better than 121 overlapping specialists. Claude's agent selection improves dramatically with less noise.

3. **Hooks are the control layer** — they're the mechanism that makes Claude Code safe for production workflows. A simple branch-check hook prevents the most common git mistake.

4. **Model selection matters for cost and speed** — most agent tasks don't need opus. Reserve it for complex reasoning; use sonnet for everything else.

---

## Resources

- [The Ultimate Claude Code Guide](https://ankitshah009.substack.com/p/the-ultimate-claude-code-guide) — Comprehensive guide covering CLAUDE.md, hooks, skills, subagents, MCP, and advanced workflows
- [Claude Code Hooks Reference](https://code.claude.com/docs/en/hooks) — Official hooks documentation
- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents) — Official subagent documentation
- [Claude Code Plugins](https://code.claude.com/docs/en/plugins) — Plugin ecosystem overview

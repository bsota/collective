# Audio Notification Hooks

**Difficulty:** Intermediate
**Built during BSOTA #1:** Yes — one group programmed differentiated sounds during the breakout

---

## What It Is

Configure Claude Code to play different sounds depending on what's happening: a distinct sound when a task completes, a different sound when Claude needs your permission, and another when Claude has a question. This lets you multitask without watching the terminal — you *hear* what's going on.

## Why It Matters

Claude Code sessions on long tasks can run for minutes. Without notifications, you're either watching the terminal (wasting time) or checking back randomly (missing permission prompts that block progress). Audio hooks solve both problems.

During the event, the group that built this described it as immediately useful — the kind of small change that compounds across every session.

## How To Do It

### macOS Setup

Add this to your `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Hero.aiff &",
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
            "command": "afplay /System/Library/Sounds/Glass.aiff &",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

This gives you:
- **Hero sound** → task complete, Claude is done
- **Glass sound** → Claude needs your attention (permission prompt or question)

### Full Script with macOS Notifications

For a more complete setup with desktop notification banners, create `~/.claude/hooks/notify.sh`:

```bash
#!/bin/bash
# Claude Code notification hook
# Usage: notify.sh <event_type>

set -euo pipefail

EVENT_TYPE="${1:-stop}"
INPUT=$(cat)

# Prevent infinite loops on Stop hooks
if [ "$EVENT_TYPE" = "stop" ]; then
  STOP_HOOK_ACTIVE=$(echo "$INPUT" | /usr/bin/python3 -c \
    "import sys,json; print(json.load(sys.stdin).get('stop_hook_active', False))" \
    2>/dev/null || echo "False")
  if [ "$STOP_HOOK_ACTIVE" = "True" ]; then
    exit 0
  fi
fi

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

osascript -e "display notification \"${MESSAGE}\" with title \"${TITLE}\"" &
afplay "$SOUND" &
wait

exit 0
```

Make it executable:

```bash
chmod +x ~/.claude/hooks/notify.sh
```

Then reference it in `~/.claude/settings.json`:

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

### Windows Setup

On Windows, use PowerShell with `System.Windows.Forms.NotifyIcon` for system tray balloons and `System.Media.SoundPlayer` for audio:

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{ "type": "command", "async": true,
        "command": "powershell.exe -File notify.ps1 -SoundFile 'Windows Notify.wav' -Message 'Done'" }]
    }],
    "Notification": [{
      "hooks": [{ "type": "command", "async": true,
        "command": "powershell.exe -File notify.ps1 -SoundFile 'Windows User Account Control.wav' -Message 'Permission Required'" }]
    }]
  }
}
```

**Important:** Pass the PS1 as a `-File` argument. Inline PowerShell in hook commands gets mangled by shell variable expansion.

### Available macOS Sounds

Browse `/System/Library/Sounds/` for options:

| Sound | Good For |
|-------|----------|
| `Hero.aiff` | Task complete — triumphant, distinctive |
| `Glass.aiff` | Permission needed — gentle, attention-getting |
| `Funk.aiff` | Error or warning |
| `Ping.aiff` | Subtle notification |
| `Purr.aiff` | Background completion |
| `Submarine.aiff` | Deep notification |

You can also use custom audio files — any `.aiff`, `.mp3`, or `.wav` file works with `afplay`.

## Hook Events Reference

| Event | When It Fires | Typical Sound |
|-------|--------------|---------------|
| `Stop` | Claude finished its turn | Completion sound |
| `Notification` (type: `permission_prompt`) | Claude needs tool approval | Attention sound |
| `Notification` (type: `idle_prompt`) | Claude has a question | Question sound |
| `SubagentStop` | A subagent finished | Subtle completion |

**Note:** There is no dedicated "plan finished" hook yet. `SubagentStop` with a `Plan` matcher is the closest workaround.

## Gotchas

- **Stop hook infinite loops** — Stop hooks can themselves trigger Stop events. The `stop_hook_active` guard in the script above prevents this. Without it, you get an infinite sound loop.
- **Use `async: true`** (or `&` in the command) so notification hooks don't block Claude's execution.
- **Set a timeout** (10 seconds is safe) to prevent hung hooks from blocking everything.
- **Hook property names must be PascalCase** — `PreToolUse`, not `preToolUse`. The schema validation rejects camelCase silently.

## Related Techniques

- [Insights-Driven Workflow](insights-driven-workflow.md) — `/insights` may suggest notification hooks
- [Context Routing](context-routing.md) — another hook pattern (injecting context instead of playing sounds)
- [Sandboxing Claude Code](sandboxing-claude-code.md) — safety hooks that *block* actions instead of notifying

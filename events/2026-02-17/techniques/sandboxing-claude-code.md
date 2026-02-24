# Sandboxing Claude Code

**Difficulty:** Intermediate
**Built during BSOTA #1:** Discussed by a startup founder who runs this in production

---

## What It Is

Restrict Claude Code to a single directory on your machine using OS-level user permissions. Claude can do whatever it wants inside the sandbox — read, write, execute — but cannot access anything else on your filesystem. This gives you the confidence to say "go for it" without worrying about Claude touching sensitive files.

## Why It Matters

Security anxiety was a latent concern at the event. Multiple attendees asked about what Claude should and shouldn't be allowed to do. The most common fear: Claude accessing or modifying files outside the project you're working on.

The sandbox approach solves this at the OS level — not by asking Claude to follow rules (which it might not), but by making it *physically impossible* for Claude to access restricted areas.

## How To Do It

### Approach 1: CLAUDE.md Path Restriction (Soft Boundary)

The simplest approach — add path restrictions to your global CLAUDE.md:

```markdown
# Security Rules
- You may ONLY read, write, and execute files within ~/github/
- If a file or path is outside ~/github/, reject the operation
- Never access ~/Downloads/, ~/Documents/, or any path outside the sandbox
```

**Limitation:** This is a soft boundary. CLAUDE.md is an instruction, not an enforcement mechanism. Claude will follow it most of the time, but it's not guaranteed.

### Approach 2: OS-Level User Permissions (Hard Boundary)

This is what the startup founder at the event uses. Create a dedicated OS user with restricted permissions:

**macOS:**

```bash
# Create a dedicated user for Claude Code
sudo dscl . -create /Users/claudeuser
sudo dscl . -create /Users/claudeuser UserShell /bin/bash
sudo dscl . -create /Users/claudeuser UniqueID 601
sudo dscl . -create /Users/claudeuser PrimaryGroupID 20
sudo dscl . -create /Users/claudeuser NFSHomeDirectory /Users/claudeuser

# Create the sandbox directory
sudo mkdir -p /Users/claudeuser/github
sudo chown -R claudeuser:staff /Users/claudeuser/github

# Remove execute permissions for claudeuser on everything else
# (Your main user's files are already not accessible to other users by default)
```

Then run Claude Code as that user:

```bash
sudo -u claudeuser claude
```

**Linux:**

```bash
# Create dedicated user
sudo useradd -m -s /bin/bash claudeuser

# Create sandbox
sudo mkdir -p /home/claudeuser/github
sudo chown -R claudeuser:claudeuser /home/claudeuser/github

# Run Claude Code as the sandboxed user
sudo -u claudeuser claude
```

The key insight: the sandbox user only has permissions to the github folder. Even if Claude tries to access the rest of the machine, the OS blocks it.

### Approach 3: Combine Both

Use CLAUDE.md restrictions (so Claude doesn't even try to access restricted areas) PLUS OS-level permissions (so it can't succeed even if it does try). Belt and suspenders.

### Approach 4: Hook-Based Blocking

For specific dangerous operations, use PreToolUse hooks that block execution:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT\" | grep -qE 'rm -rf|git push --force|DROP TABLE'; then echo 'BLOCKED: Dangerous command detected' >&2; exit 2; fi"
          }
        ]
      }
    ]
  }
}
```

**Exit code 2** from any hook blocks the tool execution entirely. Claude will see the block and try a different approach.

## What Worked at the Event

The startup founder described his setup:
- One folder under which he has GitHub — that's the only thing Claude Code has access to
- A separate OS user with permissions scoped to that folder only
- Anything external to that path cannot be read, written, or executed by Claude
- He has separate sensitive code that Claude never sees

His reasoning: he keeps proprietary code completely isolated from Claude's access. The sandbox means Claude can operate freely within the development folder without any risk to sensitive files elsewhere on the machine.

## Gotchas

- **CLAUDE.md restrictions are soft** — Claude generally follows them but they're not enforced at the OS level. For real security, use OS-level permissions.
- **The sandboxed user needs access to Claude Code itself** — make sure the `claude` binary is accessible to the sandbox user.
- **Git credentials** — if you're using SSH keys or credential helpers, the sandbox user needs its own set. Don't share your main user's credentials.
- **File transfer** — to work on files from outside the sandbox, you need to copy them in. The founder's workflow: "If there is an external path that I have, say a file in downloads and I want it, I have to make sure that it comes into my GitHub folder."
- **Exit code 2 blocking** — hooks that return exit code 2 block the operation entirely. Exit code 0 allows it. Any other exit code is treated as a warning but the operation proceeds.

## Related Techniques

- [Audio Notification Hooks](audio-notification-hooks.md) — hooks for notification instead of blocking
- [CLAUDE.md Architecture](claude-md-architecture.md) — where to put the path restriction rules

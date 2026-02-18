# Session Notes — Kyle

**Event:** Building the State of the Art — Claude Code Edition, Feb 17 2026
**Focus:** Hooks, global skills, cross-tool analysis (Claude Code + Cursor)

---

## Techniques Explored

### 1. Mining Your Own Usage Data for Insights

Claude Code has a built-in `/insights` command that generates a report from your session history. But Cursor stores its full chat history in a SQLite database at:

```
~/.config/Cursor/User/globalStorage/state.vscdb  # macOS/Linux
%APPDATA%/Cursor/User/globalStorage/state.vscdb   # Windows
```

You can extract and analyze all your Cursor sessions programmatically using Python's built-in `sqlite3` module — no extra installs needed. The schema:

- `cursorDiskKV` table — keyed by `composerData:<uuid>` and `bubbleId:<composerUUID>:<bubbleUUID>`
- Each `composerData` entry has `fullConversationHeadersOnly` (ordered list of message IDs) and metadata like `name`, `lastUpdatedAt`
- Each `bubbleId` entry has the actual message content in `text` field. `type: 1` = user, `type: 2` = AI

**Key insight:** The database is 3+ GB but the actual chat data is compact JSON strings. Python can extract all 295 sessions with message samples in seconds.

**What works:** Pre-aggregate in Python first, then pass the compact summary (~17KB) to Claude for analysis. Dumping raw data overflows context and produces shallow analysis.

```python
# Pattern: pre-aggregate, then analyze
cursor.execute("SELECT key, value FROM cursorDiskKV WHERE key LIKE 'composerData:%'")
# ... extract, categorize, count friction signals in Python ...
# Then pass ~17KB JSON summary to Claude for narrative
```

### 2. Global Skills as Slash Commands

Skills in `~/.claude/skills/<name>/SKILL.md` become `/name` slash commands available across **all projects** — not just the current one. Project-level skills (`.claude/skills/`) override global ones if names conflict.

Three globals that eliminated the most repeated friction:

**`~/.claude/skills/commit/SKILL.md`** → `/commit`
```markdown
Run `git diff --stat` to see changed files (do NOT read file contents).
Group tracked changes into logical commits by feature/area.
Present proposed groups as a numbered list and wait for approval.
After approval: stage files, commit each group with a conventional commit message.
Never touch untracked files. Never re-read diffs you've already seen.
```

**`~/.claude/skills/errors/SKILL.md`** → `/errors`
```markdown
Run `npm.cmd run typecheck` and fix all errors. If you have any questions
about intended behavior before fixing, ask them first. Otherwise fix
everything and confirm when clean.
```

**What works:** Skills encode your workflow preferences once so you stop re-explaining them every session. The commit skill specifically prevents Claude from over-exploring diffs — a common time sink.

### 3. Differentiated Notification Hooks by Event Type

Claude Code supports lifecycle hooks in `~/.claude/settings.json`. Different events warrant different alerts:

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{ "type": "command", "async": true,
        "command": "powershell.exe -File notify.ps1 -SoundFile 'Windows Notify.wav' -Message 'Done'" }]
    }],
    "PermissionRequest": [{
      "hooks": [{ "type": "command", "async": true,
        "command": "powershell.exe -File notify.ps1 -SoundFile 'Windows User Account Control.wav' -Message 'Permission Required'" }]
    }],
    "Notification": [
      { "matcher": "idle_prompt", "hooks": [{ "type": "command", "async": true,
          "command": "powershell.exe -File notify.ps1 -SoundFile 'Windows Notify Email.wav' -Message 'Claude has a question'" }]
      }
    ]
  }
}
```

**On Windows:** Use a PowerShell script with `System.Windows.Forms.NotifyIcon` for system tray balloons + `System.Media.SoundPlayer` for audio. Pass the PS1 as a `-File` argument to avoid variable expansion issues with inline commands.

**Key hook events for notifications:**
- `Stop` — Claude finished its turn, ready for input
- `PermissionRequest` — needs your approval for a tool
- `Notification` with `idle_prompt` matcher — Claude has a question
- `SubagentStop` with `Plan` matcher — plan subagent finished (closest to "plan done")

**What doesn't exist yet:** A dedicated "plan finished" hook. `SubagentStop` with matcher `"Plan"` is the workaround.

### 4. Cross-Tool Workflow Analysis

Running `/insights` on Claude Code and doing the same extraction on Cursor revealed a clean split in how the tools were being used:

| | Cursor | Claude Code |
|---|---|---|
| **Mode** | Explore, design, debug | Execute, commit, verify |
| **Domains** | GLSL shaders, Python, TypeScript | TypeScript only |
| **Session style** | Conversational, iterative | Directive, high-delegation |
| **Avg msgs/session** | ~10 | ~6 |

The tools are complementary, not redundant. Cursor for active development where things are ambiguous. Claude Code for when the answer is known and needs execution.

**Friction pattern that appeared in both:** Claude jumping to implementation before design is aligned. Mitigation: explicit "don't code yet, discuss first" at session start, or encode it in CLAUDE.md.

---

## What Worked

- **Pre-aggregating before analysis** — Python does the heavy lifting (categorization, friction detection, stats), Claude does narrative. This is the right pattern for any large dataset analysis.
- **Global skills for repeated workflows** — encoding `/commit` behavior once saves significant time across sessions.
- **`async: true` on notification hooks** — hooks don't block Claude's execution when they fire.
- **Parameterized PS1 script** — one script handles all notification types via `-SoundFile`, `-Title`, `-Message` params rather than duplicating logic.

## What Didn't Work / Gotchas

- **Inline PowerShell in hook commands** — shell variable expansion (`$n`, `$player`) gets mangled when the command string passes through bash. Use a `-File` reference to a `.ps1` script instead.
- **`npm typecheck` vs `npm run build`** — typecheck misses errors that the full build catches. Always specify the full build command in CLAUDE.md and skills.
- **No "plan finished" hook** — `SubagentStop` with `Plan` matcher is the closest available event. A dedicated hook doesn't exist yet.
- **Dumping raw SQLite data to Claude** — 150KB+ of raw JSON overflows context. Pre-aggregate first.

## Key Takeaway

**Use code to summarize data, use Claude to interpret it.** Whether you're analyzing your own chat history or debugging a large codebase, the pattern is the same: write a script that reduces the data to a compact, structured summary, then let the model focus on insight and narrative rather than counting and categorizing.

The same principle applies to CLAUDE.md and skills: write rules once in structured form so the model doesn't have to rediscover your preferences every session.

## Resources

- [Claude Code Hooks docs](https://code.claude.com/docs/en/hooks-guide)
- [Skills / Slash Commands](https://code.claude.com/docs/en/skills)
- Cursor SQLite schema: `%APPDATA%/Cursor/User/globalStorage/state.vscdb` — tables: `ItemTable`, `cursorDiskKV`
- Codex CLI non-interactive mode: `codex exec "your prompt"` — streams to stderr, final result to stdout

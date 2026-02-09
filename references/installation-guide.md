# Installation Guide

Get Claude Code running on your machine in under 10 minutes.

---

## Prerequisites

- **macOS, Linux, or Windows (WSL)**
- **Node.js 18+** (if not installed, Homebrew will handle it)
- **An Anthropic account** with a Claude Pro or Team subscription

---

## Step 1: Install Homebrew (if needed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Step 2: Install Node.js (if needed)

```bash
brew install node
```

Verify:
```bash
node --version  # Should be 18+
```

## Step 3: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

## Step 4: Launch Claude Code

```bash
cd your-project-directory
claude
```

On first launch, Claude Code will open a browser window for authentication. Sign in with your Anthropic account.

## Step 5: Verify

Once authenticated, you should see the Claude Code terminal prompt. Try:

```
> What files are in this directory?
```

Claude will read your project and respond.

---

## Helpful First Commands

| Command | What it does |
|---------|-------------|
| `claude` | Start an interactive session in the current directory |
| `claude "do something"` | Run a one-shot command |
| `/help` | Show available commands within a session |
| `/compact` | Compress context when the session gets long |
| `/quit` | Exit the session |

---

## Setting Up for the Event

1. Clone this repo:
   ```bash
   git clone https://github.com/<org>/building-the-state-of-the-art.git
   cd building-the-state-of-the-art
   ```

2. Start Claude Code in the repo:
   ```bash
   claude
   ```

3. Claude will have access to all the reference materials. Try asking it about a technique from the glossary.

---

## Troubleshooting

### "command not found: claude"
Make sure npm global bin is in your PATH:
```bash
export PATH="$PATH:$(npm config get prefix)/bin"
```

### Authentication issues
Clear cached credentials and re-authenticate:
```bash
claude --reset-auth
```

### Need help at the event?
Join the beginner breakout group — we'll get you set up together.

---

## Official Documentation

- [Getting Started](https://code.claude.com/docs/en/getting-started)
- [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Features Overview](https://code.claude.com/docs/en/features-overview)

---

*If you hit an issue not covered here, note it down and bring it to the event. Someone else probably hit it too.*

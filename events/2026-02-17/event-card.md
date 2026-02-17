# Event Card: Building the State of the Art — Claude Code Edition

## Details

| Field | Value |
|-------|-------|
| **Event** | Building the State of the Art of Claude Code |
| **Date** | Monday, February 17, 2026 |
| **Time** | 7:00 PM — 9:00 PM PT |
| **Venue** | The Commons, San Francisco (Hayes Valley) |
| **Capacity** | ~50 |
| **Hosts** | Lee Flannery, Everett Kleven |
| **RSVP** | [lu.ma/6824emxx](https://lu.ma/6824emxx) |
| **Discord** | [discord.gg/mk4KwnpD](https://discord.gg/mk4KwnpD) |
| **Repo** | [github.com/bsota/collective](https://github.com/bsota/collective) |

---

## What This Is

We're collectively building the state of the art of Claude Code. No one of us has all the answers — together we'll figure it out. This is not a workshop. It's a collective effort where every participant, from beginner to expert, contributes to what this community becomes.

---

## Agenda

| Time | What |
|------|------|
| 6:00 | **Setup** |
| 6:40 | **Doors Open** |
| 7:00 | **Welcome + Framing** |
|      | - What we're doing and why |
|      | - Recording consent |
|      | - Discord + repo QR codes |
| 7:10 | **Icebreakers** |
|      | - Name, what you do, experience level |
|      | - One technique you like or want to learn |
|      | - Techniques captured on whiteboard |
| 7:20 | **Presentation: Shared Vocabulary** |
|      | - Hooks, tools, plugins, MCP, the Claude Code ecosystem |
|      | - Survey of SOTA |
|      | - 10 min hard stop |
| 7:30 | **Word Cloud Poll** |
|      | - "What technique are you most excited to learn about?" |
|      | - "What technique do you exploit most?" |
| 7:35 | **Group Formation** |
|      | - 2-3 technique clusters + beginner install group |
|      | - Find your people |
| 7:37 | **Breakout Discussions** |
|      | - What's working well? |
|      | - What do you want to learn or improve on? |
|      | - Unstructured. Let the adults be adults. |
| 7:50 | **Reconvene + Debrief** |
|      | - Beginners first |
|      | - Each group shares wins, challenges, open questions |
|      | - Identify technique leaders for building time |
| 8:00 | **Building / Using Time** |
|      | - Technique leaders anchor groups |
|      | - Clone the repo, explore a technique |
|      | - Not about producing artifacts. Try it, see how it goes. |
| 8:30 | **Synthesis + Close** |
|      | - One takeaway per group |
|      | - What worked? What surprised you? |
|      | - Repo reminder, Discord reminder |
| 8:40 | **Open Hang** |
|      | - No hard stop. Linger, talk, network. |
| ~9:00 | **Teardown** |

---

## Resources

- [Installation Guide](../../references/installation-guide.md) — Get Claude Code running before the event
- [Glossary](../../references/glossary.md) — Shared vocabulary for the ecosystem
- [Claude Code Overview](../../references/claude-code-overview.md) — Curated documentation links

---

## Tapes: Record & Push Your Sessions

[Tapes](https://tapes.dev) records every Claude Code interaction as content-addressed Merkle DAG nodes in a local SQLite database. During the event we'll run a central tapes server — just push your sessions to it with one command.

### Install

Requires Go 1.25+ and CGO-enabled SQLite:

```bash
git clone https://github.com/everettVT/tapes.git
cd tapes
CGO_ENABLED=1 GOEXPERIMENT=jsonv2 go build -o tapes ./cli/tapes/
sudo mv tapes /usr/local/bin/tapes
```

### Record your session

```bash
tapes start claude
```

This starts Claude Code through the tapes proxy. Everything you do is recorded locally.

### Push to the collective

The server address will be on the screen at the event. One command:

```bash
tapes push http://<server-address>:6061
```

Content-addressing means duplicates are automatically skipped — push as many times as you want. Everyone's sessions merge into one pool that we can explore together:

```bash
tapes deck --sqlite combined.sqlite
tapes search --sqlite combined.sqlite "hooks"
```

---

## Recordings & Learnings

*(Added post-event)*

- Recordings: [`recordings/`](recordings/)
- Session learnings: [`sessions/`](sessions/)

---

## How to Contribute Your Learnings

After the event:

1. `git checkout -b sessions/2026-02-17/your-name`
2. Create `sessions/your-name.md` with what you learned
3. Open a PR

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for details.

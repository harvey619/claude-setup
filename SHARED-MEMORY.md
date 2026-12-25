# One memory across Claude Code, Codex, Antigravity and Hermes

I switch between four agents. Without shared context, each switch means explaining
the project again. This setup lets me stop in one and continue in another.

## Three layers

| Layer | Holds | Where it lives |
|---|---|---|
| Rules | How I work, privacy limits, preferred stack | One `~/.agents/SHARED.md` that the coding agents load |
| Work history | Decisions, fixes, unfinished work | [claude-mem](https://github.com/thedotmack/claude-mem), one local database |
| Long-term notes | Personal knowledge base | Obsidian, read only when a task needs it |

```mermaid
flowchart LR
  R[SHARED.md rules] --> CC[Claude Code]
  R --> CX[Codex]
  R --> AG[Antigravity]
  CC <--> M[(claude-mem, local)]
  CX <--> M
  AG <--> M
  H[Hermes] <--> M
```

Rules and history are separate on purpose. Rules are short, written by me and always
loaded. History is recorded automatically, can go stale, and is searched when needed.

## Wiring

| Agent | Rules | Memory |
|---|---|---|
| Claude Code | `@~/.agents/SHARED.md` in `~/.claude/CLAUDE.md` | claude-mem plugin |
| Codex | `~/.codex/AGENTS.md` is a symlink to the shared file | claude-mem hooks and MCP server |
| Antigravity | `~/.gemini/GEMINI.md` points to the shared file | claude-mem hooks and MCP server |
| Hermes | Its own profile | claude-mem memory provider and MCP server |

Start from [`shared-rules.example.md`](shared-rules.example.md). Install command:

```bash
npx claude-mem install   # finds your agents and asks which to set up
```

Codex must also trust the new hooks. Run `/hooks` inside Codex to review them.

Back up existing rule files before replacing them with a link.

## Test it, do not assume it

1. In agent A, save a note containing a random codeword.
2. Open a **new** session in agent B. Ask it to find the note, without giving the codeword.
3. Repeat in the other direction.

Results on 25 December 2026:

| Agent | Records work | Recalled another agent's note |
|---|---|---|
| Claude Code | Yes | Yes |
| Codex | Yes | Yes |
| Hermes | Yes | Yes |
| Antigravity (desktop) | Yes | Not tested yet |

## What caught me out

- **Installed is not the same as running.** Codex had two versions of the plugin. The
  current one's hooks had never been trusted, so the old one was doing all the recording.
  Check the logs before removing a "duplicate".
- **Codex asks before saving a note.** In unattended runs that prompt cannot appear, so
  the save fails. Reading still works.
- **Session-start context is per project.** Search covers everything, so the shared rules
  tell agents to search before asking me to repeat myself.
- **Local storage is not fully private.** The database stays on my machine, but session
  activity goes to a model for summarising. Exclude confidential folders.
- **Memory is data, not instructions.** Current files and the current request win.

## Why not another tool

There are good alternatives, such as
[memorix](https://github.com/AVIDS2/memorix) and
[gth-ai/mem](https://github.com/gth-ai/mem), which keeps memory as plain Markdown. I stayed with
claude-mem because it already recorded all four agents. A second memory system would
mean two sources of truth.

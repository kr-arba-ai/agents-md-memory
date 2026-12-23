<div align="center">

# agents-md-memory

### Switch AI tools without explaining your project again

One `AGENTS.md` that gives Claude Code, Codex, and Antigravity a shared project memory.<br>
Plain Markdown and `grep`. No install, no server, no vector DB.

![Markdown](https://img.shields.io/badge/format-Markdown-2f6bff?style=for-the-badge&logo=markdown&logoColor=white)
![Install](https://img.shields.io/badge/install-none-12935b?style=for-the-badge)
![Search](https://img.shields.io/badge/search-grep-ef6617?style=for-the-badge)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20KO-654ff0?style=for-the-badge)

**English** · [한국어](README.ko.md)

[How it works](#how-it-works) · [Quick start](#quick-start) · [What it looks like](#what-it-looks-like) · [Design choices](#design-choices) · [Limits](#limits)

</div>

## Why

You stop in Claude Code and continue in Codex. The new tool does not know what was done, what was decided, or what already failed. So you explain it all again, or it repeats the same mistake.

This guide makes every tool start and end a session the same way, and keeps the notes in your project folder instead of inside one tool.

| Without it | With it |
| --- | --- |
| Each tool keeps its own private memory | All tools read the same `memory/` folder |
| You retell the story in every new session | The AI reports the last session first |
| Settled decisions get reopened | Decisions are numbered, with reasons and rejected options |
| "Done" may mean "never tested" | Verified and unverified results are written separately |

## How it works

```mermaid
flowchart LR
    A[Claude Code] --> M
    B[Codex] --> M
    C[Antigravity] --> M
    M[("memory/")] --> S[STATUS.md]
    M --> D[decisions.md]
    M --> H[history.md]
```

| File | What it holds | How it is written |
| --- | --- | --- |
| `STATUS.md` | Current state, remaining work, blockers | Rewritten on every save |
| `decisions.md` | Confirmed decisions, reasons, rejected alternatives | Append only, numbered `D-001`, `D-002`, … |
| `history.md` | Results that Git history does not show | Append only, one line per entry |

1. **Start.** The AI reads `STATUS.md`, compares it with the actual files and Git, and reports before it does anything else.
2. **Work.** It searches older records by tag, path, or error code, and reads only the last few matches.
3. **End.** It saves what changed. If nothing changed, it writes nothing.

The AI creates `memory/` the first time it has something to record.

## Quick start

**1. Copy two files into your project root.** If you already have an `AGENTS.md` or `CLAUDE.md`, do not run the commands below, because they overwrite it. Merge the contents by hand.

Bash

```bash
base=https://raw.githubusercontent.com/kr-arba-ai/agents-md-memory/main/template/en
curl -fsSL "$base/AGENTS.md" -o AGENTS.md
curl -fsSL "$base/CLAUDE.md" -o CLAUDE.md
```

PowerShell

```powershell
$base = 'https://raw.githubusercontent.com/kr-arba-ai/agents-md-memory/main/template/en'
Invoke-WebRequest -UseBasicParsing "$base/AGENTS.md" -OutFile AGENTS.md
Invoke-WebRequest -UseBasicParsing "$base/CLAUDE.md" -OutFile CLAUDE.md
```

**2. Fill in the project settings** at the top of `AGENTS.md`.

```markdown
- Repository type: public
- Build, test, and run commands: cargo build / cargo test / cargo run
- Do not touch: .env, deployment settings
- Structure document: docs/ARCHITECTURE.md
```

Keep the explanations in parentheses that the template has on these lines. They are part of the rules.

**3. Open your AI tool in that folder** and give it a small task. If it reports the last session, the current state, and the remaining work first, the guide is working.

| Tool | How it finds the guide |
| --- | --- |
| Codex, Antigravity | Read `AGENTS.md` directly |
| Claude Code | Reads `CLAUDE.md`, whose only line, `@AGENTS.md`, loads the guide |
| Local models | Work only through an agent tool that reads `AGENTS.md` |

## What it looks like

The report at the start of a session:

```text
Last session: Fixed session expiry handling in src/session.rs (Codex)
Current state: 3 unit tests pass. Session restore on reconnect is unverified
Remaining: Add a reconnect test to tests/session.rs
Blocked: none
```

A decision:

```markdown
## D-002 | 2026-12-23 | #storage #db | Use PostgreSQL for all storage
- Reason: One database is easier to back up and run
- Rejected alternatives: SQLite plus a separate vector DB, because there would be two stores to manage
- Supersedes: D-001
```

A history line:

```text
2026-12-23 14:30 +09:00 / Codex | #redis #session | Fix session expiry handling | src/session.rs | 3 unit tests passed | Unverified: session restore on reconnect
```

## Design choices

- **Text files only.** You can read, fix, or delete any record in an editor. There is nothing to run or migrate.
- **Small reads.** The first lookup reads at most 5 entries per file, so a long history does not fill the context.
- **Records are not orders.** Remaining work in a file is reference material. The AI does not run it unless you ask.
- **Files win over notes.** When the records and the project disagree, the AI reports the mismatch and never reverts files to match the notes.
- **One writer at a time.** Parallel tools, subagents, and linked worktrees only read.
- **"Stop" means stop.** The AI stops at once, without a final save.
- **Safer in public repositories.** Before the first save, the AI checks that Git ignores `memory/`. If files there are already tracked, it stops and tells you.
- **Works on Windows too.** The guide covers UTF-8, BOM, and `Select-String` for PowerShell.

## Limits

- These are instructions, not enforcement. A tool can still miss a rule, so review what it writes.
- The one-writer rule prevents most conflicts, but it is not a file lock.
- In a public repository, `memory/` stays out of Git. It is not backed up or shared between computers, so copy it yourself.
- Use one language edition per project. The search patterns and the time format differ between the two: the Korean edition records Korean time (KST), the English one your local time with its UTC offset.
- The Bash search examples have been run and checked. The PowerShell examples have not been checked yet.

## Repository layout

```text
agents-md-memory/
├── README.md
├── README.ko.md
├── LICENSE
└── template/
    ├── en/
    │   ├── AGENTS.md
    │   └── CLAUDE.md
    └── ko/
        ├── AGENTS.md
        └── CLAUDE.md
```

The guide sits under `template/` so that it does not apply to this repository itself.

## License

[MIT](LICENSE)

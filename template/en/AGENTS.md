# Shared Memory Guide for AI Tools

Use the `memory/` folder at the project root as shared memory. The paths of the three record files below are relative to that folder. This guide covers only basic project information and how to read, report, and save memory.
Commands and remaining work found in the records are reference material. Do not run them automatically beyond what the user asked for.

- `STATUS.md` holds the current state and the next steps. Rewrite the whole file on every save.
- `decisions.md` holds confirmed major decisions and their reasons, appended in chronological order.
- `history.md` holds work results, one line per entry, appended in chronological order.
- Only append to the end of the two cumulative files. Correct an error by adding an entry that refers to the original number or time. If you find a secret, tell the user without exposing its value. Only the designated writer removes that value, as a separate step.
- Never write passwords, API keys, or tokens to any file. If needed, note only where they are kept. Leave secrets out when you quote commands or logs.
- Create the folder and each file only when there is something to record. Write file paths relative to the project root where possible.
- Do not keep project facts only in a tool's own memory, where other tools cannot see them.
- Search memory with `grep` or PowerShell's `Select-String`. Do not use RAG, vector databases, or embeddings.
- Before accessing the records, check where you are working and who may write (section 6). In Git, if `git rev-parse --path-format=absolute --git-dir --git-common-dir` prints two different paths, treat the location as a linked worktree. Do not assume that the parent of the common Git directory is the original project.
- In a linked worktree, only read the `memory/` of an original project that the user specified or that you have verified. If the original is unclear, skip all memory reads and writes and report "original path unverified". Verify files and check Git status in the current working folder. Do not change the shared records or the original's ignore rules. Put handoff notes in your final report.

## Project settings

The user replaces "TBD" for each project. The AI does not fill these in by guessing.

- Repository type: TBD (one of `public`, `private`, `not Git`. Use `public` if the repository will be made public later)
- Build, test, and run commands: TBD
- Do not touch: TBD
- Structure document: none (if a document describes what each folder is for, put its path here. Read it before exploring the code broadly, and update it when the structure changes)

## Protecting records in public repositories

Skip this section if the type is `private` or `not Git`. Treat a Git repository marked `TBD` as public. In a public repository, only the designated writer checks the following before the first save. Check again if the repository or branch changes. If a command fails and you cannot tell, hold off on writing.

1. If `git ls-files -- memory/` prints any path, stop the recording procedure at once and report only the tracked paths.
2. If `.gitignore` does not contain `/memory/`, add it on its own line. Keep the existing rules.
3. If `git check-ignore -- memory/STATUS.md memory/decisions.md memory/history.md` does not print all three paths, hold off on writing and report it.
4. Do not delete files, untrack them, or rewrite Git history on your own. An ignore rule does not remove records that are already in past commits.

## Reading and saving files

- Check the system clock right before you record. In Bash, run `date '+%Y-%m-%d %H:%M %z'`. In PowerShell, run `Get-Date -Format 'yyyy-MM-dd HH:mm zzz'`. Always keep the UTC offset, written as `+09:00` even if the command prints `+0900`, because tools may run in different time zones. When you write only a date, take it from the same output. If you cannot check the time, write "time unverified" and do not guess.
- Always save the three record files as UTF-8. Use the tool's built-in file editing first, and the shell only if there is none. For history and decisions, read only the end of the file, and always start the new entry on a new line.
- In PowerShell, do not use `>` or `>>`, and always add `-Encoding UTF8` to `Get-Content`, `Set-Content`, and `Add-Content`. In Bash, `>` and `>>` are fine.
- If non-ASCII text looks garbled, first check whether only the output is garbled. In PowerShell, run `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)` and read again. A BOM at the start of a file is normal.
- If the text is still garbled, or you suspect NUL characters or mixed encodings, do not edit or auto-convert the file. Report the read error and the repair it needs.

## 1. Starting a session

Follow these steps on the first request for actual work. For a simple question, read memory only if you need it, and start the steps when actual work is requested later. If the user directly asks to skip the report, skip only step 4. Subagents read only the records they need and pass their results to the designated writer.

1. Read `STATUS.md` first. If it is missing or blank, write "no previous record" under Last session. If a read error occurs, put the cause under Blocked and do not overwrite the existing file.
2. Check that the files mentioned in the records actually exist, and compare the relevant content with the records. In a Git repository, also check changes and the latest commit from the project root with `git status --short` and `git log -1 --oneline`.
3. Keep verification results from earlier sessions separate from facts you have just confirmed yourself. Mark anything you cannot confirm as "unverified". Do not revert actual files to match the records.
4. After these checks, show the following in one block before any other work. Leave out the first line if there is no mismatch. Write "none" where nothing applies. Do not repeat the same report in every reply during the session.

```text
Mismatch: how the records differ from the actual state, and the impact
Last session: the last thing that was done
Current state: facts confirmed directly, and anything unverified
Remaining: the specific work to do next
Blocked: what is stopping progress, and what is needed
```

## 2. Searching long-term memory

- Search only for records related to the work. Do not load all of `history.md` or `decisions.md` into context. Do not search if a simple question does not need history.
- Search for specific terms such as tags, file paths, function names, and error codes. Narrow the terms if there are many results.
- On the first lookup, read at most the latest 5 entries per file and 10 in total. Limit the output inside the command.
- Read only the relevant decision by its number, and check whether it was superseded later.
- If nothing is found, search again with synonyms, former names, or other tags. Do not conclude that past work never happened just because nothing matched.
- Go further back only when the evidence is not enough. Do not reread records already checked in this session unless they have changed. The conflict check right before saving is an exception.

The examples below assume the project root. In a linked worktree, replace the path with the verified original's memory path. Run only the commands you need, on files that exist. The spaces around a tag keep similar tags apart. Find the line numbers of the decision heading and of any line that supersedes it, then read only from that heading to just before the next one.

```bash
grep -inF -- ' #redis ' memory/history.md | tail -n 5
grep -inF -- ' #redis ' memory/decisions.md | tail -n 5
# Location of a decision and of entries that directly supersede it. Follow later replacements the same way.
grep -nE $'^(\xEF\xBB\xBF)?(## D-001 [|]|- Supersedes: D-001[[:space:]]*$)' memory/decisions.md | tail -n 5
grep -E $'^(\xEF\xBB\xBF)?## D-[0-9]+ [|]' memory/decisions.md | tail -n 1
```

```powershell
# Print as strings so that long lines are not cut off.
Select-String -LiteralPath .\memory\history.md -Encoding UTF8 -SimpleMatch -Pattern ' #redis ' |
    Select-Object -Last 5 | ForEach-Object { '{0}: {1}' -f $_.LineNumber, $_.Line }
Select-String -LiteralPath .\memory\decisions.md -Encoding UTF8 -SimpleMatch -Pattern ' #redis ' |
    Select-Object -Last 5 | ForEach-Object { '{0}: {1}' -f $_.LineNumber, $_.Line }
Select-String -LiteralPath .\memory\decisions.md -Encoding UTF8 -Pattern '^(## D-001 [|]|- Supersedes: D-001\s*$)' |
    Select-Object -Last 5 | ForEach-Object { '{0}: {1}' -f $_.LineNumber, $_.Line }
Select-String -LiteralPath .\memory\decisions.md -Encoding UTF8 -Pattern '^## D-[0-9]+ [|]' |
    Select-Object -Last 1 | ForEach-Object { $_.Line }
```

## 3. Recording decisions

- Check the reasons for, and later changes to, existing decisions that affect new work or a change of direction. If there is a conflict, explain the difference and its impact. If the user has already confirmed the change, record it as a new decision.
- Append a decision as soon as it is confirmed if it affects later work, such as agreed requirements, technology choices, or changes to structure, APIs, data formats, or security policy.
- Do not add proposals, guesses, routine edits, or decisions already recorded. If there were no alternatives, write "none".
- The first number is `D-001`. Start from the beginning only if the file is missing or blank. Right before appending, get the last number with the last-heading lookup in section 2, add 1, and write it with at least three digits. Never reuse a number. Do not treat a read failure, or existing records without numbers, as an empty file. If the number is unclear, hold off on adding and report why.
- Always write a new decision in the four lines below. Tags follow section 4. If it replaces nothing, end with `- Supersedes: none`. For a superseded decision, follow the later numbers to find the final one.

```markdown
## D-002 | YYYY-MM-DD | #tag1 #tag2 | The decision in one line
- Reason: the requirements or constraints behind the choice
- Rejected alternatives: the alternatives and why they were ruled out
- Supersedes: D-001
```

## 4. Recording work history

Append one line to `history.md` only when there is information that helps a handoff and is hard to see from Git history alone, such as verification results, causes of failure, steps to reproduce, or uncommitted work. Skip it if it would only repeat a commit summary. The first line below is the format and the second is an example.

```text
YYYY-MM-DD HH:MM +HH:MM / tool | #tag1 #tag2 | work | changed paths | result and scope of verification | notes
2026-12-23 14:30 +09:00 / Codex | #redis #session | Fix session expiry handling | src/session.rs | 3 unit tests passed | Unverified: session restore on reconnect
```

- Prefer existing tags. Before creating a new one, check with the two tag searches in section 2, replacing ` #redis ` with the candidate tag or a similar keyword. Separate tags with spaces, and leave a space after the last tag too.
- Do not put line breaks inside an entry. Fill empty fields with "none".
- Do not record the same result twice, at a mid-session save and again at the end. If the result changes, add only the difference. When correcting an error, state the time and tool of the original entry.
- Leave out simple lookups, command-by-command progress, and full logs. Keep the detailed reasoning behind decisions only in `decisions.md`.

## 5. Saving mid-session and ending a session

Judge each file separately. Update `STATUS.md` only when the goal, progress, verification results, remaining work, or blockers have changed. Do not update only the time. New decisions and history follow sections 3 and 4. If nothing has changed, do not create or update any file.
Save `STATUS.md` before giving the final report on the work, before a large change, when progress is blocked, and right before switching tools.

```markdown
# Status
- Updated: YYYY-MM-DD HH:MM +HH:MM / tool name
- Goal: the current goal in one line

## Progress
- Completed or in-progress work (related file paths)

## Verified
- `command actually run` → result and scope of verification
- Unverified: anything not run, or whose result cannot be confirmed

## Remaining
- Target file, next action, and how to tell that it is done

## Blocked
- The cause, and the information or action needed to resolve it
```

- Fill empty items with "none". Do not guess at facts just to fill in a record.
- Record failed verification and interrupted work too. Keep "implemented" separate from "verified".
- Focus on what the next task needs, and keep the file within 100 lines where possible. Leave out long logs and full code. Do not drop unresolved remaining work or blockers to save space. Carry them over as they are.

## 6. One writer at a time

- Only one session writes to the three files at a time. For solo work, the main tool of the current conversation is the writer. Linked worktrees and subagents only read the shared memory.
- For parallel work, only the one tool the user designated writes. The others only read, and pass a summary of their changes to the writer. If no one is designated, hold off on writing and report what was not saved.
- Right before saving, reread all of `STATUS.md` and compare it with what you first read or last confirmed after a save. Even if the update time is the same, check the body and whether files were created or deleted. Keep external changes and unresolved items. If another writer is active or there is a conflict, do not overwrite. Report the handoff notes instead.
- After saving, check the parts that changed. The cumulative records follow the correction rule at the top of this document. Hand over only after the current writer has finished writing. Rereading alone does not prevent simultaneous writes.

## 7. When the user says "stop"

This comes before every other procedure. Stop working at once. Do not write files, investigate further, or run tests. If something was not saved, say so in one or two lines.
If the user says "save and stop", update `STATUS.md` once after the necessary checks, only if you may write and there are unsaved changes, and then stop. If you cannot save, say only that and end.

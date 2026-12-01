---
name: radar
description: Use when the person asks which of their Claude Code sessions need them, are waiting, are blocked on a permission prompt or a question, or what their other sessions are doing. Lists this project's sessions from Claude Code's own session list.
---

# radar

Answer "which of my sessions need me?" from Claude Code's own list of running
sessions. It is the same as the /radar command.

## Steps

1. Run exactly this command with the Bash tool, and nothing else:

   ```bash
   claude agents --json
   ```

   Only if `claude` is not found (in the desktop app it may not be on the path),
   run `"$CLAUDE_CODE_EXECPATH" agents --json` instead: the same Claude Code that
   runs this session.

   Each session in the JSON has `name`, `cwd`, `kind` (`interactive` or
   `background`), `startedAt` (milliseconds), `sessionId`, and either `status`
   (`busy`, `idle` or `waiting`, with `waitingFor` such as "permission prompt" or
   "input needed") or, for a background session, `state`. If the command fails or
   prints something that is not JSON, say that this needs Claude Code 2.1.331 or
   later, and stop.

2. Keep the sessions whose `cwd` is this project's folder (the top of the git
   repository, or the working directory when there is none) or inside it, including
   `<project>/.claude/worktrees/<name>`. When that folder is the home folder (or
   above it), keep only sessions whose `cwd` is exactly that folder. If the person
   asked about all their sessions,
   keep every one and show each one's folder name. The session running this shows as
   `busy`: when exactly one listed session is busy, mark it "(this session)";
   otherwise mark none.

3. Answer with the waiting ones first:

   **Needs you · N**, each as **name**: waiting for *waitingFor*;
   then **Working · N**; then **Idle · N** on one line.
   Leave out empty sections. When nothing is waiting, start with **Nothing needs
   you**. A session with no `name` is "Started HH:MM" in local time. A background
   session counts as working while its `state` is running, otherwise idle with its
   state in brackets.

## Rules

- Run only that command (or its fallback). Never open, read or search another session's
  transcript or files.
- Never message, answer for, or change another session. Answering a prompt is the
  person's decision, in that session.
- Keep nothing after answering.

---
description: See which of your Claude Code sessions are waiting on you
argument-hint: "[all]"
---

Show the person which of their Claude Code sessions need them. Arguments: "$ARGUMENTS".

## 1. Get the session list

Run exactly this command with the Bash tool, and nothing else:

```bash
claude agents --json
```

Only if that fails because `claude` is not found (in the desktop app it may not be on
the path), run this instead, which is the same Claude Code that runs this session:

```bash
"$CLAUDE_CODE_EXECPATH" agents --json
```

It is Claude Code's own list of the sessions running on this computer, as JSON. Each
session has `name`, `cwd`, `kind` (`interactive` or `background`), `startedAt`
(milliseconds), `sessionId`, and either `status` (`busy`, `idle` or `waiting`, with
`waitingFor` saying what it waits on, such as "permission prompt" or "input needed")
or, for a background session, `state`.

If the command fails or prints something that is not JSON, say in one sentence that
/radar needs Claude Code 2.1.331 or later, and stop.

## 2. Keep this project's sessions

Unless the arguments say `all`, keep only sessions whose `cwd` is this session's
project folder or a folder inside it. The project folder is the top of the git
repository you are in, or the working directory when there is none. A session in
`<project>/.claude/worktrees/<name>` belongs to the project. When the project folder
is your home folder (or a folder above it), it holds many projects, not one: keep only
sessions whose `cwd` is exactly that folder. With `all`, keep every session and show
each one's folder name.

The session running this command shows as `busy`. When exactly one session in the
list is busy, mark it "(this session)"; otherwise mark none.

## 3. Answer

Lead with the answer to "does anything need me?". Use this shape, leave out empty
sections, and add nothing else:

**Needs you · 2**
- **Checkout flow fixes**: waiting for a permission prompt
- **Website redesign**: waiting for input needed

**Working · 1**
- **Data import** (this session)

**Idle · 3**
- Release notes, Hosting setup, Started 01:10

When nothing is waiting, the first line is **Nothing needs you**. Name a session by
its `name`; when it has none, by when it started ("Started 01:10", local time). Show
a background session under Working while its `state` is running, otherwise under
Idle with its state in brackets.

## Rules

- Run only the command above (or its fallback). Do not open, read or search any session's
  transcript or files.
- Do not message, answer for, or change another session. Answering a session's
  prompt is the person's decision, in that session.
- Keep nothing: the list is used for this answer only.

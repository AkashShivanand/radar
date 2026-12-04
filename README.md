<div align="center">

<img src=".claude-plugin/icon.png" width="88" alt="">

# radar

**Ask which of your Claude Code sessions are waiting on you.**

[![Claude Code 2.1.331+](https://img.shields.io/badge/Claude%20Code-2.1.331%2B-d97757)](https://code.claude.com)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)
![Keeps nothing](https://img.shields.io/badge/stores-nothing-2ea44f)

</div>

---

Run several Claude Code sessions on one project and one of them is always stopped:
at a permission prompt, at a question, waiting for you. Type `/radar` in any of them
and you get the answer straight away.

```
Needs you · 1
- Checkout flow fixes: waiting for a permission prompt

Working · 1
- Website redesign (this session)

Idle · 2
- Release notes, Hosting setup
```

It reads Claude Code's own list of the sessions running on your computer, so it sees
every session, including ones that do not have radar installed. It keeps nothing,
reads no transcript and needs no setup.

## Install

In Claude Code, type:

```
/plugin install radar --marketplace AkashShivanand/radar
```

Or from a terminal:

```bash
claude plugin install radar --marketplace AkashShivanand/radar
```

Needs Claude Code 2.1.331 or later.

## Use it: three examples

| Type | You get |
|---|---|
| `/radar` | This project's sessions: waiting on you first, then working, then idle |
| `/radar all` | Every session on this computer, with each one's folder |
| *"which of my sessions need me?"* | The same answer: the radar skill picks up questions like this |

A session counts as this project's when it runs in the project folder (the top of
its git repository) or anywhere inside it, worktrees included. Run from your home
folder, `/radar` shows only sessions opened in the home folder itself.

### First run

The first time, Claude Code asks whether it may run `claude agents --json`. Choose
the option not to be asked again, and `/radar` answers straight away from then on.
To allow it everywhere at once, add `"Bash(claude agents --json)"` to the
`permissions.allow` list in `~/.claude/settings.json`. A plugin cannot approve a
command for you; that choice stays yours.

## What it reads, runs and keeps

This is the whole list. The full [privacy policy](PRIVACY.md) says the same in more
detail.

| | |
|---|---|
| **Runs** | One command, `claude agents --json`: Claude Code's own list of running sessions. Claude Code asks your permission the first time, like any command; see [First run](#first-run). Where `claude` is not on your path (some desktop-app setups), it runs the same command through the Claude Code that runs your session (`$CLAUDE_CODE_EXECPATH`). |
| **Reads** | From that list: each session's name, folder, kind, start time, id, and status (busy, idle or waiting, with what it waits for). |
| **Sends** | The answer becomes part of this conversation, like any reply. Nothing else leaves your computer. |
| **Keeps** | Nothing. No files, no settings, no memory. |
| **Never** | Opens or searches another session's transcript or files, messages another session, or answers a prompt for you. |

## Limits

- It answers when you ask; it does not watch. For a pane that updates live, with
  task progress and a notice the moment a session starts waiting, see
  [session-radar](https://github.com/AkashShivanand/session-radar).
- It sees sessions on this computer only, not cloud sessions or sessions over SSH.
- It cannot switch you to the waiting session. Go to that session to answer it.

## If something looks wrong

| You see | Do this |
|---|---|
| "/radar needs Claude Code 2.1.331 or later" | Update Claude Code. |
| `/radar` is not in the command list | That session was open before you installed radar. Restart it, or run `/reload-plugins`. |
| A session you expected is missing | It may have ended, or it runs in a folder outside this project. Try `/radar all`. |
| It asks permission to run `claude agents --json` | Expected the first time. Allow it and choose not to be asked again; see [First run](#first-run). |

## Support

Built and looked after by [Akash Kumar](https://github.com/AkashShivanand), as time
allows. Questions and bugs: [open an issue](https://github.com/AkashShivanand/radar/issues).
Security problems: report them privately, as [SECURITY.md](SECURITY.md) explains.
[Privacy policy](PRIVACY.md).

Tested with Claude Code 2.1.331 and 2.1.332 on macOS, in real sessions.

<div align="center">
<sub>MIT licence · made by Akash Kumar</sub>
</div>

# radar privacy policy

Effective 4 December 2026. radar is a free, open-source Claude Code plugin made by
Akash Kumar. This policy covers the plugin itself.

## What radar reads

When you type `/radar`, or ask Claude which of your sessions need you, Claude runs
one command on your computer: `claude agents --json`. That is Claude Code's own list
of the sessions running on your computer. From it radar uses, for each session:

- its name (the title Claude Code gave the session),
- its folder,
- whether it is interactive or a background session,
- when it started and its id,
- its status: busy, idle or waiting, and what it is waiting for.

radar never opens, reads or searches a session's transcript, memory or files, and
never reads anything else on your computer.

## Where that goes

The answer is part of your conversation with Claude, like any other reply. Claude
Code handles that conversation under Anthropic's own terms and privacy policy
(https://www.anthropic.com/legal/privacy). radar itself sends nothing anywhere: it
has no server, makes no network request, and shares nothing with any third party.

## What radar keeps

Nothing. It writes no files, keeps no settings and builds no profile. Its data is
used for that one answer.

## Your choices

- Claude Code asks your permission before radar's command first runs. You can say no.
- Remove radar at any time with `claude plugin uninstall radar`. It leaves nothing
  behind.

## Children

radar is a tool for people who use Claude Code for work. It is not meant for
anyone under 18.

## Changes

A change to what radar reads, sends or keeps will be described here and in the
repository's history before it ships.

## Contact

Questions: open an issue at https://github.com/AkashShivanand/radar/issues.
Security concerns: see [SECURITY.md](SECURITY.md).

# Reporting a security problem

Please report a security problem privately, not in a public issue:

1. Go to https://github.com/AkashShivanand/radar/security/advisories/new
   ("Report a vulnerability").
2. Describe what you found, how to reproduce it, and what it could expose.

You'll get a reply within 7 days. Confirmed problems are fixed in a new release, and
the fix is described in the changelog.

radar is a set of instructions for Claude, written in Markdown. It ships no program,
no server and no script. The one command it asks Claude to run is
`claude agents --json`, which Claude Code asks your permission for.

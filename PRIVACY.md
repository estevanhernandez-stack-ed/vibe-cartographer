# Privacy Policy — Vibe Cartographer

**Effective:** 2026-12-15
**Plugin:** vibe-cartographer (npm: `@esthernandez/vibe-cartographer`)
**Author:** 626Labs LLC

## Summary

Vibe Cartographer collects no telemetry and runs no analytics. It sends nothing
to 626Labs unless you connect the 626 Labs dashboard yourself. Everything it
stores is in files on your local machine. Some commands use the network to do
their job, as described below.

## What the plugin reads and writes

All on your local filesystem:

- `~/.claude/profiles/builder.json` — your unified builder profile (identity,
  preferences, persona, project counts). Cross-plugin within 626Labs but never
  leaves your machine.
- `docs/*.md` in your project folder — scope, PRD, spec, checklist, reflection.
  Created by the eight-command flow.
- `docs/cart-runs/` in your project folder — the state, ledger and report of each
  `/take` run.
- `process-notes.md` in your project folder — session-by-session notes.
- `~/.claude/plugins/data/vibe-cartographer/` — append-only session logs and
  friction log used by `/evolve-cart` and `/vitals`. `/evolve-cart` can also add
  an anonymized line to `community-signals.jsonl` there, after it shows you the
  line and you agree. Local only.
- `~/.claude/CLAUDE.md` — `/coder-voice` writes a voice block here, after you say
  yes. To build it, the command reads this file, your builder profile, recent
  Claude Code session transcripts under `~/.claude/projects/`, and project
  memories.

## What the plugin transmits

The plugin has no server of its own. These commands use the network, through
tools that you already have in Claude Code:

- **Web search.** `/scope` searches for projects like yours. `/spec` searches for
  current docs on the stack you are considering. The search terms come from your
  idea and your stack.
- **GitHub.** `/take` runs `git fetch`. With no argument, it also lists your repo's
  open issues with `gh`, when `gh` is installed and the repo has a GitHub remote.
  A run can read the state of the remote, such as CI results. It pushes only after
  you say so.
- **Your project's own tools.** `/build` and `/take` run the commands your project
  needs, such as a package install or a test suite. Those reach whatever they
  normally reach.
- **626 Labs dashboard.** Only when you have connected that MCP server and the
  repo is linked to a project there. `/take` reads the project's open tasks, and
  an unattended run logs its decisions to it. This data goes to your own dashboard
  account.

Earlier versions of this page described a version check against the npm registry
in `/onboard`. That call was removed in June 2026.

## What the plugin does NOT do

- No telemetry, no usage analytics, no install counters, no first-run pings.
- No personal data collection of any kind.
- No third-party sharing, advertising, or tracking.
- No remote configuration — the plugin's behavior is fully determined by
  the SKILL files shipped in the release you installed.

## Contact

Questions or concerns: open an issue at
[github.com/estevanhernandez-stack-ed/vibe-cartographer/issues](https://github.com/estevanhernandez-stack-ed/vibe-cartographer/issues).

## Changes

If we ever change what the plugin reads, writes, or transmits, this file
will be updated and a corresponding CHANGELOG entry will reference the
change. Versioned by the same release tag as the plugin.

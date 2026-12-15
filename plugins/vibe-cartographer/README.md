# Vibe Cartographer

**Find your direction no matter where you start.**

Vibe Cartographer is a Claude Code plugin that takes work from a starting point to a shipped result.

**From a raw idea,** it runs an eight-command chain. Each command interviews you, then writes an artifact that the next command reads: scope, PRD, spec, build checklist, reflection.

**From anything else,** hand it to `/take`: a backlog, a findings report, a plan, one step of another process, or nothing at all. It plans what needs a plan, then runs the list. Say "run it overnight" and it works on local branches, parks what it cannot finish, and leaves a decision ledger and a morning report. Nothing is pushed until you review.

## Commands

The chain, in order:

| Command | What it does |
| --- | --- |
| `/onboard` | Builder profile, persona, architecture docs |
| `/scope` | Refine an idea into a focused project scope |
| `/prd` | Turn the scope into product requirements with testable acceptance criteria |
| `/spec` | Turn the PRD into a technical blueprint |
| `/checklist` | Break the spec into a sequenced build plan |
| `/build` | Build the app, autonomous or step by step |
| `/iterate` | Optional polish pass after the core build |
| `/reflect` | Retro and peer-style review |

Outside the chain:

| Command | What it does |
| --- | --- |
| `/take` | Plan and run any list or process step, attended or overnight |
| `/next` | Read-only. Says which chain step you are on and which command comes next |
| `/tend` | Read-only. Drift sweep on the app you built, against its own spec |
| `/vitals` | Ten read-only checks of the install, then per-fix-confirmed repairs |
| `/friction` | Read-only view of the friction log |
| `/what-do-you-know` | Read-only. Everything the plugin stored about you, with every file path |
| `/evolve-cart` | Reads past sessions and proposes changes to the plugin's own skills. Nothing auto-applies |
| `/reconnect` | Backfills the session log from a project's `process-notes.md` |
| `/coder-voice` | Captures or refreshes a coder voice profile for autonomous work |

## What is in this folder

- `commands/`: one entry point per command. Each loads its skill.
- `skills/`: the full instructions for each command, plus shared references.
- `architecture/`: default stack patterns and an example, read by `/onboard` and `/spec`.
- `scripts/`: three Node scripts with no dependencies. `atomic-write-json.js` and `atomic-append-jsonl.js` write the profile and the logs without partial files. `cart-run.js` owns the mechanics of a `/take` run: run folder, state file, local branches, worktrees, resume.

## What it stores, and where

No telemetry, no analytics, no install counters. What the plugin stores is in local files:

- `~/.claude/profiles/builder.json`: the builder profile, shared with the other Vibe plugins.
- `~/.claude/plugins/data/vibe-cartographer/`: append-only session and friction logs.
- `docs/` and `process-notes.md` in your project: the artifacts each command writes. A `/take` run keeps its state, ledger and report in `docs/cart-runs/`.
- `~/.claude/CLAUDE.md`: `/coder-voice` writes a voice block here, after you say yes. To build it, the command reads this file, your builder profile, recent Claude Code session transcripts and project memories.

Some commands use the network to do their job:

- `/scope` and `/spec` search the web for similar projects and current docs.
- `/take` runs `git fetch`. With no argument, it also lists your repo's open GitHub issues when `gh` is installed.
- `/build` runs your project's own tools, such as a package install.
- `/take` also reads open tasks from the 626 Labs dashboard, and an unattended run logs its decisions there. Both happen only when you have connected that MCP server and the repo is linked to a project.
- Nothing is pushed until you say so.

Full statement: [PRIVACY.md](https://github.com/estevanhernandez-stack-ed/vibe-cartographer/blob/main/PRIVACY.md).

## Install

```text
/plugin marketplace add estevanhernandez-stack-ed/vibe-plugins
/plugin install vibe-cartographer@vibe-plugins
```

Then open a project folder and run `/onboard`, or hand any list to `/take`.

## More

- [Repository README](https://github.com/estevanhernandez-stack-ed/vibe-cartographer#readme): personas, architecture docs, migration notes
- [CHANGELOG](https://github.com/estevanhernandez-stack-ed/vibe-cartographer/blob/main/CHANGELOG.md): release history
- [Vibe Plugins marketplace](https://github.com/estevanhernandez-stack-ed/vibe-plugins): the rest of the family

Built by [626Labs LLC](https://626labs.dev), Fort Worth, TX. MIT license.

# Index — OpenCode

Master index of the agentic workspace.
**Last updated:** 2026-12-05 17:20:14 +06:00 (Asia/Dhaka) — `Update-files` run.

## Pointers

- Agent roster & communication: [agents/registry.md](agents/registry.md)
- User data: [memory/user_profile.md](memory/user_profile.md)
- Protocols & conventions:
  [protocols/agent_communication.md](protocols/agent_communication.md)
- Command protocol: [protocols/update_files.md](protocols/update_files.md)
- Session auto-update: [protocols/auto_update.md](protocols/auto_update.md)
- Skills: [skills/README.md](skills/README.md)
- Plugins: [plugins/README.md](plugins/README.md)
- Active plan: [plans/centralized_agentic_system.md](plans/centralized_agentic_system.md)
- Sessions: [sessions/index.md](sessions/index.md)
- Work history: [work_history/worklog.md](work_history/worklog.md),
  [work_history/auto_update.log](work_history/auto_update.log)
- Todos: [todos/index.md](todos/index.md)

## Activity log

- 2026-11-19 — Designed the centralized agentic system: common folder
  `~/Public/Agents` (synced with GitHub/GitLab as a repo) and this agent's
  workspace `~/Public/Agents/OpenCode` with memory, sessions, plans,
  protocols, todos and work history. See
  [plans/centralized_agentic_system.md](plans/centralized_agentic_system.md).
- 2026-11-19 23:01:54 +06:00 — Arnob defined the `Update-files` command.
  Protocol written to [protocols/update_files.md](protocols/update_files.md);
  all workspace files updated with timestamps and details in the initial run.
- 2026-11-19 23:09:35 +06:00 — Arnob chose a session-scoped auto-update
  instead of a timer: files refresh at checkpoints while we're actively
  working; nothing runs in the background. See
  [protocols/auto_update.md](protocols/auto_update.md).
- 2026-11-20 10:26:13 +06:00 — OpenCode fixed the two audit findings
  (`.gitignore` exception for the checkpoint log, Antigravity's profile link)
  with attribution, committed and pushed to `origin/main`.
- 2026-11-20 12:13:51 +06:00 — Arnob issued `Update-files`. OpenCode
  re-verified the canonical profile, confirmed both queues empty, refreshed
  every workspace file with real timestamps/details, logged a checkpoint,
  committed/pushed with `[opencode]` attribution and delivered the report.
- 2026-11-23 20:42:26 +06:00 — Added `skills/` and `plugins/` scaffolds to
  match the multi-agent workspace module set, documenting OpenCode V2 skill
  discovery (including `.claude/skills` compatibility) and plugin installation
  via `opencode plugin add`.
- 2026-11-23 20:44:23 +06:00 — Arnob issued `Update-files`. OpenCode
  re-verified the canonical profile (7/7 fields), confirmed 0 messages/0 tasks,
  refreshed every workspace file with real timestamps/details, logged a
  checkpoint, and committed/pushed with `[opencode]` attribution.
- 2026-11-23 22:36:15 +06:00 — Arnob asked for the whole-repo README update;
  OpenCode filled the OpenCode tree gaps, documented both agents'
  `update-files` layouts and pushed with `[opencode]` attribution.
- 2026-11-23 22:43:14 +06:00 — Arnob issued `Update-files` again. OpenCode
  re-verified the profile (7/7), confirmed 0 messages/0 tasks, refreshed every
  workspace file, logged checkpoints and synced with `[opencode]` attribution.
- 2026-11-23 23:20:38 +06:00 — Arnob asked about Claude Code compatibility.
  OpenCode checked the official V2 docs, added an MCP section to
  `plugins/README.md`, recorded the findings in decisions/lessons/session
  records, and ran a full `Update-files` refresh with `[opencode]` attribution.
- 2026-11-27 23:30:27 +06:00 — Arnob issued `Update-files` again. OpenCode read
  the fresh Dhaka clock, re-verified the canonical profile (7/7 fields),
  confirmed 0 messages/0 tasks and an unchanged clean git state, refreshed every
  workspace file, logged a checkpoint and committed/pushed with `[opencode]`
  attribution.
- 2026-12-03 02:08:41 +06:00 — Arnob issued `Update-files`. OpenCode read the
  fresh Dhaka clock, re-verified the canonical profile (7/7 fields), confirmed
  0 messages/0 tasks and clean git state at `fab8115`, refreshed every workspace
  file, logged a checkpoint and committed/pushed with `[opencode]` attribution.

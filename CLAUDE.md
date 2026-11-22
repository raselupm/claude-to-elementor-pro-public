# Elementor Pro site build (Figma → WordPress)

Starter kit. Its files are copied into the WordPress root of each local site, and Claude Code runs from there — the working directory is the WP root. Project-specific values live ONLY in `docs/project.md`.

@docs/project.md
@docs/rules.md
@docs/process.md
@docs/gotchas.md
@docs/progress-log.md

## Session start
1. If `docs/project.md` still has `TODO` values → ask the user for them before doing anything else.
2. If MCP servers aren't connected, or Phase 1 isn't logged yet (WP-CLI not checked) → follow `docs/setup-first-time.md` (first run only; don't read it otherwise).
3. Read `docs/progress-log.md` → resume from the next unfinished phase/task.

## State
- Project state goes in `docs/progress-log.md` (travels with the folder), NOT in Claude auto-memory.
- Append an entry after every completed phase or page: date, what was built, IDs (posts, templates, media, menus, classes), decisions, open TODOs.

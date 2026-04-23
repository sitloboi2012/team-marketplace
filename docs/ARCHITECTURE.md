# Architecture

## Layout

```
marketplace/
├── .claude-plugin/marketplace.json       # lists every plugin; users add this repo via /plugin marketplace add
├── plugins/
│   └── team-core/                         # shared baseline (MCPs + skills + rules)
│       ├── .claude-plugin/plugin.json
│       ├── .mcp.json                      # four MCPs: Notion, Slack, Fathom (remote HTTP), Google (local uvx)
│       ├── CLAUDE.md                      # team operating rules — loaded whenever plugin is enabled
│       └── skills/<name>/SKILL.md         # one slash command per skill
├── docs/
│   ├── MCP-SETUP.md                       # 5-min Google OAuth walkthrough
│   ├── ROLES.md
│   └── ARCHITECTURE.md                    # this file
├── shared/                                # reusable templates referenced by skills; NOT a plugin
└── README.md
```

## Design decisions

### Why one marketplace repo, multiple plugins
The marketplace file is a manifest; each `plugins/<name>/` is independently enableable. This matches Anthropic's own `claude-plugins-official` layout and lets a teammate enable exactly the roles they need without forking or conditionally loading.

### Why `team-core` owns the MCPs
MCP setup is the highest-friction part of onboarding. Putting all four MCPs in the shared plugin means each teammate does MCP setup **once** regardless of role. Role plugins never declare MCPs.

### Why per-role overlays instead of one mega-plugin
gstack is a counterexample: 23 specialists in one bundle, all loaded together, with a custom install script. It works for a solo builder but doesn't scale to a team where different people want different subsets. Per-plugin enable/disable via `/plugin` is the native Claude Code pattern.

### Why remote HTTP for Notion/Slack/Fathom and local uvx for Google
- Notion, Slack, Fathom each run an official remote MCP with per-user OAuth. No hosting, no token management on our side.
- Google doesn't ship a first-party Workspace MCP. The options are: self-hosted (infra burden), third-party managed (privacy + cost), or local stdio via `uvx` (zero infra, ~5 min per user). We chose local stdio.

### Skill vs subagent vs slash command
Post-2026, "commands" are merged into "skills". Decision rules we follow:
- **Skill, default**: Claude can auto-invoke; user can type `/name` to invoke manually.
- **Skill with `disable-model-invocation: true`**: anything with side effects (drafts that become outbound messages, calendar events). Only the user can invoke.
- **Skill with `user-invocable: false`**: background knowledge Claude should lean on; hidden from the slash menu.
- **Skill with `context: fork`**: heavy research that would pollute main context (e.g. weekly review across all tools). Runs in a subagent, returns a summary.
- **Agent in `agents/`**: main-thread personality (role overlays will ship these). `settings.json: {"agent": "pm-mode"}` activates one.

### The outbound-confirmation rule
Every skill that creates artifacts other humans will see (emails, Slack posts, Notion pages, calendar events) is marked `disable-model-invocation: true` and drafts-only. See the CLAUDE.md "outbound rule" for the operating principle.

## Versioning

Plugins use SemVer in `plugin.json`. Bump:
- **patch** for fixes and prompt tweaks
- **minor** for new skills
- **major** for breaking changes (removed/renamed skills, changed MCP contract)

The marketplace itself doesn't carry a version — clients pull the latest commit via `/plugin marketplace update`.

## CI (to add)

- `validate-marketplace.yml` — lints `marketplace.json` against its schema
- `validate-skills.yml` — checks every `SKILL.md` has valid frontmatter

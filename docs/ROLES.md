# Roles

Everyone on the team installs **`team-core`**. On top of that, enable one or more role overlay plugins based on what you actually do day-to-day.

| Role | Install |
| --- | --- |
| Anyone | `team-core` |
| CEO | `team-core` + `role-ceo` |
| Product Manager | `team-core` + `role-pm` |
| Project / Program Manager | `team-core` + `role-pgm` |
| Wearing multiple hats (e.g. CEO+PM at early stage) | Enable all the overlays that apply |

Role plugins are **additive**. Enabling `role-ceo` adds CEO-specific skills — it doesn't disable anything from `team-core`. Disable/re-enable any plugin any time via `/plugin`.

Role plugins **depend on `team-core`** for MCP configuration and shared rules. Enable `team-core` first.

`team-core` also ships cross-cutting skills that any role benefits from: `/team-core:standup`, `/team-core:meeting-recap`, `/team-core:draft-email`, `/team-core:slack-search`, `/team-core:schedule-meeting`, `/team-core:1-3-1` (decision framework), `/team-core:task-breakdown` (generic planning), `/team-core:deep-research` (multi-source research engine). Plus vendored Anthropic skills: `internal-comms`, `mcp-builder`, `skill-creator`.

## What each role ships (v0.1 — skills only; agents come in v0.2)

### `role-ceo`

Skills: `/role-ceo:strategy-check`, `/role-ceo:office-hours`, `/role-ceo:board-update`, `/role-ceo:fundraise-update`, `/role-ceo:one-on-one-prep`, `/role-ceo:customer-call-prep`, `/role-ceo:all-hands-prep`, `/role-ceo:decision-log`, `/role-ceo:weekly-vision-review`

Operating rules: strategy over execution, 10× over 10%, classify decisions by reversibility × magnitude, focus-as-subtraction, inversion reflex, paranoid scanning, proxy-metric skepticism, decisive voice.

### `role-pm`

Skills: `/role-pm:product-lens`, `/role-pm:product-research`, `/role-pm:market-research`, `/role-pm:spec-draft`, `/role-pm:product-capability`, `/role-pm:feature-triage`, `/role-pm:interview-synthesis`, `/role-pm:roadmap-reconcile`, `/role-pm:release-notes`, `/role-pm:stakeholder-update`

Operating rules: user outcomes over features, kill work early, ship small and learn fast, spec only when a decision is actually needed, validate the why before the how, research upstream of commitment.

### `role-pgm`

Skills: `/role-pgm:project-planner`, `/role-pgm:sprint-planner`, `/role-pgm:dependency-map`, `/role-pgm:launch-readiness`, `/role-pgm:status-report`, `/role-pgm:risk-log`, `/role-pgm:standup-digest`, `/role-pgm:nudge-owner`, `/role-pgm:weekly-retro`, `/role-pgm:investigate`

Operating rules: surface risk early, owners + dates or it's a wish, unblock don't manage, reduce meetings not increase them, public nudges over DMs, no fix without root cause.

## Planned (v0.2+)

- **Role agents:** `ceo-mode`, `pm-mode`, `pgm-mode` — each role's default main-thread persona, activated via `settings.json` when the plugin is enabled.
- **Hooks:** SessionStart context-injection (calendar + top mentions), `/careful` destructive-op guardrail.
- **`meeting-pipeline` plugin:** opinionated Fathom → Notion → Slack auto-recap workflow.

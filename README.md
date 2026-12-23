# builder-team

A Claude Code plugin: three subagents run by your main session as Team Lead.

| Agent | Model | Role |
|---|---|---|
| `planner` | opus | Interviews you, writes spec + plan, stops for approval |
| `builder` | sonnet | Implements the approved plan test-first, slice by slice |
| `reviewer` | sonnet | Reviews the diff, runs tests, verifies against spec |

Each agent auto-detects the repo: `_bmad/` → BMAD workflows, `.specify/` → `/speckit-*`, otherwise `superpowers` + `mattpocock-skills` with built-in fallback steps.

## Install on one machine
```
/plugin install builder-team --marketplace dltestacct/builder-team
```

## Use in a project
Add to the project's `.claude/settings.json`:
```json
{
  "extraKnownMarketplaces": {
    "builder-team": { "source": { "source": "github", "repo": "dltestacct/builder-team" } }
  },
  "enabledPlugins": { "builder-team@builder-team": true }
}
```
Then paste `CLAUDE-snippet.md` into the project's `CLAUDE.md`. A plugin cannot edit `CLAUDE.md` for you.

Update on a machine: `/plugin marketplace update builder-team`.

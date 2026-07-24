# Triage Plugin

GitHub issue backlog triage: production-impact ranking for open quay/quay issues
using a multi-stage enrichment pipeline.

## Skills

| Skill | Purpose |
|-------|---------|
| `/triage:quay-issue-priority` | Scan all open quay/quay issues, apply staged enrichment (GraphQL inventory → preliminary scoring → deep evidence review → linked PROJQUAY enrichment), and produce an evidence-based top-five ranking by production impact |

## Prerequisites

- **`gh`** — GitHub CLI, authenticated with access to `quay/quay`
- **`jq`** — JSON processor
- **`acli`** _(optional)_ — for enriching explicitly linked PROJQUAY Jira tickets

## Configuration

The skill is read-only and requires no project-specific configuration beyond
working `gh` authentication. Optional Jira enrichment uses `acli` when available.

| Variable | Default | Purpose |
|----------|---------|---------|
| _(none)_ | — | No environment variables required |

## Installation

```bash
uvx --python 3.13 --from lola-ai lola mod add https://github.com/quay/ai-helpers.git --module-content=plugins/triage
lola install triage -a claude-code ./my-project
```

Or declare in `.lola-req`:

```text
https://github.com/quay/ai-helpers.git --module-content=plugins/triage
```

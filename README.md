# Neopod design hours tracker

Source backup of the Neopod Systems designer time tracker.

**Live tracker:** https://claude.ai/artifact/2uXPgFTxNHjoLcTm6dT9yJ (share it from its Share menu: managers as Editor, designers as Contributor).

## What's here

- `tracker.html`: the page source as published. Its saved hours, designers, projects and access rules live in the artifact's database, so opening this file directly in a browser shows the layout with no data.
- `neopod-logo.webp`: the logo embedded in the page.

## Data model

- `designers/{id}`: name, role, weekly target hours, display order
- `projects/{id}`: name, job number, client, status, pods, pod types, variants, Neopod wall types, MEP complexity (1 to 5), budgeted hours, Forma project id
- `entries/{account}`: one private record per signed-in person, holding their logged items and daily timesheet hours
- `config/formula`: difficulty weights and caps; `config/managers`: manager names

## Access rules

| Path | Read | Write |
| --- | --- | --- |
| everything (default) | anyone with access | managers (Editors) |
| `config/managers` | managers | managers |
| `entries` | managers | managers |
| `entries/{own account}` | that person | that person |

## Difficulty score (0 to 100)

Weighted average of: pods (log scale, cap 300) 20%, pod types (cap 12) 30%, variants (cap 20) 20%, Neopod wall types (cap 15) 20%, MEP complexity 10%. Tiers: under 35 Standard, 35 to 54 Moderate, 55 to 74 Complex, 75 and up Very complex. Weights and caps can be tuned in the page.

# Technology Intelligence

A personal technology intelligence system for Felipe: a Markdown knowledge base plus agent skills that a coding agent (OpenAI Codex by default) runs to produce daily briefings, weekly reports, monthly strategic reviews and a living Technology Radar.

It is deliberately **not an application yet**. Phase 1 validates the research workflow, information quality and the usefulness of the briefings before anything is automated or built. See [docs/roadmap.md](docs/roadmap.md).

## How to run it (Phase 1–2, manual)

From the repository root, start Codex and invoke a skill:

```bash
codex            # interactive; then type: $daily-briefing
# or non-interactively
codex exec "Use the daily-briefing skill for today."
```

| Skill | When | Output |
| --- | --- | --- |
| `$daily-briefing` | Every morning (08:00 Europe/Rome target) | `briefings/daily/YYYY-MM-DD.md` |
| `$weekly-report` | Sundays (18:00 target) | `briefings/weekly/YYYY-Www.md` |
| `$monthly-review` | 1st of the month | `briefings/monthly/YYYY-MM.md` |
| `$technology-evaluation` | Any time a technology needs a verdict | `knowledge/technologies/<slug>.md` |
| `$radar-update` | After an evaluation or at the weekly report | `knowledge/radar.md` |

The skills live in `.agents/skills/` (the path Codex scans) and follow the open Agent Skills format (`SKILL.md` with `name` and `description`), so Claude Code and other harnesses can run them too.

## Layout

```
AGENTS.md                 Operating instructions every agent reads first
config/                   Profile, domains and weights, scoring rubric, source registry
knowledge/                Radar, technology profiles, trends, backlogs, feedback, seen-items log
briefings/                Generated daily / weekly / monthly outputs (the historical record)
templates/                Output templates the skills fill in
.agents/skills/           Reusable agent skills (the "intelligence engine" procedures)
docs/                     Roadmap, ADRs, capability notes
.github/workflows/        Phase 3 automation (disabled until secrets are configured)
```

## Giving feedback

Edit `knowledge/feedback.md` or add a line at the end of any briefing:
`Feedback: useful | irrelevant | too basic | too advanced — <item> — <note>`.
The next run reads it and adjusts priorities.

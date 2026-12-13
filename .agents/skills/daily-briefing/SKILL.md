---
name: daily-briefing
description: Produce Felipe's Daily Technology Intelligence Briefing covering developments since the last briefing. Use when asked for the daily briefing, the morning briefing, or "what's new today".
---

# Daily briefing

Goal: a briefing readable in 10–15 minutes that maximises technical awareness, not volume.

## Steps

1. **Load context.** Read `AGENTS.md`, `config/profile.md`, `config/scoring.yaml`, `knowledge/feedback.md`, `knowledge/seen.md`, `knowledge/radar.md`.
2. **Window.** Find the newest file in `briefings/daily/`. Cover everything published after it (or the last 24 hours if none). Write the window at the top of the output.
3. **Discover.** Check every tier-1 source in `config/sources.yaml`. Use tier-3 sources only to find leads. Record any source you could not reach.
4. **Verify.** For each candidate, open the primary source. Record publication date and, if different, release date. Drop anything you cannot trace to a primary source, or mark it clearly as unverified.
5. **Deduplicate.** Merge coverage of the same development. Skip items already in `knowledge/seen.md` unless there is a meaningful update (say what changed).
6. **Classify and score.** Assign domains (`config/domains.yaml`). Score with the six weighted dimensions; keep items ≥ 5. Add confidence and a one-line justification.
7. **Select.** Up to 5 top developments, balanced against the domain weights over the week (check the last 6 briefings). Up to 3 open-source picks. One learning concept, preferably from `knowledge/learning-backlog.md` and connected to today's news.
8. **Write** `briefings/daily/YYYY-MM-DD.md` from `templates/daily-briefing.md`. Do not pad empty sections.
9. **Store.** Append reported items to `knowledge/seen.md`. If an item warrants a radar change or new entry, run the `technology-evaluation` skill or add it to the "Radar candidates" list at the end of the briefing.
10. **Alert check.** If any item scores ≥ 9.0, add a `CRITICAL:` line at the very top of the briefing (Phase 3 turns this into a GitHub issue).

## Quality bar

- Every top development has: title, category, score breakdown, dates, what happened, how it works, why it matters, impact on software engineering, relevance to Felipe, recommended action, primary links.
- Label claim types (official, verified, research, opinion, vendor claim, prediction, recommendation).
- Prefer a short honest "quiet day" over filler.

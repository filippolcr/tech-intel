# Roadmap

The system grows in five phases. Each phase starts only when the previous one has proven useful. The point is twofold: get good intelligence, and learn agent harnesses, context engineering, persistence, orchestration and architecture by building a real AI-native system step by step.

| Phase | What | Exit criteria | Status |
| --- | --- | --- | --- |
| 1. Knowledge repository | Markdown, configuration, `AGENTS.md` | Two weeks of daily briefings judged useful in `knowledge/feedback.md`; source registry tuned | **Started 2026-12-13** |
| 2. Reusable agent skills | `daily-briefing`, `technology-evaluation`, `radar-update`, `weekly-report`, `monthly-review` | Skills produce consistent output across runs and harnesses (Codex, Claude Code) | Drafted (v0.1) |
| 3. Automated pipeline | Scheduled execution (GitHub Actions + `openai/codex-action`), source aggregation (RSS/Atom fetch step) | 14 consecutive unattended runs with no fabricated or stale items | Workflow drafted, disabled |
| 4. Structured database | Items, scores, radar history in SQLite/Postgres; embeddings for semantic search | Historical queries ("how did MCP evolve?") answered from data | Not started |
| 5. Personal dashboard | Your own frontend (Vue, naturally) over the database | Replaces reading Markdown for daily use | Not started |

## Phase 1 operating loop

1. Run `$daily-briefing` each morning (manually until Phase 3).
2. Skim (10–15 min), then mark feedback in `knowledge/feedback.md`.
3. On Sunday run `$weekly-report`; it also reviews source quality and domain balance.
4. On the 1st run `$monthly-review`.

## Phase 3 notes (for later)

- `openai/codex-action@v1` needs an `OPENAI_API_KEY` repository secret. Keep `contents: read` for the Codex step and commit outputs in a separate step with `contents: write`.
- GitHub Actions cron runs in UTC and can be delayed under load; 08:00 Europe/Rome is 07:00 UTC in winter and 06:00 UTC in summer.
- Feed tier-1 sources as RSS/Atom into the run so the agent starts from fetched items rather than open-ended search; this reduces both cost and hallucination risk.
- "Critical alerts" = a run that finds an item scoring ≥ 9 opens a GitHub issue (GitHub notifies you). No true real-time monitoring.

# Capabilities and limits (as of 2026-12-13)

| Capability | Status | Notes / alternative |
| --- | --- | --- |
| Web research with primary-source verification | Available | Codex (web search) or Claude; every run fetches sources itself |
| Persistent knowledge base | Available | This repository (git history = briefing history) |
| Reusable procedures | Available | Agent Skills in `.agents/skills/` |
| Scheduled daily/weekly/monthly runs | **Not yet configured** | Phase 3: GitHub Actions + `openai/codex-action` (needs `OPENAI_API_KEY`), or Claude scheduled tasks as an interim |
| Continuous monitoring | **Not available** | Runs only see what they fetch; no real-time feeds |
| Critical alerts | **Not available in real time** | Phase 3: a run that finds a score ≥ 9 opens a GitHub issue (you get GitHub's notification) |
| Source aggregation | Manual per run | Phase 3: fetch tier-1 RSS/Atom feeds before the agent step |
| Semantic search / analytics | Not available | Phase 4: database + embeddings |
| Dashboard | Not available | Phase 5 |
| Feedback loop | Available | `knowledge/feedback.md` and per-briefing feedback lines |

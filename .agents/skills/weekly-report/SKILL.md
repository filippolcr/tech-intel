---
name: weekly-report
description: Produce the Weekly Technology Intelligence Report (Sundays) with patterns, radar changes, research papers, one deep-dive and one 1-3 hour proof of concept. Use when asked for the weekly report or weekly review.
---

# Weekly report

## Steps

1. Read the week's daily briefings in `briefings/daily/`, `knowledge/radar.md`, `knowledge/trends.md`, `knowledge/feedback.md`.
2. Fill gaps: check tier-2 sources in `config/sources.yaml` for the week, plus arXiv / Hugging Face Papers for notable papers.
3. Write `briefings/weekly/YYYY-Www.md` from `templates/weekly-report.md` with:
   - most significant developments; emerging patterns across announcements;
   - frontend architecture trends; evolution of AI and agentic engineering;
   - radar: new entries, moved entries (run `radar-update`), gaining or losing momentum;
   - important research papers; architectural comparisons; implications for engineering teams;
   - strategically important items with little media attention;
   - one in-depth technical topic;
   - one proof of concept (1–3 h): objective, hypothesis, stack, approach, evaluation criteria, expected learning. Add it to `knowledge/experiments.md`.
4. **System review:** source quality (update `quality:` notes in `config/sources.yaml`), repeated content, missed developments, domain balance vs `config/domains.yaml`, depth, usefulness of past experiments. Propose concrete adjustments.
5. Update `knowledge/trends.md`.

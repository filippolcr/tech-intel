---
name: technology-evaluation
description: Evaluate one technology, practice or tool in depth and write or update its profile in knowledge/technologies. Use when asked to evaluate, assess, compare or decide on adopting a technology.
---

# Technology evaluation

## Steps

1. Read `config/profile.md`, `config/scoring.yaml` and any existing `knowledge/technologies/<slug>.md`.
2. Gather evidence from primary sources: official docs, release notes, specs, changelogs, papers, repositories (release cadence, open issues, maintainers), and at least one independent production report if one exists. Record each source with its date.
3. Identify 2–4 alternatives and compare on the dimensions that matter for Felipe's context (large established Vue/Django apps, Webpack today, Docker/Nomad deploys, Cloudflare edge).
4. Score with the six weighted dimensions. Assess maturity, source credibility and evidence quality separately. Give a confidence level.
5. Propose a radar ring (Adopt / Trial / Assess / Hold) with a reason. Never recommend adoption only because something is new.
6. Write `knowledge/technologies/<slug>.md` from `templates/technology-profile.md`. If the file exists, update it and append to its "Evaluation history".
7. Call the `radar-update` skill if the proposed ring differs from `knowledge/radar.md`.

## Explaining unfamiliar concepts

Principle → how it works technically → practical example → advantages and limitations → alternatives → when to use and when not to.

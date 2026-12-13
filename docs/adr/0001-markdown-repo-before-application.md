# ADR 0001: Start as a Markdown knowledge repository with agent skills, not an application

- **Status:** Accepted
- **Date:** 2026-12-13
- **Decider:** Felipe

## Context

The goal is a personal technology intelligence system that produces daily, weekly and monthly analysis and maintains a Technology Radar. The usefulness of the briefings, the right sources and the right depth are unknown. Building an application first would fix a data model and UI before the workflow is validated.

## Decision

Start with a private GitHub repository of Markdown, YAML configuration, `AGENTS.md` and Agent Skills (`.agents/skills/*/SKILL.md`). OpenAI Codex is the default engine; skills stay harness-neutral so Claude Code can run them too. Evolve through the phases in `docs/roadmap.md`.

## Consequences

- Positive: zero infrastructure; full history in git; every output is diffable and reviewable; skills are portable; the system itself becomes a learning project in harness and context engineering.
- Negative: no semantic search or analytics until Phase 4; runs are manual until Phase 3; deduplication relies on a flat `knowledge/seen.md` log.
- Revisit when: `knowledge/seen.md` exceeds roughly 1,000 entries, or historical questions become frequent.

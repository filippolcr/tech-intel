# Experiment backlog

Each experiment is 1–3 hours and tests one hypothesis tied to a radar entry. Status: proposed · running · done · dropped. Record results and the radar effect.

| # | Experiment | Hypothesis | Stack | Success criteria | Radar entry | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Port one small Vue app from Webpack to Vite 8 | Most config maps directly; custom loaders are the only real blockers | Vue 3, Vite 8.4 | Dev start, prod build time, bundle size compared; blocker list | Vite 8 + Rolldown | proposed |
| 2 | Read-only MCP server over Sentry issues | A stateless 2026-07-28 server takes < 2 h with the TS SDK | MCP TS SDK, Sentry API | Agent lists and summarises last 24 h of errors for one project | MCP | proposed |
| 3 | Vapor Mode benchmark on a heavy table | Vapor cuts update time noticeably for large lists | Vue 3.6 RC, DevTools Performance | Before/after timings for 1,000-row updates; API gaps | Vue Vapor | proposed |
| 4 | Type-check a real repo with TypeScript 7 | CI type-check drops several-fold without breaking vue-tsc | TS 7, vue-tsc | Wall-clock comparison; incompatibility list | TypeScript 7 | proposed |
| 5 | Spec-first feature with a coding agent | A written spec reduces review rework | OpenSpec or Markdown spec, Codex | Review comments and rework vs a similar past feature | Spec-driven development | proposed |
| 6 | Local vs frontier model on PR summaries | A small local model is good enough | Qwen4-35B-A3B or Muse Glimmer 1.5 (added 2026-12-21) via llama.cpp, Promptfoo | Pass rate on 20 graded PRs, cost, latency | Small open-weight models, LLM evals | proposed |
| 7 | Claim-versus-source checker for one daily briefing (weekly 2026-W51) | A decision model agrees with hand labels on ≥85% of 30 claim/source pairs, <300 ms each, <$0.05 total | Clef 2 on Workers AI or Gemini Decision 2; script; Promptfoo or CSV | Agreement rate, recall on 5 altered claims, latency, cost | Decision models for agent control flow, LLM evals | proposed |
| 8 | Image and host vulnerability inventory (weekly 2026-W52) | OSV-Scanner/Grype on 5 images plus a host script flags at least 3 of this month's items automatically | Syft + Grype or OSV-Scanner; shell script; Nomad job specs | Items found vs manual list, false positives, setup time, CI-ability | Agent sandboxing (infra hygiene), layered verification | proposed |

## Results

(none yet)

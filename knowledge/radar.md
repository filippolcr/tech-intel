# Personal Technology Radar

Edition 1 · 2026-12-13 · 27 entries (updated 2026-12-27). All entries: first discovered 2026-12-13, last evaluated 2026-12-13, previous ring "new".
Rings: **Adopt** proven value in the right production context · **Trial** worth a controlled pilot · **Assess** investigate, evidence still thin · **Hold** avoid for new work or unsuitable now.

## Adopt

| Technology | Category | Maturity | Why it matters to Felipe | Action | Evidence | Profile |
| --- | --- | --- | --- | --- | --- | --- |
| Vite 8 with Rolldown | Frontend build | Stable since Mar 2026; 8.4 on 2026-11-26 | Realistic exit path from Webpack for Vue apps; Rolldown 1.0 is semver-stable | Default for new Vue work; plan Webpack migration per app | State of JS 2026: Vite most used, Rolldown top satisfaction; [Rolldown 1.0](https://voidzero.dev/posts/announcing-rolldown-1-0), [Vite 8.4](https://vite.dev/blog/announcing-vite8-4) | [vite-rolldown](technologies/vite-rolldown.md) |
| Playwright 1.66 | Frontend testing | Mature | In the stack; rule-based retries, per-project web servers | Upgrade; check `waitForFunction()` and cookie-path breaking changes | [Release notes](https://playwright.dev/docs/release-notes) | — |
| MCP, spec 2026-07-28 | Agentic | Stable spec, 4 official SDKs (Rust beta) | Standard way to expose Sentry, GitHub, docs to agents | Build new servers on the stateless spec | [Changelog](https://modelcontextprotocol.io/specification/latest/changelog) | [mcp](technologies/mcp.md) |
| Agent sandboxing | Agentic | Adopt in Thoughtworks Radar Vol. 35 | Precondition for agents running commands on team repos | Require sandboxed execution for team agent workflows; use microVMs or gVisor, not plain containers, for untrusted code (Dirty Wrap, 2026-12-27) | [Radar Vol. 35](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/11/tr_technology_radar_vol_35_en.pdf) | — |
| Progressive context disclosure (agent skills) | Agentic | Adopt in Radar Vol. 35 | Keeps agent context small; maps to team conventions | Package conventions as on-demand skills, not one giant instruction file | Radar Vol. 35 | — |
| Mutation testing | Testing | Adopt in Radar Vol. 35 | Measures whether AI-written tests catch bugs | Run on one critical module | Radar Vol. 35 | — |
| Authorization in the data-access layer (not edge or middleware) | Architecture / security | Established practice; restated by Next.js Dec 2026 security release | Nginx/Cloudflare rules in front of Django are not an auth boundary; parsing mismatches become bypasses | Keep authorization in DRF permissions / a data-access layer; edge rules only for coarse filtering. Added 2026-12-20 | [Next.js Dec 2026 security release](https://nextjs.org/blog/december-2026-security-release) | — |

## Trial

| Technology | Category | Maturity | Why it matters to Felipe | Action | Evidence | Profile |
| --- | --- | --- | --- | --- | --- | --- |
| TypeScript 7 (native Go compiler) | Language tooling | Stable since 2026-07-08 | Faster CI type-checks; compiler-API consumers (vue-tsc) must be verified | Pilot on one repo; benchmark and check Vue tooling | [TS 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) | — |
| Spec-driven development (OpenSpec) | Agentic | Trial in Radar Vol. 35 | Reviewable intent before agent code | Pilot on one feature | Radar Vol. 35 | — |
| Subagents for context management | Agentic | Trial in Radar Vol. 35 | Keeps long sessions accurate | Use for research/review subtasks | Radar Vol. 35 | — |
| Small open-weight models (e.g. Qwen4-35B-A3B) | AI | Released 2026-12-04, Apache 2.0 | Private local inference for internal tooling | Compare with a frontier model on one task | [Raschka](https://sebastianraschka.com/blog/2026/good-morning-qwen4.html) | [small-open-weight-models](technologies/small-open-weight-models.md) |
| LLM evals (e.g. Promptfoo) | AI engineering | Trial in Radar Vol. 35 | AI features need regression tests | Add an eval suite before any AI feature ships | Radar Vol. 35 | — |
| Unattended overnight agentic builds | Agentic | Trial in Radar Vol. 35 | Moves the bottleneck to review capacity | Try on dependency upgrades with mandatory review | Radar Vol. 35 | — |
| Temporal API | Web platform | In all major browsers since Safari 27.3 (Dec 2026); TC39 Stage 4 Mar 2026 | Replaces `Date` and date libraries; fewer timezone bugs | Introduce behind a shared date utility with a polyfill for older targets. Added 2026-12-20 | [Safari 27.3](https://webkit.org/blog/18661/webkit-features-for-safari-27-3/), [JS Weekly #815](https://javascriptweekly.com/issues/815) | — |

## Assess

| Technology | Category | Maturity | Why it matters to Felipe | Action | Evidence | Profile |
| --- | --- | --- | --- | --- | --- | --- |
| Vue 3.6 Vapor Mode | Frontend framework | Release candidate (rc.19 seen), opt-in per component | VDOM-free rendering adoptable component by component | Benchmark one heavy component; Trial when 3.6.0 ships | [3.6.0-rc.1](https://newreleases.io/project/github/vuejs/core/release/v3.6.0-rc.1) | [vue-vapor](technologies/vue-vapor.md) |
| Nuxt 5 (Nitro v3) | Meta-framework | In development (nightly docs) | Requires Vite 8; relevant if moving to SSR | Read upgrade guide; wait for stable | [Upgrade guide](https://nuxt.com/docs/5.x/getting-started/upgrade) | — |
| WebMCP | Web platform + agents | Chrome origin trial from 149 | Web apps exposing tools to browser agents; API still changing | Prototype behind a flag only | [Blink intent](https://groups.google.com/a/chromium.org/g/Blink-dev/c/gmYffo5WOE8) | — |
| Long-running agent modes (GPT-6.3 Astra Persistent mode) | AI / agents | Launched 2026-12-11 | Multi-hour autonomous tasks change scoping and review | Try on one well-specified migration with an acceptance test | [OpenAI](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732) | — |
| Vite+ | Frontend toolchain | Beta (Aug 2026, per InfoQ; not verified in depth) | Unified lint/test/build could simplify setup | Watch for 1.0 | [InfoQ](https://infoq.com/news/2026/08/vite-plus-beta) | — |
| Agent Client Protocol (ACP) | Agentic | Assess in Radar Vol. 35 | Decouples editors from agents, reduces lock-in | Monitor adoption | Radar Vol. 35 | — |
| Decision models for agent control flow (Gemini Decision 2, Clef 2, Gavel-1, Nemotron 3.5 Decision) | AI / agentic | Multiple vendor releases 10–16 Dec 2026; claims unverified | Cheap, fast routing, guardrails and pass/fail gates for AI features | Add a decision-model judge to experiment #6 | [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/), [Gavel-1](https://grafana.com/blog/introducing-gavel-1/) | — |
| Decision logs for agent work | Agentic | Practice; first production data Dec 2026 | Agents disclose about half their decisions (OpenAI); reviewers miss them | Add a "Decisions made" section to agent PR templates; review against the diff. Added 2026-12-27 | [OpenAI oversight study](https://openai.com/index/human-oversight-of-ai-research), [FIDA-Bench](https://arxiv.org/abs/2612.21511) | — |
| Layered rate limiting and load shedding | Architecture | Practice; Cloudflare global rate limiting early access (21 Dec) | Edge global limits for abuse plus origin priority shedding fits Cloudflare + Nginx + Django | Pilot global rate limiting on one login/search endpoint; design request priority tiers. Added 2026-12-27 | [Cloudflare](https://blog.cloudflare.com/global-rate-limiting/), [Discord](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong) | — |

## Hold

| Technology | Category | Maturity | Why | Action | Evidence |
| --- | --- | --- | --- | --- | --- |
| Webpack for new projects | Frontend build | Mature, superseded for new work | Vite 8 + Rolldown cover the same ground with stable APIs | Keep only for legacy apps until migrated (personal recommendation) | Rolldown 1.0, Vite 8 |
| Deprecated MCP features (HTTP+SSE, Dynamic Client Registration, Sampling, Roots) | Agentic | Deprecated, ≥12-month window | Forced rework later | Do not use in new code | MCP changelog |
| Blanket frontier-model usage | AI engineering | Caution in Radar Vol. 35 | Cost/latency without benefit on simple tasks | Route by task | Radar Vol. 35 |
| Human-in-the-loop theater | Agentic | Caution in Radar Vol. 35 | Rubber-stamp approvals give false safety | Design reviews a person can actually perform | Radar Vol. 35 |

## Profiles to write

TypeScript 7 · WebMCP · Nuxt 5 · spec-driven development · LLM evals · agent sandboxing

## Change log

| Date | Technology | Previous | New | Reason | Evidence |
| --- | --- | --- | --- | --- | --- |
| 2026-12-13 | All 22 entries | — | initial | Edition 1 | See entries |
| 2026-12-17 | Decision models for agent control flow | — (new) | Assess | Four vendor releases in a week; becoming a standard agent-architecture component | Briefing 2026-12-17 |
| 2026-12-20 | Temporal API | — (new) | Trial | Shipped in all major browsers (Safari 27.3) | Weekly 2026-W51 |
| 2026-12-20 | Authorization in the data-access layer | — (new) | Adopt | Established practice, restated by Next.js reclassifying middleware bypasses | Weekly 2026-W51 |
| 2026-12-27 | Decision logs for agent work | — (new) | Assess | Production evidence that agents under-disclose decisions | Weekly 2026-W52 |
| 2026-12-27 | Layered rate limiting and load shedding | — (new) | Assess | Cloudflare global rate limiting plus Discord pattern | Weekly 2026-W52 |
| 2026-12-27 | Agent sandboxing | Adopt | Adopt (annotated) | Dirty Wrap: containers are not a boundary against kernel bugs | Weekly 2026-W52 |

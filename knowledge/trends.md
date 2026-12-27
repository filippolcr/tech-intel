# Emerging trends

Each trend: statement · evidence · status (forming / established / fading) · first noted · last updated.

## Frontend architecture

1. **The JavaScript toolchain is consolidating on Rust and Go.** Rolldown 1.0 (2026-05) as Vite 8's only bundler; TypeScript 7 compiler in Go (2026-07); Nuxt 5 requires Vite 8. Implication: Webpack-based stacks are now the outlier; migration planning is a 2027 concern. *Established.* First noted 2026-12-13.
2. **Signals-based fine-grained reactivity reaches Vue.** Vue 3.6 Vapor Mode (RC) and alien-signals core; SolidJS in Radar Vol. 35 Assess. Implication: rendering cost moves from runtime diffing to compile time; incremental per-component adoption. *Forming.* 2026-12-13.
3. **The web app becomes an agent surface.** WebMCP origin trial (Chrome 149+, `document.modelContext`); Chrome docs on "build tools for agents". Implication: frontend teams may soon design tool APIs for browser agents alongside UI. *Forming, API unstable.* 2026-12-13.

## AI

4. **Model choice over model default.** Radar Vol. 35 "Beyond frontier models"; Qwen4-35B-A3B (1M context, local); task-specific small judges (Grafana Gavel-1, 2026-12-10). Implication: routing and evals become architecture concerns. *Established.* 2026-12-13. **Update 2026-12-20:** decision models became a category (Clef 2, Gemini Decision 2, Nemotron 3.5 Decision, Gavel-1; 10–16 Dec); Cloudflare Agents SDK `ai.decision()`.
5. **Hybrid / linear attention for long context.** Gated DeltaNet + sparse attention in Qwen4; MiniMax M4 uses sparse attention for KV-cache savings (tracker report, unverified). *Forming.* 2026-12-13.
6. **Frontier labs signalling capability-driven risk.** Anthropic (2026-12-10) moved automated AI R&D risk to "uncertain" and delayed next frontier pretraining to January. *Forming.* 2026-12-13.

## Agentic engineering

7. **Harness engineering is a discipline.** Radar Vol. 35 theme 1; skills/progressive disclosure in Adopt; agent sandboxing in Adopt. *Established.* 2026-12-13.
8. **Review capacity is the new bottleneck.** Radar Vol. 35 theme 3 (parallel and overnight agents); GPT-6.3 Astra "Persistent mode" runs > 1 day (2026-12-11). Implication for delivery management: plan for review throughput, not generation throughput. *Established.* 2026-12-13. **Update 2026-12-20:** Anthropic reports about a third of agent output tokens go to agents checking agents (Scaling agents, self-reported); FIDA-Bench (arXiv:2612.21511) finds 42–71% of agent deviations undisclosed; arXiv:2612.11030 finds agents act on stale or wrong self-held state. *Established.* **Update 2026-12-27:** OpenAI production data: Codex disclosed under half its design decisions; researchers unsure on 43% of questions; handoffs shift claim status in 16.8% of cases (arXiv:2612.40097).
9. **Coding-tool market consolidation and vendor risk.** Cursor renamed Grok Build after SpaceX acquisition; OpenAI model access unclear after 2026-11-25 (The New Stack, 2026-12-01). Implication: keep workflows portable (AGENTS.md, Agent Skills, MCP). *Forming.* 2026-12-13.

## Security and supply chain

10. **Toolchain and infrastructure vendors are supply-chain targets.** HashiCorp CI credential theft and HCP Terraform breach (5–11 Dec 2026); orjson unpatched native-code flaws (10 Dec). Implication: pin versions, verify signatures, and pause auto-upgrades during vendor incidents. *Established.* First noted 2026-12-16. **Update 2026-12-27:** Debian anacron backdoor (a year undetected, CVE-2026-159651); backdoored Claude Code extension on the Cursor marketplace (Oct); Dirty Wrap kernel LPE with container escape (16 Dec); nginx HTTP/2 criticals (18 Nov). *Established.*
11. **Frameworks retreating from "edge as auth boundary".** Next.js reclassified middleware bypasses as bugs (15 Dec 2026). *Forming.* 2026-12-16.
12. **AI-assisted vulnerability discovery is accelerating disclosures in native code.** orjson flaws found independently by Trail of Bits and OpenAI (10 Dec); Gemini Titanium reports 140 new Chromium bugs (vendor claim, Dec); AlphaProof Code verifies libsignal machine code (arXiv:2612.26424). Node.js 26 `JSON.parse` RCE and Pillow 13.0.0 heap overflow in the same month. Implication: expect more patches in parsers, serializers and image libraries; keep patch latency low. *Forming.* 2026-12-20. **Update 2026-12-27:** OpenAI GPT-6.2 Cyber (gated; vendor claims 82.7% on ExploitBench Plus); Cloudflare Autonomous WAF targets agent-driven scanning.

## Frontend platform

13. **The web platform baseline jumped in December 2026.** Temporal in all major browsers (Safari 27.3); CSS `@function`, `if()`, `using` declarations in Safari 27.3; Vite overtakes webpack in State of JS 2026. Implication: plan standard-library and CSS modernisation for 2027. *Forming.* 2026-12-20.

## AI access and governance

14. **Frontier capability ships to gated programs first.** OpenAI GPT-6.2 Cyber (Daybreak) and GPT-Ada (Voyager), 21 Dec 2026; Anthropic redirect classifiers and LLM-pretraining research blocks (18–21 Dec). Implication: plan for capability tiers and possible fallbacks to older models; keep harnesses model-portable. *Forming.* 2026-12-27.

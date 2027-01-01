# Learning backlog

Priority order for the move toward architect and AI-engineering roles. Tick when studied; briefings build on ticked items and pick daily concepts from unticked ones. Reprioritised 2027-01-01 by the monthly review (reason in brackets).

- [ ] 1. **Agent security and isolation** (agentic, infra): prompt injection within and across agents, least-privilege tools, and sandboxing with gVisor or microVMs versus containers. [Moved up from #8: MASIF paper, arXiv:2612.37946; Dirty Wrap container escape; OpenAI EIM-1 workarounds.] Start: arXiv:2612.37946; Simon Willison's prompt-injection tag; gVisor and Firecracker docs; Nomad task driver docs.
- [ ] 2. **LLM evaluation design** (AI): golden sets, LLM-as-judge and its calibration, decision-model gates, regression evals. [Unchanged; hands-on via experiment #7.] Start: Hamel Husain (hamel.dev); Grafana Gavel-1 post; Ageval (arXiv:2612.28044).
- [ ] 3. **Context engineering and agent handoffs** (agentic): progressive disclosure, typed handoffs, decision logs, budgets and stop conditions. [Merged with the handoff and oversight research from W51–W52.] Start: Radar Vol. 35; weekly reports W51 and W52; OpenAI EIM-1 lessons.
- [ ] 4. **Fine-grained reactivity and signals** (frontend): alien-signals, Vapor, push-pull graphs. [Unchanged; Vue 3.6 still RC.] Start: Vue 3.6 release notes; alien-signals repo.
- [ ] 5. **Bundler internals** (frontend): module graph, tree-shaking, chunking, plugin hooks. [Pairs with experiment #1.] Start: Rolldown docs and 1.0 post.
- [ ] 6. **MCP internals** (agentic): stateless requests, MRTR, Client ID Metadata Documents. [Down from #3: no MCP news in December.] Start: MCP spec changelog 2026-07-28.
- [ ] 7. **Linux and network attack surface for application leads** (infra): kernel modules (kTLS), namespaces, HTTP/2 flow control, ICMP/PMTU, firewall placement. [New: December's nginx, Dirty Wrap and ConfusedTCP.] Start: daily briefings 2026-12-21, 12-24 and 12-30; RFC 9113 section 5.2.
- [ ] 8. **Rendering strategies for incremental modernisation** (architecture): islands, streaming SSR, partial hydration, resumability. Start: Nuxt 5 docs; Astro islands docs.
- [ ] 9. **Mixture-of-experts and hybrid attention** (AI): routing, active vs total params, linear attention, KV cache. Start: Raschka's LLM architecture gallery.
- [ ] 10. **Post-quantum cryptography migration basics** (infra). [OpenSSH 10.7 now prefers post-quantum hybrids.] Start: OpenSSH 10.7 release notes (2026-12-28).

## Learning history

Daily concepts covered (not yet marked as studied by Felipe):

| Date | Topic | Source | Felipe's note |
| --- | --- | --- | --- |
| 2026-12-13 | Harness engineering | Briefing 2026-12-13 | |
| 2026-12-14 | Decision models vs generative models | Briefing 2026-12-14 | |
| 2026-12-15 | Thick vs thin agent harnesses | Briefing 2026-12-15 | |
| 2026-12-16 | Authorization close to the data | Briefing 2026-12-16 | |
| 2026-12-21 | HTTP/2 flow control and reverse proxies | Briefing 2026-12-21 | |
| 2026-12-22 | Distributed rate limiting | Briefing 2026-12-22 | |
| 2026-12-23 | Reasoning effort as a cost control | Briefing 2026-12-23 | |
| 2026-12-24 | Why containers do not stop kernel bugs | Briefing 2026-12-24 | |

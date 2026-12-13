# Model Context Protocol (MCP), spec 2026-07-28

| Field | Value |
| --- | --- |
| Ring | Adopt |
| Category | Agentic engineering / integration protocol |
| Maturity | Stable revision 2026-07-28; SDKs: TypeScript, Python, Go, C# (Rust beta) |
| First discovered | 2026-12-13 |
| Last evaluated | 2026-12-13 |
| Previous ring | new |
| Score | 8.0 (rel 8 · tech 8 · arch 8 · pract 8 · innov 7 · momentum 9) |
| Confidence | High |

## Description
Open protocol for agents to call tools, read resources and use prompts exposed by servers. The 2026-07-28 revision made MCP stateless: no `initialize` handshake, no `Mcp-Session-Id`; each request carries protocol version and client capabilities in `_meta`. Servers must implement `server/discover`.

## Key changes worth understanding
- **Multi Round-Trip Requests (MRTR):** a server needing user input returns `resultType: "input_required"`; the client retries with answers. Replaces server-initiated elicitation/sampling over held-open streams.
- **Header routing:** `Mcp-Method` and `Mcp-Name` headers let gateways route and meter without parsing JSON.
- **Cacheable lists:** `ttlMs` and `cacheScope` on list/read results; deterministic tool order helps LLM prompt caching.
- **Auth hardening:** RFC 9207 issuer validation; credentials bound to their issuer; Dynamic Client Registration deprecated in favour of Client ID Metadata Documents.
- **Tasks** moved to an extension (`io.modelcontextprotocol/tasks`), poll-based.
- **Deprecated:** Roots, Sampling, Logging; HTTP+SSE transport.

## Benefits
Stateless servers scale behind ordinary load balancers and fit edge runtimes (Cloudflare Workers); one integration serves many agent clients.

## Limitations
Breaking for older servers; SSE resumability removed (dropped stream = re-issue request); auth remains the hardest part.

## Alternatives
Provider-specific function calling; OpenAPI tool descriptions; Agent Client Protocol (editor↔agent, complementary rather than competing); WebMCP (in-page tools for browser agents).

## Adoption risks
Prompt injection through tool outputs; over-broad tool permissions; tool sprawl inflating context (see "agent instruction bloat", Radar Vol. 35 Caution).

## Migration complexity
Low for new servers; medium for servers on 2025-11-25.

## Relevance to Felipe's context
High: Sentry, GitHub, internal docs and design-system docs are natural MCP servers for team agent workflows.

## Recommended action
Adopt for new internal tool servers; experiment #2 (read-only Sentry server).

## Evidence and references
- https://modelcontextprotocol.io/specification/latest/changelog
- https://blog.modelcontextprotocol.io/posts/2026-07-28/

## Evaluation history
- 2026-12-13: initial evaluation → Adopt.

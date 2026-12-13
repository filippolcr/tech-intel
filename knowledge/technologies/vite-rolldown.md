# Vite 8 with Rolldown

| Field | Value |
| --- | --- |
| Ring | Adopt |
| Category | Frontend build tooling |
| Maturity | Stable (Vite 8 since March 2026; Rolldown 1.0 on 2026-05-07; Vite 8.4 on 2026-11-26) |
| First discovered | 2026-12-13 |
| Last evaluated | 2026-12-13 |
| Previous ring | new |
| Score | 8.2 (rel 9 · tech 8 · arch 8 · pract 8 · innov 7 · momentum 9) |
| Confidence | High |

## Description
Vite 8 replaced its two-bundler design (esbuild in dev, Rollup in production) with Rolldown, a Rust bundler that implements the Rollup plugin API. Rolldown 1.0 follows semver for options, types and plugin hooks; experimental features are excluded.

## Benefits
- One bundler for dev and prod, removing dev/prod behaviour drift.
- VoidZero claims 10–30x faster than Rollup and on par with esbuild (**vendor claim**); cites build-time reductions of 57% (Ramp), up to 38% (Mercedes-Benz.io), 64% (Beehiiv) (**vendor-reported case studies**).
- Most Vite plugins work unchanged; hook filters skip JS overhead for non-matching modules.

## Limitations
- Bundled dev mode is experimental (SSR only in 8.4).
- No 1:1 equivalents for some Webpack loaders, `require.context` patterns, Module Federation setups.

## Alternatives
- **Rspack / Rsbuild:** Rust, Webpack-API compatible; lowest-friction step off Webpack 5.
- **Stay on Webpack 5:** stable, but slower and drifting from the Vue/Nuxt ecosystem (Nuxt 5 requires Vite 8).

## Adoption risks
Custom Webpack plugins and loaders; env-variable conventions (`process.env` vs `import.meta.env`); Django template integration of built assets (manifest handling).

## Migration complexity
Low for new apps. Medium to high for a legacy Webpack app. Incremental routes: migrate one app/micro-frontend at a time; or Webpack → Rspack first, then Vite.

## Relevance to Felipe's context
High: Vue + Webpack today; Django serves built assets; Nuxt 5 will require Vite 8.

## Recommended action
Adopt for new work. Run experiment #1 in `knowledge/experiments.md` on one legacy app.

## Evidence and references
- https://voidzero.dev/posts/announcing-rolldown-1-0 (2026-05-07)
- https://vite.dev/blog/announcing-vite8-4 (2026-11-26)
- https://nuxt.com/docs/5.x/getting-started/upgrade (nightly, read 2026-12-13)

## Evaluation history
- 2026-12-13: initial evaluation → Adopt.

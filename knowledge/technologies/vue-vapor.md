# Vue 3.6 Vapor Mode

| Field | Value |
| --- | --- |
| Ring | Assess |
| Category | Frontend framework / rendering |
| Maturity | Release candidate (rc.1 → rc.19 observed); not yet 3.6.0 stable as of 2026-12-13 |
| First discovered | 2026-12-13 |
| Last evaluated | 2026-12-13 |
| Previous ring | new |
| Score | 7.6 (rel 9 · tech 8 · arch 7 · pract 6 · innov 8 · momentum 7) |
| Confidence | Medium (stable date unknown) |

## Description
An opt-in compilation strategy: templates compile to direct DOM operations driven by fine-grained reactive effects, with no virtual DOM. Vapor and VDOM components can coexist. Vue 3.6 also refactors `@vue/reactivity` onto alien-signals for performance and memory.

## Benefits
Smaller runtime for Vapor-only apps, faster updates, lower memory; adoptable per component — ideal for incremental modernisation.

## Limitations
Subset of Vue APIs; Suspense excluded at beta; interop fixes still landing (hydration, slots, transitions).

## Alternatives
SolidJS (Assess in Radar Vol. 35), Svelte 5 runes, staying on VDOM Vue.

## Adoption risks
Component libraries may not support Vapor; RC churn.

## Migration complexity
Low per component.

## Relevance to Felipe's context
High: Vue's signals-era answer inside the current framework.

## Recommended action
Experiment #3 (benchmark a heavy table). Move to Trial when 3.6.0 is stable.

## Evidence and references
- https://newreleases.io/project/github/vuejs/core/release/v3.6.0-rc.1
- https://x.com/vuejs/status/2003469481163784611 (3.6.0-beta.1 announcement)

## Evaluation history
- 2026-12-13: initial evaluation → Assess.

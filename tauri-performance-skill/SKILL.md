---
name: tauri-performance-optimization
description: Load when the user wants to reduce memory, startup time, CPU, bundle size, IPC overhead, or backend latency in a Tauri app using Rust, React, Supabase, Hono, Vite, or related desktop-webview architecture.
metadata:
  version: 1.0.0
  domain: desktop-app-performance
  stack:
    - Tauri
    - Rust
    - React
    - Supabase
    - Hono
    - Vite
---

# Tauri Performance Optimization Skill

Use this skill to turn vague “make my Tauri app faster / lower memory” requests into a measured optimization plan and concrete code/config changes.

## Core stance

Optimize in this order:

1. Shrink frontend/webview work.
2. Reduce Rust↔webview IPC traffic and serialization.
3. Shape backend requests around screens, not tables.
4. Tune Rust release profile and dependency features.
5. Test allocators, runtime threads, SSR, or exotic changes only after profiling.

Do not present compiler flags or allocator swaps as the first fix unless profiling proves Rust allocation or CPU is the bottleneck.

## First pass diagnosis

Classify the user’s problem into one or more cost centers:

| Cost center | Common symptoms | First things to inspect |
|---|---|---|
| Webview / React | high idle memory, slow startup, laggy route changes | bundle size, eager routes, DOM size, effects, CSS-in-JS, images, fonts |
| IPC | freezes during Rust calls, large command payloads, repeated invokes | payload size, JSON copies, event misuse, streaming vs commands |
| Rust core | CPU spikes, slow native processing, memory not returned | flamegraphs, heap profiles, clone patterns, feature bloat |
| Backend | slow panels, many fetches, large JSON, Supabase latency | selected columns, row limits, indexes, Hono aggregation, realtime use |
| Packaging | huge installers, platform-specific slow behavior | WebView2 strategy, Linux WebKitGTK assumptions, resources vs frontendDist |

## Workflow

1. Ask for or infer the target platform, app size, and symptom: cold start, idle memory, route latency, IPC latency, backend latency, binary/installer size, or CPU.
2. If the user has no measurements, define a baseline before recommending invasive changes.
3. Start with high-leverage checks:
   - number of windows/webviews,
   - frontend bundle/chunk graph,
   - IPC payload shape,
   - Supabase query shape,
   - release profile,
   - dependency feature bloat.
4. Give a prioritized checklist with expected impact and risk.
5. Provide config/code patches only for the next 3–5 highest-confidence changes.
6. End with a verification loop: metric, tool, pass/fail target.

## Defaults to recommend

### Tauri

- Prefer one primary window/webview; create secondary windows on demand.
- Use `visible: false` for clean startup only if the app explicitly shows the window after the minimal shell is ready.
- Use `create: false` for heavy secondary windows.
- Keep `withGlobalTauri: false`.
- Use strict capabilities and CSP.
- Put heavy non-frontend assets in `bundle.resources`, not the JS/CSS asset graph.
- Use commands for small control messages, channels for streams, raw bytes for binary.

### Rust

Recommend this as the baseline shipping profile unless the user has conflicting constraints:

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = "symbols"
panic = "abort"
incremental = false
```

Then inspect feature bloat before low-level tuning:

```bash
cargo tree -e features
cargo tree --duplicates
```

Prefer ownership and data-shape fixes before allocator swaps:
- avoid accidental clones,
- use borrowed data where possible,
- reserve known capacities,
- consider `Cow`, `Bytes`, `SmallVec`, `Rc` vs `Arc` only when the shape fits.

### React / Vite

- Route-split and widget-split anything not needed at startup.
- Remove unnecessary Effects before adding memoization.
- Use `lazy`, `Suspense`, `startTransition`, and `useDeferredValue` for non-urgent UI.
- Keep assets out of JS/CSS unless truly tiny.
- Prefer extracted/static CSS for hot startup paths unless measured otherwise.

Suggested Vite baseline:

```ts
export default defineConfig({
  build: {
    cssCodeSplit: true,
    assetsInlineLimit: 0,
    sourcemap: false,
    reportCompressedSize: false
  }
})
```

### Supabase + Hono

- Build screen-shaped Hono endpoints instead of chatty client fetches.
- Select only needed columns.
- Limit result sets.
- Add indexes matching filters/order/RLS predicates.
- Use `EXPLAIN`, `pg_stat_statements`, and index advisor before guessing.
- Use Realtime only for views that truly need live updates.
- Prefer pooled/stateless backend DB access for high fan-out request handlers.

## Gotchas

- Do not say “Tauri is low memory” as a complete answer. The webview can still dominate memory.
- Do not optimize Rust first when the problem is React bundle, DOM, images, or duplicated webviews.
- Do not send large arrays/blobs through normal command JSON unless unavoidable.
- Do not use events for high-throughput or low-latency streaming.
- Do not enable multiple windows just to model panels or modals.
- Do not recommend SSR as a default Tauri fix; local assets reduce the usual web-network benefit, while hydration can add CPU work.
- Do not recommend custom allocators without a baseline and a realistic benchmark.
- Do not leave Supabase queries as `select("*")` in performance-critical paths.
- Do not keep persistent Realtime subscriptions for ordinary CRUD screens.
- Do not weaken CSP/capabilities for convenience while “optimizing.”

## When to read extra files

- Read `references/audit-checklist.md` when producing a full audit.
- Read `references/measurement-plan.md` when the user has no baseline metrics.
- Read `references/supabase-hono.md` for backend-specific recommendations.
- Use `assets/report-template.md` when the user wants a polished optimization report.

# Tauri Performance Audit Checklist

## Baseline metrics

Capture:

- cold start to first paint,
- cold start to usable interaction,
- idle RSS after 60 seconds,
- memory after opening each major route/panel,
- route switch latency,
- IPC call count and payload size per route,
- backend requests per route,
- p95 backend latency,
- frontend bundle size and largest chunks,
- number of windows/webviews,
- active Realtime subscriptions.

## High-impact checks

### Webview / React

- Are all non-startup routes lazy-loaded?
- Are heavy modals/settings/search panels eagerly mounted?
- Are large lists virtualized?
- Are unnecessary Effects deriving state from state?
- Are images/fonts decoded or loaded before needed?
- Is CSS generated at runtime on the hot path?
- Is `assetsInlineLimit` causing large images/fonts to live inside JS/CSS?

### Tauri / IPC

- How many webviews exist at startup?
- Are secondary windows configured with `create: false`?
- Are command payloads small and typed?
- Are streams using channels rather than repeated invokes/events?
- Are binary payloads avoiding JSON/base64 where possible?
- Are capabilities scoped per window/webview?

### Rust

- Is the release profile optimized?
- Are default features pulling unnecessary transitive dependencies?
- Are there repeated clones of large strings, vectors, JSON values, or byte buffers?
- Are CPU-heavy tasks blocking user-triggered paths?
- Is the async runtime oversized for the workload?

### Supabase / Hono

- Does each screen use one or a few screen-shaped endpoints?
- Are queries selecting only required fields?
- Are result sets bounded?
- Are filter/order/RLS columns indexed?
- Is Realtime limited to genuinely live data?
- Are slow queries inspected with query plans rather than guessed at?

## Prioritization rubric

Rank each issue by:

- user-visible impact,
- confidence,
- risk,
- implementation effort,
- measurability.

Prefer high-confidence, low-risk fixes that reduce work across boundaries.

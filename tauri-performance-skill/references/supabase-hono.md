# Supabase + Hono Performance Notes

## Preferred backend shape

Use Hono as a screen-shaped aggregation layer when the renderer otherwise makes many small requests.

Bad pattern:

- React route mounts.
- Component A fetches table 1.
- Component B fetches table 2.
- Component C fetches table 3.
- Each query returns unused columns.
- Each response is parsed and reconciled separately.

Better pattern:

- React route asks `/dashboard`.
- Hono fetches only needed data.
- Supabase queries project exact columns and bounded rows.
- Hono returns one compact payload shaped for the screen.

## Query rules

- Never use `select("*")` in hot paths.
- Always cap list queries.
- Index columns used in filters, joins, ordering, and RLS predicates.
- Inspect slow queries with `EXPLAIN` and Supabase performance tools.
- Avoid long-lived Realtime subscriptions unless the screen truly needs live updates.

## Hono response rule

Return stable, compact DTOs:

```ts
return c.json({
  items: rows.map((r) => ({
    id: r.id,
    title: r.title,
    updatedAt: r.updated_at
  }))
})
```

Do not leak raw database rows if the UI only needs a small projection.

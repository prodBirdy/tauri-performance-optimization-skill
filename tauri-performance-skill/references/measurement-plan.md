# Measurement Plan

Use this when the user has no reliable baseline.

## Minimum viable baseline

Create a table with:

| Metric | Tool | Before | After | Target |
|---|---|---:|---:|---:|
| Cold start to first interaction | app log + performance marks | | | |
| Idle RSS after 60s | OS process monitor | | | |
| Main window count / webview count | app instrumentation | | | |
| Largest JS chunk | bundler analyzer | | | |
| IPC calls on dashboard load | wrapper around invoke/channel | | | |
| Total backend payload on dashboard load | network logs | | | |
| p95 dashboard API latency | Hono logs / tracing | | | |

## Instrumentation guidance

- Add frontend performance marks around app boot, route load, and main interactions.
- Wrap Tauri `invoke` calls to log command name, payload size estimate, duration, and error.
- Log Hono route duration, Supabase query duration, row count, and response byte size.
- Track active windows/webviews and active Realtime subscriptions.
- Compare release builds, not dev builds, before making final decisions.

## Stop rule

Stop optimizing when the measured bottleneck moves elsewhere or the change no longer improves the target metric under realistic workload.

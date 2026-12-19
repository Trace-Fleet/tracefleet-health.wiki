# TraceFleet Health

**TraceFleet Health** watches the AI providers a multi-agent fleet depends on (Grok, Claude, Codex, Gemini), reads their OpenTelemetry traces locally, keeps a rolling baseline per provider and model, and groups degraded runs into actionable incidents. It is a standalone Omarchy desktop app and panel plugin, and a sibling of [Trace-Fleet/tracefleet](https://github.com/Trace-Fleet/tracefleet).

## Architecture

- **Collector (`tracefleet-health-collector.service`):** Local systemd user service listening on `127.0.0.1:4318` (with fanout on `:4320`), recording spans, token usage, latency, and errors locally.
- **Omarchy Bar Plugin (`tracefleet.health`):** Lightweight status dot and provider popup in the Omarchy bar with one-click provider switching (`Switch` writes the shared preferred-provider file).
- **Fleet Health Window (`~/.local/bin/fleet-health`):** Standalone Qt6/QML desktop app styled strictly within Omarchy palette and WCAG AA (>= 4.5:1) contrast guardrails across all 24 official Omarchy themes plus Matte Black.

## Window Tabs

- **Board:** Live provider health overview, incidents, and status indicators.
- **Usage:** Per-provider cost, token, and plan-limit tracking with shared tabular column widths across provider summary rows. Bars on the Usage chart are clickable:
  - A bar covering **1 session** jumps straight to that session's timeline on the **Sessions** tab.
  - A bar covering **multiple sessions** opens a compact Omarchy-styled session picker popover sorted by the active metric (cost or tokens), with full keyboard navigation (`Left`/`Right`, `Up`/`Down`, `Enter`/`Space`, `Esc`).
  - Empty bars remain non-clickable.
- **Sessions:** Per-session call list and waterfall timeline with fixed-width tabular columns for status, duration, calls, and timestamps.
- **Fleet:** Stable provider ordering (`Claude`, `Grok`, `Codex`, `Gemini`, then any others by id) with equal-width 6-column metric grids across time windows.
- **Replay:** Fleet-incident scrubber and replay view.
- **Layout:** All five tabs share `PageScrollView` with reserved vertical/horizontal scrollbar gutters and a consistent 24 px page frame.

## Documentation & Links

- [Repository README](https://github.com/Trace-Fleet/tracefleet-health/blob/main/README.md)
- [Docs Index (`docs/README.md`)](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/README.md)
- [Getting Started](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/getting-started.md)
- [Reading the Panel](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/reading-the-panel.md)
- [Fleet Map & Replay](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/fleet-map.md)
- [FAQ](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/faq.md)
- [Troubleshooting](https://github.com/Trace-Fleet/tracefleet-health/blob/main/docs/troubleshooting.md)
- [CHANGELOG](https://github.com/Trace-Fleet/tracefleet-health/blob/main/CHANGELOG.md)
- [Trace-Fleet Project Board](https://github.com/orgs/Trace-Fleet/projects/1)
- [Latest Update Announcement (Discussion #60)](https://github.com/Trace-Fleet/tracefleet-health/discussions/60)

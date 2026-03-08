# Phase 03 – Theme and polish

**Milestone:** 02-mvp  
**Scope:** Dark/light theme with system detection and manual toggle, persisted in localStorage; responsive and UX polish.

## Goals

- Theme follows [theme-rules](../../planning/milestones/00-initial-milestones/theme-rules.md): light and dark palettes applied via Tailwind and optional CSS variables.
- On first load: if no saved preference, use `prefers-color-scheme`; otherwise use saved choice (light / dark / system). Apply `dark` class to root when in dark mode.
- Theme toggle in drawer: Light / Dark / System; selection saved to localStorage and applied immediately.
- Responsive behavior verified: desktop (controls + sidebar drawer), mobile portrait (bottom controls + slide drawer), mobile landscape (side controls). Touch targets and spacing per ui-rules.
- Any remaining UX polish: loading states for camera/pose/db, clear permission messaging, button states.

## Deliverables

- Theme provider or hook: read/write preference, apply class, listen for system change when "system" is selected.
- Theme toggle UI in drawer; persistence in localStorage.
- Responsive and a11y tweaks as needed; loading and error states where appropriate.
- Root README updated if needed; progress doc for this phase.

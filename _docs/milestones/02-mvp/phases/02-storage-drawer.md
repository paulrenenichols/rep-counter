# Phase 02 – Storage and drawer

**Milestone:** 02-mvp  
**Scope:** Add sql.js for persistent storage, save sessions on stop, and implement the drawer with Log, Stats, and Charts tabs.

## Goals

- sql.js initializes; schema includes sessions (e.g. id, date, exercise, reps, duration_seconds, created_at). DB persisted so data survives refresh (follow sql.js persistence pattern).
- On session stop, current session is written to the DB.
- Drawer opens/closes (sidebar on desktop, slide-over on mobile); contains three tabs: Log, Stats, Charts.
- **Log:** List of sessions (date, exercise, reps, optional duration); newest first; scrollable.
- **Stats:** Totals, averages, weekly trends (SQL queries).
- **Charts:** Recharts line/bar—progress over time, by exercise.
- Layout responsive per [ui-rules](../../planning/milestones/00-initial-milestones/ui-rules.md).

## Deliverables

- `src/lib/db/`: init, schema, insert session, queries for log list, stats, and chart data.
- Drawer component with tab switching; Log, Stats, Charts as sub-components or views.
- Integration: on Stop, save session then (if drawer open) log/stats/charts reflect new data.
- Root README (and any app README) updated if structure changed.

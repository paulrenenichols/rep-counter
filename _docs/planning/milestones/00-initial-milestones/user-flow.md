# User flow

How users move through the rep counter app. No login or registration—everything is local.

---

## Entry

- User opens the app (e.g. from GitHub Pages or local dev).
- App loads: camera permission may be requested; theme is applied from system preference or saved `localStorage` choice.
- Main view: **video feed** (center stage), **rep counter + timer + start/stop** (visible on desktop; on mobile portrait, in a bottom area or accessible via tap).
- **Drawer** (log / stats / charts) is closed by default; open via button or swipe (left on mobile, or sidebar on desktop).

---

## Workout session

1. User selects **exercise type** (e.g. push-ups, squats) if we support multiple—or starts with a single/default.
2. User taps **Start** — camera turns on (if not already), timer starts, pose detection runs, reps counted in real time.
3. User performs reps; **counter** updates; **timer** shows elapsed time.
4. Optional: user toggles **keypoint overlay** (drawer or control strip) for debugging form.
5. User taps **Stop** — session ends; **date, exercise, reps** (and optionally duration) are saved to local DB (sql.js).
6. User can start another set/session or open the drawer to review history.

---

## Drawer: Log

- User opens drawer (button or swipe).
- **Log** tab (default or first): list of past sessions — date, exercise, reps (and optionally duration).
- Newest first (or configurable). Scroll to see more.
- Optional later: tap a row to edit/delete (out of initial scope if we keep it minimal).

---

## Drawer: Stats

- User switches to **Stats** tab in drawer.
- Summary: totals, averages, weekly trends (e.g. reps this week, by exercise).
- All computed via SQL queries on the local sql.js database.

---

## Drawer: Charts

- User switches to **Charts** tab.
- **Line/bar** charts (Recharts): progress over time, by exercise.
- Helps visualize improvement.

---

## Theme

- **Auto:** App reads `prefers-color-scheme` on first load; no saved preference yet.
- User can open drawer and use **theme toggle** (light / dark / system).
- Choice is saved in `localStorage`; next visit uses it.

---

## Flow summary

| Step | User action | App response |
|------|-------------|---------------|
| 1 | Open app | Load UI, request camera if needed, apply theme |
| 2 | Start session | Start timer, run pose detection, show rep count |
| 3 | Do reps | Update counter in real time |
| 4 | Stop session | Save session to sql.js, show in log when drawer opened |
| 5 | Open drawer | Show log / stats / charts tabs |
| 6 | Change theme | Save to localStorage, reapply |

No navigation “routes” in the traditional sense—one screen with main area + drawer. Tabs inside the drawer switch between Log, Stats, and Charts.

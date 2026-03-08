# Rep Counter & Progress Tracker

A **static, browser-only** fitness app that uses your live camera and pose detection to count exercise reps in real time, logs sessions locally, and shows stats and charts—no backend, no accounts. Hostable on GitHub Pages.

---

## What’s planned

- **Live camera + pose** — MediaPipe tracks your pose and counts reps (push-ups, squats, etc.) in real time, with an optional keypoint overlay for debugging.
- **Session UI** — Start/stop, timer, and rep counter; sessions are saved when you stop.
- **Persistent log** — sql.js (SQLite in WASM) stores every session (date, exercise, reps) so data survives refresh.
- **Drawer** — Slide-out panel (sidebar on desktop, slide on mobile) with:
  - **Log** — List of past sessions (newest first).
  - **Stats** — Totals, averages, weekly trends (SQL).
  - **Charts** — Line/bar graphs (Recharts) for progress over time and by exercise.
- **Responsive** — Desktop: controls + sidebar; mobile portrait: bottom controls + slide drawer; landscape: side controls.
- **Dark/light theme** — Follows system preference by default; manual toggle in drawer, saved in `localStorage`.
- **Deploy** — Vite build → GitHub Actions → `gh-pages` so the app is live on GitHub Pages.

**Stack:** React, Vite, TypeScript, Tailwind CSS, MediaPipe (pose), sql.js (storage), Recharts (charts). First load ~4–4.5 MB (cached after that).

---

## Planning and milestones

All planning lives in **[\_docs/](_docs/)**:

- **[\_docs/README.md](_docs/README.md)** — Index for planning, milestones, progress, explorations.
- **[\_docs/planning/milestones/00-initial-milestones/](_docs/planning/milestones/00-initial-milestones/)** — Initial plan: purpose, scope, features, tech stack, theme, risks, and links to definition docs (user flow, auth, tech-stack, ui-rules, theme-rules, project-rules).
- **[\_docs/milestones/](_docs/milestones/)** — Phased delivery:
  - **01-setup** — Scaffold (Vite + React + TS + Tailwind + layout) and Deploy (GitHub Actions → gh-pages).
  - **02-mvp** — Camera + pose + rep count; storage + drawer (Log, Stats, Charts); theme + polish.
- **[\_docs/progress/](_docs/progress/)** — Per-milestone, per-phase progress notes as we complete work.
- **[\_docs/planning/setup/](_docs/planning/setup/)** — Workflows for new-project setup, new milestones, and explorations.

Development follows the phase plans in each milestone’s `phase-plans/` folder (branch → implement → README + progress doc → commit/push after approval).

---

## Running the project (once built)

*App code is not scaffolded yet; this repo currently contains planning and milestone docs.*

After **01-setup** is done:

- **Prerequisites:** Node.js and npm.
- **Install:** `npm install`
- **Dev:** `npm run dev`
- **Build:** `npm run build` → output in `dist/`
- **Deploy:** Push to the default branch; GitHub Actions will build and deploy to the `gh-pages` branch for GitHub Pages.

---

## License

Unlicensed (or add your preferred license).

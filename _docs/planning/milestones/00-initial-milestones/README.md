# 00 – Initial plan: Rep Counter & Progress Tracker

**Project:** Static web-based rep counter and progress tracker. A browser-only fitness app that uses the live camera and pose detection to count exercise reps in real time, logs them persistently, and shows stats and charts—all static, hostable on GitHub Pages.

---

## Purpose & scope

- **Purpose:** Help users count reps during workouts (push-ups, bench press, squats, etc.) via camera + pose detection, log sessions, and view progress over time—without a backend or user accounts.
- **In scope (initial plan):** Live camera + pose detection, rep counting, timer, persistent local storage, log list, stats, charts, responsive layout, dark/light theme, GitHub Pages deployment.
- **Out of scope (for now):** Server-side auth, cloud sync, multi-user, native mobile apps.

---

## Core features

- **Live camera + pose detection** — MediaPipe for pose tracking; count reps in real time.
- **Optional overlay** — Keypoints/lines for debugging (toggleable).
- **Rep counter UI** — Start/stop, timer, current rep count.
- **Persistent storage** — sql.js (SQLite in WASM): save date, exercise type, reps.
- **Slide-out drawer** (left on mobile, sidebar on desktop):
  - **Log list** — Date + exercise + reps.
  - **Stats tab** — Averages, totals, weekly trends (SQL queries).
  - **Charts tab** — Line/bar graphs via Recharts (progress over time, by exercise).
- **Responsive layout** — Desktop: controls always visible; mobile portrait: bottom drawer; mobile landscape: side controls.
- **Dark/light mode** — Auto-detect system preference, manual toggle in drawer, preference saved in `localStorage`.

---

## Goals & success criteria

- Users can start a session, get accurate rep counts from the camera, and see a timer.
- All sessions are stored locally and survive refresh; log, stats, and charts reflect the data.
- App works on modern desktop and mobile browsers; layout adapts to viewport.
- Theme matches system preference by default and can be overridden; feels clear, energetic, and focused.
- App deploys as a static site to GitHub Pages (e.g. via GitHub Actions on push).

---

## Tech stack (summary)

| Layer        | Choice        | Role |
|-------------|----------------|------|
| Framework   | React + Vite   | Fast dev, static build |
| Language    | TypeScript     | Type safety |
| Styling     | Tailwind CSS   | Responsive, dark mode |
| Pose        | MediaPipe      | Pose tracking (~2 MB) |
| Storage     | sql.js         | SQLite in WASM (~1.5 MB), queries + persistence |
| Charts      | Recharts       | Line/bar (~30 KB) |
| **Total**   | ~4–4.5 MB      | Cached after first load |

Full details, conventions, and alternatives → [tech-stack.md](tech-stack.md).

---

## Theme & design sense

**Vibe:** Clean, motivational gym feel—bright, no-nonsense, focused on clarity, energy, and progress.

- **Light mode** — Energetic, approachable: primary emerald (#10b981), accent blue (#3b82f6), light gray background (#f9fafb), dark text (#111827). “You’re here to win—let’s do this.”
- **Dark mode** — Focused, intense: softer emerald (#34d399), blue accent (#60a5fa), dark background (#111827), light text (#f3f4f6). “Late-night grind—quiet power.”

**Design:** Minimalist but bold—big buttons, generous spacing, rounded corners. Video feed is the hero; controls can fade when idle. Premium fitness tracker feel, not a toy.

Full palette and UI rules → [theme-rules.md](theme-rules.md), [ui-rules.md](ui-rules.md).

---

## Deployment

- **Build:** Vite → `npm run build` → output in `/dist`.
- **Hosting:** GitHub Pages; GitHub Actions deploys `dist` to `gh-pages` branch on push.

---

## Architecture notes

- **Static only** — No server, no API, no auth. All state and persistence in the browser (sql.js + localStorage for theme).
- **Camera + WASM** — MediaPipe and sql.js load once; subsequent visits benefit from cache (~4–4.5 MB total).
- **Single-page app** — One HTML entry; routing only if we add multiple “pages” (e.g. log vs stats vs charts as views).

---

## Risks & open questions

- **Pose accuracy** — Different lighting, angles, and exercise form may affect rep detection; may need tuning or exercise-specific logic.
- **Bundle size** — MediaPipe + sql.js are non-trivial; acceptable for target (cached after first load); monitor if adding more deps.
- **Browser support** — Camera and WASM require modern browsers; document supported environments.
- **Mobile UX** — Portrait vs landscape and drawer behavior may need iteration based on real device testing.

---

## Definition docs (this folder)

| Document | Purpose |
|----------|---------|
| [user-flow.md](user-flow.md) | User journey: starting a session, counting reps, opening drawer, viewing log/stats/charts, toggling theme. |
| [auth.md](auth.md) | No server-side auth; app is local-only; optional note on future identity/sync if ever in scope. |
| [tech-stack.md](tech-stack.md) | Full stack description, conventions, limitations, and best practices. |
| [ui-rules.md](ui-rules.md) | Visual and interaction guidelines (layout, controls, drawer, responsiveness). |
| [theme-rules.md](theme-rules.md) | Colors, typography, and theme tokens (light/dark). |
| [project-rules.md](project-rules.md) | Folder structure, file naming, and code organization. |

---

## Milestones (in _docs/milestones/)

- **01-setup** — Scaffold (Vite + React + TS + Tailwind + layout) and Deploy (GitHub Actions → gh-pages).  
  Phases: [01-scaffold](../../../milestones/01-setup/phases/01-scaffold.md), [02-deploy](../../../milestones/01-setup/phases/02-deploy.md).
- **02-mvp** — Camera + pose + rep count, storage + drawer (Log, Stats, Charts), theme + polish.  
  Phases: [01-camera-pose](../../../milestones/02-mvp/phases/01-camera-pose.md), [02-storage-drawer](../../../milestones/02-mvp/phases/02-storage-drawer.md), [03-theme-polish](../../../milestones/02-mvp/phases/03-theme-polish.md).

Phase plans (branch, commit/push, README, progress doc, final approval) live in each milestone’s `phase-plans/` folder. Progress notes go in `_docs/progress/<milestone>/<phase>.md`.

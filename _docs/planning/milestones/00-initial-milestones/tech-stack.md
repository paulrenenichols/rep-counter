# Tech stack

Core technologies, their roles, conventions, and limitations. See [README.md](README.md) for summary.

---

## React + Vite

- **Role:** UI framework (React) and build tool (Vite). Fast HMR, static output for GitHub Pages.
- **Conventions:**
  - Use function components and hooks; no class components.
  - Prefer named exports for components and utilities; default export for page/route root if needed.
  - Keep components under ~500 lines; split into smaller components or hooks.
- **Limitations / pitfalls:**
  - Vite is ESM-only; ensure dependencies support ESM or use compatible wrappers.
  - For static export, avoid `import.meta.env` usage that assumes a server at runtime.
  - Set `base` in `vite.config` for GitHub Pages if the app is served from a repo path (e.g. `/rep-counter/`).

---

## TypeScript

- **Role:** Type safety, better editor support, fewer runtime bugs.
- **Conventions:**
  - Strict mode enabled. Prefer `interface` for object shapes; use `type` for unions/aliases.
  - Avoid `any`; use `unknown` and narrow when needed.
  - JSDoc/TSDoc on public functions and non-obvious params.
- **Limitations / pitfalls:**
  - MediaPipe and sql.js may need type declarations or `@types`; add minimal declarations if missing.
  - WASM and worker types can be tricky; type the public API surface only if needed.

---

## Tailwind CSS

- **Role:** Utility-first styling, responsive layout, dark mode via class strategy.
- **Conventions:**
  - Use Tailwind classes in JSX; avoid inline styles except for dynamic values (e.g. theme vars if we inject them).
  - Dark mode: use `dark:` prefix and configure `class` or `media` in `tailwind.config` (we use `class` so we can toggle via JS + localStorage).
  - Prefer design tokens (e.g. `primary`, `accent`) in config so theme-rules.md and UI stay aligned.
- **Limitations / pitfalls:**
  - Purge/content paths must include all files that contain class names (Vite + Tailwind plugin usually handles this).
  - Very long class strings can be hard to read; extract repeated patterns into components or `@apply` in a minimal CSS layer if it improves clarity.

---

## MediaPipe (Pose)

- **Role:** Pose detection from camera stream; used to derive rep count (e.g. elbow angle for push-ups).
- **Conventions:**
  - Load MediaPipe once (e.g. lazy or at app init); reuse the same instance across sessions when possible.
  - Run pose in a loop (requestAnimationFrame or equivalent); compute rep logic in a small, testable function (angles, thresholds).
  - Optional overlay: draw keypoints/skeleton on a canvas over the video; toggle via state.
- **Limitations / pitfalls:**
  - ~2 MB; first load is heavy; cache helps repeat visits.
  - Requires HTTPS or localhost for camera; document browser support (Chrome, Safari, Firefox).
  - Accuracy depends on lighting, angle, and exercise; may need per-exercise thresholds or calibration.

---

## sql.js (SQLite in WASM)

- **Role:** Persistent local storage for workout sessions (date, exercise, reps, optional duration). Enables SQL for stats and trends.
- **Conventions:**
  - Load WASM once; create DB in memory and persist to IndexedDB or a single file in memory + export/import if needed (sql.js supports persistence patterns).
  - Schema: e.g. `sessions (id, date, exercise, reps, duration_seconds, created_at)`.
  - Run queries in the same thread or offload to a worker if we hit UI jank (MVP can stay main thread).
- **Limitations / pitfalls:**
  - ~1.5 MB; total bundle with MediaPipe is ~4–4.5 MB.
  - DB is process-bound; no cross-tab sync by default.
  - Persistence: follow sql.js docs for saving/loading DB to avoid data loss on refresh.

---

## Recharts

- **Role:** Line and bar charts for progress over time and by exercise.
- **Conventions:**
  - Use responsive container; data from SQL queries (aggregate by day/week, by exercise).
  - Keep chart config in a few components; pass data as props.
- **Limitations / pitfalls:**
  - Tree-shake what you use to keep bundle smaller (~30 KB is reasonable).
  - SSR not needed (static SPA); ensure Recharts only runs in browser if we ever add SSR later.

---

## Build and deploy

- **Vite:** `npm run build` → `dist/`. Static assets only.
- **GitHub Pages:** Serve `dist` from `gh-pages` branch or from `docs/`; GitHub Actions workflow runs on push (e.g. build then deploy).
- **Base URL:** If repo is `https://<org>.github.io/rep-counter/`, set `base: '/rep-counter/'` in Vite so assets and router (if any) work.

---

## Summary table

| Technology | Purpose        | Approx. size | Notes                          |
|------------|----------------|--------------|--------------------------------|
| React      | UI             | —            | Function components, hooks    |
| Vite       | Build / dev    | —            | Static export, set `base`     |
| TypeScript | Types          | —            | Strict, avoid `any`            |
| Tailwind   | Styling        | —            | Dark via `class`               |
| MediaPipe  | Pose           | ~2 MB        | Camera, HTTPS                  |
| sql.js     | Storage + SQL  | ~1.5 MB      | Persist DB to avoid loss       |
| Recharts   | Charts         | ~30 KB       | Tree-shake                     |

Total first-load payload ~4–4.5 MB; cache on repeat visits.

# Project rules

Folder structure, file naming, and code organization. Aligns with [tech-stack.md](tech-stack.md), [user-flow.md](user-flow.md), and [ui-rules.md](ui-rules.md).

---

## Goals

- **AI-friendly and navigable:** Clear structure, descriptive names, so humans and tools can find and change code quickly.
- **Modular and scalable:** Components and logic split by responsibility; avoid giant files.
- **Readable:** File-level description at the top; JSDoc/TSDoc on exported functions and non-obvious parameters.

---

## Directory structure

```
rep-counter/
├── _docs/                    # Planning, milestones, progress (already present)
├── public/                   # Static assets (favicon, etc.)
├── src/
│   ├── main.tsx              # Entry
│   ├── App.tsx                # Root layout, theme provider, routes (if any)
│   ├── index.css              # Global styles, Tailwind imports
│   ├── components/            # Reusable UI
│   │   ├── ui/                # Primitives (buttons, drawer, etc.)
│   │   ├── workout/           # Counter, timer, overlay toggle, video area
│   │   └── drawer/            # Drawer container, Log, Stats, Charts tabs
│   ├── hooks/                 # Custom hooks (camera, pose, rep logic, theme)
│   ├── lib/                   # Pure logic, no React
│   │   ├── pose/              # MediaPipe init, rep detection helpers
│   │   ├── db/                # sql.js init, schema, queries
│   │   └── theme/             # Theme detection, localStorage
│   ├── types/                 # Shared TypeScript types
│   └── constants/             # Config (exercise names, thresholds, etc.)
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── package.json
```

- No `apps/` or `libs/` at the top level for this repo (single Vite app). If we add packages later, we’d add a root README and per-package READMEs as in the phase-plan conventions.

---

## File naming

- **Components:** PascalCase, e.g. `RepCounter.tsx`, `WorkoutDrawer.tsx`.
- **Hooks:** camelCase with `use` prefix, e.g. `useCamera.ts`, `usePoseRepCount.ts`.
- **Lib/utilities:** camelCase or kebab-case, e.g. `initDb.ts`, `repDetection.ts`.
- **Types:** PascalCase for types/interfaces; file can be `types.ts` or feature-specific, e.g. `workout.ts`.
- **Constants:** camelCase or UPPER_SNAKE for true constants, e.g. `exerciseTypes.ts`.

---

## File size and comments

- **Target:** No file over ~500 lines. Split into smaller components, hooks, or lib modules.
- **Top of file:** Short comment or JSDoc describing the file’s responsibility.
- **Exported functions:** JSDoc/TSDoc with purpose and parameters; document non-obvious return values or side effects.

---

## Code style (summary)

- Functional and declarative: function components, hooks, pure helpers.
- Descriptive names; auxiliary verbs for booleans (e.g. `isActive`, `hasError`).
- Prefer throwing or returning errors over silent fallbacks when something is wrong.
- Avoid enums; use const objects or union types if we need a fixed set of values.

---

## Imports and exports

- Prefer **named exports** for components and utilities; **default export** only for entry or a single root component (e.g. `App.tsx`) if it keeps imports simple.
- Use path aliases in Vite/TS if it improves readability (e.g. `@/components`); keep consistent.

---

## References

- [tech-stack.md](tech-stack.md) — Stack-specific conventions (React, Vite, Tailwind, MediaPipe, sql.js, Recharts).
- [user-flow.md](user-flow.md) — How the user moves through the app (drives component boundaries).
- [ui-rules.md](ui-rules.md) — Layout and component behavior.
- [theme-rules.md](theme-rules.md) — Colors and theme application.

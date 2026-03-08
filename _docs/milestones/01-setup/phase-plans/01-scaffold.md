# Phase plan: 01-setup / 01-scaffold

Execute in order. Follow branch-first, commit/push at logical points, README step, progress doc, and final approval step.

---

1. **Create and check out branch**  
   Create and switch to branch `01-setup/01-scaffold`.

2. **Scaffold Vite + React + TypeScript**  
   - Run Vite project generator (e.g. `npm create vite@latest . -- --template react-ts`) or create manually: `index.html`, `vite.config.ts`, `tsconfig.json`, `src/main.tsx`, `src/App.tsx`, `src/index.css`, `package.json` with React, React-DOM, TypeScript, Vite.
   - Ensure strict TypeScript; add path aliases if desired (`@/`).
   - **Commit:** "chore: add Vite + React + TypeScript scaffold".

3. **Add and configure Tailwind CSS**  
   - Install Tailwind and PostCSS; add `tailwind.config.js` with `content` for `src/**/*.{ts,tsx}`, `darkMode: 'class'`, and extend `theme.colors` with primary (emerald) and accent (blue) from [theme-rules](../../planning/milestones/00-initial-milestones/theme-rules.md).
   - In `src/index.css`, add Tailwind directives (`@tailwind base/components/utilities`).
   - **Commit:** "chore: add Tailwind with dark mode and theme tokens".

4. **Create folder structure and placeholder components**  
   - Create `src/components/ui/`, `src/components/workout/`, `src/components/drawer/`, `src/hooks/`, `src/lib/`, `src/types/`, `src/constants/` as in [project-rules](../../planning/milestones/00-initial-milestones/project-rules.md).
   - Add minimal placeholder components: e.g. video area (div or placeholder), control strip (placeholder buttons), drawer trigger + drawer shell (open/close state only). No camera or real data.
   - Wire layout in `App.tsx` so the app resembles the target structure (video hero, controls, drawer).
   - **Commit:** "feat: add layout structure and placeholder components".

5. **README and docs**  
   - Add or update project root `README.md`: project name, purpose (static rep counter + progress tracker), prerequisites (Node/npm), how to run (`npm install`, `npm run dev`), how to build (`npm run build`), and pointer to `_docs` for planning. No app/library subfolders yet, so no extra READMEs.
   - **Commit:** "docs: add root README with run and build instructions".

6. **Progress documentation**  
   - When the above work is done, add or update `_docs/progress/01-setup/01-scaffold.md` with a short summary: what was implemented (scaffold, Tailwind, layout placeholders), key files, and link to this phase plan. After user approval, do a final pass on that progress doc (e.g. add "approved" or "merged to main" if desired), then include it in the final commit in step 7.

7. **Final step (after user approval)**  
   - After the user confirms the phase work is complete: add any remaining changes (e.g. progress doc update), commit, and push. Example: "chore(01-setup): complete 01-scaffold phase [approved]".

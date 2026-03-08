# Phase plan: 02-mvp / 03-theme-polish

Execute in order. Follow branch-first, commit/push at logical points, README step, progress doc, and final approval step.

---

1. **Create and check out branch**  
   Create and switch to branch `02-mvp/03-theme-polish`.

2. **Theme provider and persistence**  
   - Implement theme state: values "light" | "dark" | "system". On init: read localStorage; if absent, use `prefers-color-scheme`. Apply `dark` class to document root when effective theme is dark.
   - Listen for `prefers-color-scheme` when theme is "system"; update class on change.
   - **Commit:** "feat: add theme provider and localStorage persistence".

3. **Theme toggle in drawer**  
   - Add theme toggle UI in drawer (e.g. dropdown or segmented control: Light / Dark / System). On change, save to localStorage and update root class.
   - **Commit:** "feat: add theme toggle in drawer".

4. **Responsive and UX polish**  
   - Verify and adjust responsive layout: desktop (controls + sidebar), mobile portrait (bottom controls + slide drawer), mobile landscape (side controls). Touch targets ≥44px; spacing per [ui-rules](../../planning/milestones/00-initial-milestones/ui-rules.md).
   - Add or refine loading states for camera, MediaPipe, and DB init; clear messaging when camera permission is denied.
   - **Commit:** "feat: responsive layout and loading states".

5. **README and progress doc**  
   - Update project root README if needed (e.g. theme behavior, browser support). Add or update `_docs/progress/02-mvp/03-theme-polish.md` with summary, key files, link to this phase plan. After user approval, final pass on progress doc and include in final commit in step 6.
   - **Commit:** "docs: update README and add progress for 02-mvp/03-theme-polish".

6. **Final step (after user approval)**  
   - After the user confirms the phase work is complete: add any remaining changes, commit, and push. Example: "chore(02-mvp): complete 03-theme-polish phase [approved]".

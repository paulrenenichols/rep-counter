# Phase plan: 02-mvp / 02-storage-drawer

Execute in order. Follow branch-first, commit/push at logical points, README step, progress doc, and final approval step.

---

1. **Create and check out branch**  
   Create and switch to branch `02-mvp/02-storage-drawer`.

2. **sql.js init and schema**  
   - Add sql.js; init DB (in memory + persistence pattern per sql.js docs, e.g. save/load to IndexedDB or file).
   - Create schema: e.g. `sessions (id INTEGER PRIMARY KEY, date TEXT, exercise TEXT, reps INTEGER, duration_seconds INTEGER, created_at TEXT)`.
   - Expose init function and ensure DB is ready before app uses it; handle load errors.
   - **Commit:** "feat: add sql.js and sessions schema".

3. **Save session on stop**  
   - When user stops a session, insert row into sessions (date, exercise, reps, duration). Use current session data from camera-pose phase.
   - **Commit:** "feat: persist session to DB on stop".

4. **Drawer structure and Log tab**  
   - Implement drawer open/close (sidebar on desktop, slide from left on mobile). Add tab strip: Log, Stats, Charts.
   - Log tab: query sessions (e.g. ORDER BY created_at DESC), render list (date, exercise, reps, optional duration). Scrollable.
   - **Commit:** "feat: add drawer with Log tab".

5. **Stats tab**  
   - Stats tab: run SQL for totals, averages, weekly trends (e.g. sum reps by week, by exercise). Display in cards or simple layout per [ui-rules](../../planning/milestones/00-initial-milestones/ui-rules.md).
   - **Commit:** "feat: add Stats tab with SQL aggregates".

6. **Charts tab**  
   - Add Recharts; Charts tab: line and/or bar charts (e.g. reps over time, by exercise). Data from SQL queries (aggregate by day/week). Responsive container.
   - **Commit:** "feat: add Charts tab with Recharts".

7. **README and progress doc**  
   - Update project root README if needed. Add or update `_docs/progress/02-mvp/02-storage-drawer.md` with summary, key files, link to this phase plan. After user approval, final pass on progress doc and include in final commit in step 8.
   - **Commit:** "docs: update README and add progress for 02-mvp/02-storage-drawer".

8. **Final step (after user approval)**  
   - After the user confirms the phase work is complete: add any remaining changes, commit, and push. Example: "chore(02-mvp): complete 02-storage-drawer phase [approved]".

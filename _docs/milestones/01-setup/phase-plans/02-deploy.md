# Phase plan: 01-setup / 02-deploy

Execute in order. Follow branch-first, commit/push at logical points, README step, progress doc, and final approval step.

---

1. **Create and check out branch**  
   Create and switch to branch `01-setup/02-deploy`.

2. **Set Vite base for GitHub Pages**  
   - In `vite.config.ts`, set `base` to the repo path (e.g. `'/rep-counter/'` if the site will be at `https://<user>.github.io/rep-counter/`). Use `'/'` if the site is at the root of the GitHub Pages domain.
   - **Commit:** "chore: set Vite base for GitHub Pages".

3. **Add GitHub Actions workflow**  
   - Create `.github/workflows/deploy.yml` (or similar): on push to `main` (or chosen branch), checkout repo, set up Node, run `npm ci`, run `npm run build`, deploy `dist` to `gh-pages` branch (e.g. using `peaceiris/actions-gh-pages` or `git push` to `gh-pages`).
   - Ensure the workflow uses the correct branch and folder (e.g. publish `./dist`).
   - **Commit:** "ci: add GitHub Actions deploy to gh-pages".

4. **README and docs**  
   - Update project root `README.md`: add "Deploy" section—how deployment works (push triggers workflow, Pages served from `gh-pages`), link to the live URL once known, and note that GitHub Pages must be enabled (source = gh-pages branch).
   - **Commit:** "docs: document GitHub Pages deployment".

5. **Progress documentation**  
   - When the above work is done, add or update `_docs/progress/01-setup/02-deploy.md` with a short summary: workflow added, base URL, and link to this phase plan. After user approval, final pass on the progress doc and include it in the final commit in step 6.

6. **Final step (after user approval)**  
   - After the user confirms the phase work is complete: add any remaining changes (e.g. progress doc update), commit, and push. Example: "chore(01-setup): complete 02-deploy phase [approved]".

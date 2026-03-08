# Phase 02 – Deploy

**Milestone:** 01-setup  
**Scope:** Add GitHub Actions workflow to build the Vite app and deploy `dist` to the `gh-pages` branch so the app is live on GitHub Pages.

## Goals

- On push (e.g. to `main`), workflow runs `npm ci` and `npm run build`, then deploys the contents of `dist/` to the `gh-pages` branch.
- App is viewable at the repo’s GitHub Pages URL (e.g. `https://<user>.github.io/rep-counter/`).
- Vite `base` is set correctly for the repo path so assets and routing (if any) load.

## Deliverables

- GitHub Actions workflow file (e.g. `.github/workflows/deploy.yml`) that builds and deploys to `gh-pages`.
- `vite.config` updated with appropriate `base` for GitHub Pages subpath if needed.
- Root README updated with deploy instructions and live URL.
- Optional: document in README how to enable GitHub Pages (source = gh-pages branch or docs folder, depending on workflow).

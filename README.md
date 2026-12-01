# Deploy Motivarra

## Send this to the person hosting on GitHub Pages

> Upload/extract the **contents** of this handoff folder into the GitHub Pages published root. Do not upload only `index.html`. The published root must contain `index.html`, `_astro/`, `assets/`, `brand/`, and `.nojekyll`. Do not put these files inside an extra nested folder unless GitHub Pages is configured to publish that folder. The build uses relative asset paths, so it works at `username.github.io/repo-name/` and at a custom domain root.

## Required in the published root

- `index.html`
- `_astro/`
- `assets/`
- `brand/`
- `.nojekyll`
- `DEPLOYMENT.md`
- `README.md`

If GitHub Pages is configured to publish from `main / root`, put these files at the repo root. If it is configured to publish from `main / docs`, put these files inside `docs/`. Do not create an extra nested folder such as `dist/` or `motivarra-landing/` inside the published root.

See `DEPLOYMENT.md` for full instructions.

# Motivarra Landing Page - Deployment Handoff

Static site. No backend, runtime, database, or build step needed on the host.

## Message to the person hosting on GitHub Pages

> Upload/extract the **contents** of this handoff folder into the GitHub Pages published root. Do not upload only `index.html`. The published root must contain `index.html`, `_astro/`, `assets/`, `brand/`, and `.nojekyll`. Do not put these files inside an extra nested folder unless GitHub Pages is configured to publish that folder. The build uses relative asset paths, so it works at `username.github.io/repo-name/` and at a custom domain root.

If Pages is set to `main / root`, put these files at the repo root. If Pages is set to `main / docs`, put these files inside `docs/`. Do not create an extra nested folder such as `dist/` or `motivarra-landing/` inside the published root.

## What to upload

Upload the **contents** of `dist/` to the site root. Do **not** upload only `index.html`.

The published root must contain:

```text
index.html
_astro/          # CSS and JS bundles
assets/          # images
brand/           # logo and icon
.nojekyll        # required for GitHub Pages
README.md        # quick deploy note
```

This build uses **relative asset paths**, so it works both at:

- `https://example.com/`
- `https://username.github.io/repo-name/`

## GitHub Pages

1. Create/use a GitHub repo for the site.
2. Put the **contents** of `dist/` at the published root:
   - repo root on `main`, or
   - `gh-pages` branch root, depending on your Pages settings.
3. Keep `.nojekyll` in the published root so GitHub Pages does not ignore `_astro/`.
4. In repo Settings > Pages, select the branch/folder you published.
5. Open `https://username.github.io/repo-name/` and confirm styling, images, and animations load.

If the page shows plain HTML with no styling, one of these is wrong:

- only `index.html` was uploaded, or
- `_astro/`, `assets/`, or `brand/` is missing, or
- files were uploaded into an extra nested folder, or
- `.nojekyll` is missing.

## Local preview

Do not double-click `index.html`. Serve the folder over HTTP.

```powershell
cd dist
python -m http.server 8080
```

Then open `http://localhost:8080/`.

## Rebuild from source

```powershell
# from motivarra-landing/
npm run build
```

`astro.config.mjs` is configured with `base: './'` and `output: 'static'`. The build script also runs `scripts/fix-relative-paths.mjs`, which converts Astro's `/./_astro/...` output to `./_astro/...`. After a correct build, `dist/index.html` should contain relative links like `./_astro/...`, `./assets/...`, and `./brand/...`.

## Brand/content checklist

- Primary CTA: **Start coaching** -> `mailto:hello@motivarra.com?subject=Motivarra%20Coaching`
- Brand colors: primary `#0e8d18`, accent `#fcf010` used sparingly.
- Logos are in `brand/`.
- Images reused from the Fitza reference set; verify any visible UI/mockup branding before public launch.
- Testimonials are branded placeholders and should be replaced with verified content.

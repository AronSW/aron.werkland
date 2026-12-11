# aron.werkland

Hosts my personal website: https://aron.werkland.no (portfolio and CV).

Plain static HTML/CSS in `site/`, published to GitHub Pages by `.github/workflows/pages.yml` on pushes to `main`.
No build step: to move it to another web server, copy the contents of `site/`.

## How to use it
- Edit `site/index.html` and `site/style.css`. Preview with `python3 -m http.server -d site 8000`.
- Merge to `main` and the workflow publishes `site/`.

## One-time setup
1. **Settings → Pages → Build and deployment → Source:** GitHub Actions.
2. **Settings → Pages → Custom domain:** `aron.werkland.no`, then tick **Enforce HTTPS** once the certificate is issued.
3. DNS at the registrar for werkland.no: CNAME `aron` → `aronsw.github.io`.

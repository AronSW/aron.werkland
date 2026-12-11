# aron.werkland

## Goal
Aron's personal website (project portfolio + CV) at https://aron.werkland.no, hosted on GitHub Pages.

## Context
- Plain static HTML/CSS, no build step, so it can be copied to any web server later (self-hosting is a possible future move).
- `site/` is exactly what gets published. `site/CNAME` holds aron.werkland.no.
- Deployed by `.github/workflows/pages.yml` on pushes to `main` that touch `site/`.
- Text marked `TODO` in `site/index.html` is placeholder content waiting for Aron's real bio and links.
- The hub page at www.werkland.no (repo AronSW/werkland.no) links here.

## How to run
Preview locally: `python3 -m http.server -d site 8000`, then open http://localhost:8000.

## Conventions
- Keep it dependency-free: no frameworks, trackers or external fonts unless asked.
- Relative links only, so the site works on github.io, on the custom domain, and on any other host.

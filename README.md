# Nazarii Sheremet

Photography portfolio built with Hugo page bundles, with a photograph-led homepage and a shared Darkroom design system.

Collection photographs keep their full aspect ratios in a responsive masonry layout; no collection metadata is needed for sizing.

Typography uses locally hosted Sofia Sans Extra Condensed for display headings and Recursive 1.085 for body text. Both use the SIL Open Font License 1.1; licenses are bundled in `static/fonts/`. Recursive's Latin subsets load on demand.

The design is documented in `design.md`. Colours, fonts and spacing live in `assets/css/tokens.css`; Hugo bundles that file with `base.css` and `main.css` into one fingerprinted stylesheet. No external fonts or runtime dependencies are required.

## Run locally

```sh
hugo server --buildDrafts --renderToMemory
```

Open <http://localhost:1313/>.

Edit `content/_index.md` to change the homepage biography. Add `contact: mailto:you@example.com` under `params` in `hugo.yaml` to show the header contact menu; `location` and `instagram` (handle without `@`) there fill that menu and the footer.

## Add a collection

Create a folder under `content/collections/`:

```text
content/collections/winter-coast/
  index.md
  01.jpg
  02.jpg
  03.jpg
```

Use lowercase, zero-padded filenames to control photo order. Export in sRGB at roughly 2400–3000 px on the long edge; remove location metadata and keep RAW originals elsewhere.

The homepage opens with the photograph named by `hero: <collection-folder>/<photo>` in `content/_index.md`; without it, the newest collection's cover is used. Collection previews and the gallery retain the photographs' full aspect ratios; only the desktop opening photograph is cropped to its frame.

`index.md` contains YAML metadata and an optional Markdown introduction:

```yaml
---
title: Winter Coast
date: 2026-01-18
presentation: bw # color | film | bw
cover: 03.jpg     # optional; first photo otherwise
captions:
  02.jpg: Fog lifting above harbour.
# Optional when visible caption is not a useful image description:
alt:
  02.jpg: Fishing boats disappearing into dense harbour fog.
# Optional; listed under "Published in" below the photographs:
links:
  - title: "Harbour Gazette: Winter on the coast"
    url: https://example.com/winter-coast/
---

Optional collection introduction.
```

Captions are optional and also provide image alternative text. Use the optional `alt` map when a visible caption is not descriptive. Build fails when a caption or alt filename does not match a photo, or when a `links` entry lacks a `title` or `url`.

## Check the site

```sh
hugo --buildDrafts --panicOnWarning --minify
node scripts/check-site.mjs
```

## Deploy to GitLab Pages

The included pipeline builds the default branch with GitLab's `CI_PAGES_URL`, so local `baseURL` can remain unchanged. Add a GitLab remote and push when ready; do not commit `public/`.

## Deploy to GitHub Pages

The GitHub Actions workflow builds `main` with the repository's Pages URL and deploys `public/` as an artifact. In the GitHub repository, set **Settings → Pages → Source** to **GitHub Actions**. Local `baseURL` remains unchanged.

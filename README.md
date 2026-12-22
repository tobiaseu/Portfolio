# Tobia Seu — Portfolio

Personal portfolio: a 3D sphere of projects, scroll choreography and project pages.
Single-file site (`index.html`) built with HTML, CSS, JavaScript and [GSAP](https://gsap.com/) (self-hosted in `js/`).

## Structure

- `index.html` — the whole site
- `img/` — project photos (`<id>-cover.jpg`, `<id>-1.jpg` …) and portrait (`tobia.jpg`)
- `img/web/` — WebP versions: covers and portrait (sphere, carousel, grids) and full-size project photos (project pages); regenerate when a photo changes
- `img/web/s/` — small WebP photos for the 3-photo loop on the sphere cards (`loop` field of each project: overview, detail, particular)
- `fonts/` — self-hosted fonts; `fonts/fonts.css` is the only place to change the typeface (Archivo now, slot ready for Akzidenz-Grotesk)
- `cv/` — CV in PDF

## Project pages

Every project uses the same template (`openProject` in `index.html`): one horizontal strip driven by the vertical scroll, with the name, large photos (`gal` + `sec` images) alternating with text rows, and the next project at the end.

## Run locally

Serve the folder with any static server (e.g. `python3 -m http.server`) and open it in a browser.

## Home

The home is a story in stops (`BEATS` in `index.html`): sphere, me, tangible forms, island, people, selected cases. One scroll gesture moves one stop; after the selected cases the scroll is free. Each sentence has its own image (`VS_AT`).

## Addresses

Every page and project has its own address (`#/cases`, `#/hive`), so it can be shared and the Back button works.

## Status

`video/teaser.mp4` is still missing: when it is ready, add `src` to `#vid`.

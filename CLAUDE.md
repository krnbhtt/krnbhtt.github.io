# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Static personal portfolio site hosted on GitHub Pages (`krnbhtt.github.io`), built on the BootstrapMade "Personal" template. Pure HTML/CSS/JS — no build step, no package manager, no bundler.

## Running / previewing

There is no build or dev-server tooling. Open `index.html` directly in a browser, or serve the directory with any static file server, e.g.:

```
python -m http.server 8000
```

There are no tests and no linting configured.

## Architecture

- **`index.html`** — the entire single-page site. All sections (About, Ventures, Education, Experience, Projects/Portfolio, Skills, Resume & Links, Contact) live in this one file as `<section id="...">` blocks; the nav in the `<header>` links to them via in-page anchors (`#about`, `#ventures`, `#education`, `#experience`, `#portfolio`, `#skills`, `#contacts`).
- **`projects/*.html`** — standalone detail pages, one per portfolio project (e.g. `projects/job-portal.html`). Each is opened from a portfolio card in `index.html` via a `venobox` lightbox link (`data-vbtype="iframe"`), so these pages render inside an iframe modal rather than as full page navigations. Filenames are lowercase-hyphenated slugs, not the display title.
- **`assets/css/style.css`** — the template's custom stylesheet, layered on top of vendor CSS.
- **`assets/js/main.js`** — template behavior (nav scroll-spy/active-link handling, mobile nav, portfolio isotope filtering, typed.js init, counters, etc.). jQuery-based, wrapped in an IIFE.
- **`assets/vendor/`** — third-party libraries vendored in full (Bootstrap, Boxicons, Icofont, Remixicon, jQuery, jQuery Easing, Isotope, Owl Carousel, Typed.js, Venobox, Waypoints, php-email-form). Treat these as read-only; don't hand-edit vendor files, replace by swapping the vendored version instead.
- **`assets/img/`** — images grouped by section (`background/`, `certification/`, `education/`, `project/`).
- **`website_images/`** — screenshots used only in `README.md`, not referenced by the site itself.

## Conventions when editing

- **Adding a new project**: create a new file under `projects/` (copy an existing one, e.g. `projects/job-portal.html`, as the template — note the relative asset paths use `../assets/...` since these pages live one directory down), name it a lowercase-hyphenated slug, then add a matching portfolio card inside `#portfolio .portfolio-container` in `index.html` (image + a `venobox` link with `data-vbtype="iframe"` pointing at `projects/your-slug.html` with a forward slash, using a `filter-app` or `filter-project` class to control which "Web-App"/"Project" filter tab it appears under).
- **Nav/section edits**: keep the header nav links (`#header a[href^="#..."]`) in sync with section `id`s — `main.js`'s scroll-spy logic depends on the hash matching an existing element id.
- Google Analytics/GTM snippets are embedded directly in `index.html` and `projects/*.html` — don't remove them incidentally when editing surrounding markup.
- Personal details (city, phone, email) live in three places that must stay in sync: the About sidebar, the Contact section, and the meta description in `<head>`. There is no DOB or home address on the site — don't reintroduce one.

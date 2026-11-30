# Option B Website Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild kofidesmondml.github.io in the Option B "welcome + explore hub" style. It gets a light theme, a dark theme with a toggle, dated news and a new Teaching & service page, and uses only confirmed facts.

**Architecture:** This is the same Jekyll site. The shared top bar replaces the sidebar header. A new `_data/news.yml` feeds the home page. `scripts/build-static.mjs` (a small Liquid subset) mirrors Jekyll for local checks, so every template change must stay inside what it supports: single-level `for`, `if` without `else`, and the filters already implemented. `scripts/validate-build.mjs` is the test suite. New content rules are added there first.

**Tech Stack:** Jekyll (GitHub Pages), plain HTML/CSS/JS, Node 22 build and validate scripts.

**Spec:** `docs/superpowers/specs/2026-11-30-website-redesign-design.md`

## Global Constraints

- Every fact comes from the CV or the spec's §3 table. Don't add wording, numbers or claims of your own. Copy CV numbers exactly: "approximately 3,000", "approximately 200", "95% accuracy on the evaluation set", "$1,300", "$900", "$500".
- No filler words: "passionate", "cutting-edge", "leverag*", "innovative", "seamless".
- Every built page has exactly one `<h1>`. The top-bar name is an `<a>`, not a heading.
- Templates may use only single-level `{% for %}` and `{% if %}` without `else`, because `build-static.mjs` cannot parse nesting.
- Email shown: `desmondboateng@u.boisestate.edu` only. No ORCID. No W2 graph-wavelet work. No cross-grid poster.
- Both themes pass WCAG AA (4.5:1) for body text and links.

## Review Focus

1. **Dark-mode first paint.** A visitor with an OS dark preference, or with a saved "dark" choice, must not see a flash of the light theme. Set `data-theme` from an inline script in `<head>` before the stylesheet applies.
2. **No JavaScript.** With JS disabled, the site renders in the OS-preferred theme through `@media (prefers-color-scheme)`, and the toggle is hidden rather than broken.
3. **Phone width (375px).** The top bar wraps or scrolls without horizontal page overflow, and the hub becomes one column.
4. **Keyboard use.** The toggle is a `<button>` with `aria-pressed` and an `aria-label`, and it can be reached and used with Tab and Enter.
5. **Stale wording.** No page contains "Accepted poster", "upcoming" or "Manuscript in preparation". The validator enforces this (Task 1).

---

### Task 1: Validator content rules (tests first)

**Files:** Modify `scripts/validate-build.mjs`

- [ ] **Step 1: Add these checks inside the per-HTML-file loop:**
  - fail if the HTML matches `/Cross-Grid Generalization for Some Operator/i`, `/Accepted poster/i`, `/Manuscript in preparation/i` or `/\bupcoming\b/i`
  - fail if it matches `/passionate|cutting-edge|leverag|innovative|seamless/i`
  - fail if `<button[^>]*data-theme-toggle` is missing
  - fail if `<header class="topbar"` is missing
- [ ] **Step 2: Add the file-level checks after the loop:**
  - `dist/teaching-service/index.html` exists
  - `dist/index.html` contains exactly 6 matches of `class="tile"` and at least 5 matches of `<time datetime="`
- [ ] **Step 3: Run** `npm run build && npm test`. Expected: FAIL. The output lists the missing toggle, topbar, teaching-service page, tiles and Accepted/Manuscript wording.
- [ ] **Step 4: Commit** with the message `test: add content and layout rules for Option B redesign`.

### Task 2: Data and builder support

**Files:**
- Create: `_data/news.yml`
- Modify: `_data/outputs.yml`, `_data/navigation.yml`, `scripts/build-static.mjs` (data list at line ~107, `date` filter at line ~150)
- Delete: `_data/comments/`

**Interfaces — Produces:**
- `site.data.news[]` with flat keys `date` (ISO `YYYY-MM`), `label` (e.g. `Nov 2026`) and `text` (HTML allowed)
- `site.data.outputs[]` with keys `year`, `status`, `title`, `authors`, `venue`, `location`, `date`, `context` (optional) and `file` (optional site path)

- [ ] **Step 1: Write `_data/news.yml`** with these five entries in this order (text copied from spec §5):
  - `2026-11` / Nov 2026: Poster at the SIAM Conference on Mathematics of Data Science, Salt Lake City: "Residual-Corrected Frame Kernel Method for Operator Learning."
  - `2026-09` / Sep 2026: Participant, Kernel Approximation and Gaussian Processes workshop, Banff International Research Station.
  - `2026-06` / Jun 2026: URSSI Summer School, Northeastern University ($1,300 travel grant).
  - `2025-12` / Dec 2025: Poster at CBMS-AMML, University of Houston: "Polyharmonic Splines for Operator Learning" ($900 travel grant).
  - `2025-10` / Oct 2025: Poster at the SIAM Pacific Northwest Biennial Meeting, University of Washington: "Polyharmonic Splines for Operator Learning" ($500 travel grant).
- [ ] **Step 2: Rewrite `_data/outputs.yml`** with three entries:
  - **Residual-Corrected Frame Kernel Method for Operator Learning.** Status Poster; authors Desmond Kofi Boateng and Grady B. Wright; venue SIAM Conference on Mathematics of Data Science; location Salt Lake City, Utah; date November 16–20, 2026. No `context` and no `file` yet.
  - **Polyharmonic Splines for Operator Learning.** Status Poster; venues CBMS-AMML, University of Houston (December 2025) and SIAM Pacific Northwest Biennial Meeting, University of Washington (October 2025). Use one entry with `venue` listing both. Context, copied from the research page: "Polyharmonic splines as interpretable, shape-parameter-free kernels for function reconstruction and operator learning." No `file` yet.
  - **Singular Value Decomposition Based Methods for Image and Video Compression with Julia.** Status Talk; venue Conference on Mathematics and Its Applications, AIMS Ghana; date 2023.
  - Remove the cross-grid and AKED entries.
- [ ] **Step 3: Navigation.** The navigation order is Home, Research, Outputs, Projects, Teaching & service (`/teaching-service/`), Notes, CV (`/cv/`). Move the GitHub, Scholar and LinkedIn links out of `navigation.yml`, because the top bar renders them as icons from `site.author`.
- [ ] **Step 4: Builder.** Add `'news'` to the data list. Change the `date` filter so that `site.time | date: '%B %-d, %Y'` returns the build date in that format, while `'%Y'` keeps returning the year.
- [ ] **Step 5:** Delete `_data/comments/`.
- [ ] **Step 6: Run** `npm run build`. Expected: it builds with no errors. `npm test` still fails only on the Task 3 and Task 4 rules.
- [ ] **Step 7: Commit** with the message `content: confirmed news and outputs; drop cross-grid and demo comments`.

### Task 3: Layout, theme and top bar

**Files:**
- Modify: `_includes/header.html` (rewrite), `_includes/head.html`, `_includes/footer.html`, `_layouts/default.html`, `assets/css/main.css` (rewrite), `assets/js/site.js`

**Interfaces — Produces:**
- `<header class="topbar">` with `a.topbar-name`, `nav.topbar-nav`, `.topbar-icons` (inline SVG links with `aria-label`) and `<button class="theme-toggle" data-theme-toggle aria-pressed aria-label="Switch to dark theme">`
- Theme state: the `data-theme="light|dark"` attribute on `<html>` and the `localStorage` key `theme`
- CSS classes for pages to use: `.welcome`, `.welcome img`, `.news`, `.hub`, `.tile`, `.output-item`, `.meta`, `.tag-line`, `.button-link`

- [ ] **Step 1: In `head.html`**, add an inline script before the stylesheet `<link>`. It reads `localStorage.theme`, falls back to `matchMedia('(prefers-color-scheme: dark)')`, and sets `document.documentElement.dataset.theme`. Change `theme-color` to the light top-bar colour.
- [ ] **Step 2: Rewrite `header.html`** as the top bar from Interfaces. Remove the portrait and profile details, which move to the home page.
- [ ] **Step 3: Footer.** Use `© {{ 'now' | date: '%Y' }} Desmond Kofi Boateng · Last updated {{ site.time | date: '%B %-d, %Y' }}`.
- [ ] **Step 4: Rewrite `main.css`.** Use custom properties on `:root[data-theme=light]` and `:root[data-theme=dark]`, plus a `@media (prefers-color-scheme: dark) :root:not([data-theme])` fallback.
  - Light: `--bg #faf3ec`, `--text #2e2a26`, `--bar #e7b77a`, `--link #a2531d`
  - Dark: `--bg #1e1b18`, `--text #ece4da`, `--bar #4a3a26`, `--link #f0b37a`
  - Monospace stack for headings and navigation, serif stack for body text
  - Tiles: 2px border, `4px 4px 0 var(--bar)` shadow, a three-column grid that drops to two columns at ≤820px and one column at ≤480px
  - `.theme-toggle` is hidden under `<noscript>`-free CSS: `html:not([data-theme]) .theme-toggle { display:none }`
  - Keep `.skip-link` and visible focus outlines.
- [ ] **Step 5: In `site.js`**, replace the nav-toggle code with the theme-toggle handler. It flips `data-theme`, writes `localStorage.theme`, and updates `aria-pressed` and `aria-label`. Keep the `[data-current-year]` code.
- [ ] **Step 6: Check contrast** with a script (WCAG relative-luminance formula) over the eight colour pairs. Expected: every text/link pair against its background is ≥ 4.5.
- [ ] **Step 7: Run** `npm run build && npm test`. Expected: the toggle and topbar rules pass. The h1, tiles and teaching-service rules still fail.
- [ ] **Step 8: Commit** with the message `feat: Option B top bar, paper theme and dark mode toggle`.

### Task 4: Pages

**Files:**
- Modify: `index.html`, `_pages/research.html`, `_pages/outputs.html`, `_pages/projects.html`, `_pages/notes.html`, `_pages/note-welcome.html`, `_pages/contact.html`, `_pages/cv.html`, `_pages/404.html`
- Create: `_pages/teaching-service.html`

- [ ] **Step 1: Make each page's first `<h2>` an `<h1>`.** On the home page, the `<h1>` is "Desmond Kofi Boateng".
- [ ] **Step 2: Home page**, in spec §5 order:
  - `.welcome`: the photo, then the three paragraphs copied verbatim from spec §5
  - `<h2>News</h2>`: a list looped from `site.data.news`, each item `<time datetime="{{ item.date }}">{{ item.label }}</time> {{ item.text }}`
  - `<h2>Explore</h2>`: `.hub` with exactly six `.tile` links:
    - Research → `/research/`, "Kernel methods, operator learning, PDEs"
    - Outputs → `/outputs/`, "Posters and talks"
    - Projects & skills → `/projects/`, "Code on GitHub"
    - Research notes → `/notes/`, "Working notes"
    - Teaching & service → `/teaching-service/`, "Teaching, leadership, mentoring"
    - Get in touch → `/contact/`, "Email and profiles"
- [ ] **Step 3: Research page.** Delete the `#cross-grid` section and the home page sentence that lists "cross-grid generalization" as a current project. Leave everything else as written.
- [ ] **Step 4: Outputs page.** Loop over `outputs`. Show `context` only when present, and render `file` as `<a href="{{ output.file | relative_url }}">Poster (PDF)</a>` only when present. Change the "Selected programs" list to the BIRS (attended, September 13–18, 2026) and URSSI (June 2026) entries.
- [ ] **Step 5: New `teaching-service.html`** at permalink `/teaching-service/`. Use the CV bullets verbatim in four sections:
  - Teaching: Graduate Teaching Assistant, Aug. 2024 – May 2025, with both bullets
  - Leadership: ISA President (2025–2026) and ASBSU Graduate College Senator (2025–2026)
  - Mentoring: MeetMentors Programs Manager, Apr. 2021 – Present
  - Industry: Machine Learning Engineer, Cape Wesley Consulting, Feb. 2024 – Jul. 2024, with both bullets
- [ ] **Step 6: Projects page.** Add a short "Skills" list copied from the CV's Technical Skills section (Programming, Scientific ML, Numerical Computing, HPC & Development), because the audience is academia first with industry second.
- [ ] **Step 7: Run** `npm run build && npm test`. Expected: PASS, with no failures.
- [ ] **Step 8: Commit** with the message `feat: Option B pages, news, hub and Teaching & service`.

### Task 5: Docs and visual check

**Files:** Modify `README.md`, `MAINTENANCE.md`

- [ ] **Step 1:** Add `_data/news.yml` and `_pages/teaching-service.html` to both file tables. Note that `build-static.mjs` supports only single-level for/if.
- [ ] **Step 2:** Serve `dist/` locally and open it in the browser pane. Check each Review Focus item: dark first paint with a stored dark choice, 375px width, toggle by keyboard, hub layout and every page. Expected: no horizontal overflow, no console errors, and the toggle switches and persists after a reload.
- [ ] **Step 3: Commit** with the message `docs: maintenance notes for Option B layout`.

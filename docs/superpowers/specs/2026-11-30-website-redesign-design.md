# Website redesign — Option B design

Status: **draft, waiting for Desmond's approval.** Nothing is built yet.
This builds on `2026-11-30-website-redesign-options.md`, which covers the
reference sites, the Scilio rules and the three options.

## 1. Intent

The site should introduce Desmond's research to people who don't know him,
using a warm, personal "welcome + explore" layout based on Cecilia Baldoni's
site. The main readers are academic (advisors, committees, conference
contacts), but industry readers should be able to find projects and skills
quickly. The site must outlast the PhD.

**Goals**
- A reader learns who Desmond is, where he is now and what he works on in
  under ten seconds.
- Every research output listed on the site has something to open, or is
  clearly marked as not yet public.
- Every fact comes from the CV or from Desmond's own answers (§3). No invented
  wording, numbers or claims.

**Non-goals**
- Copying Baldoni's interactive city illustration or any of her artwork.
- A blog engine or comments. Research Notes stay simple pages.
- A contact form. The site uses a `mailto:` link instead.

**Anti-goals** (failure even if it works)
- AI-sounding filler: words like "passionate", "cutting-edge" or
  "leveraging", vague claims, or made-up results.
- Stale wording, such as "accepted" or "upcoming" for events that have already
  happened.
- Anything listed as "manuscript in preparation" presented as finished work.

## 2. Constraints

- Keep Jekyll on GitHub Pages (`kofidesmondML/kofidesmondML.github.io`). No
  new frameworks.
- `npm run build` and `npm test` must keep passing. `scripts/validate-build.mjs`
  requires exactly **one `<h1>` per page**, a canonical URL, a meta
  description, OG image metadata and JSON-LD on every page, alt text on every
  image, and no broken internal links. The current header puts the name in an
  `<h1>` on every page, so that has to change (see §5).
- Keep `scripts/build-static.mjs` in step with any new pages or data files.
- Don't publish a phone number, home address, private repos or unpublished
  technical details (from `MAINTENANCE.md`).

## 3. Confirmed facts and decisions (from Desmond, 2026-11-30)

| Topic | Decision |
| --- | --- |
| Layout | Option B: welcome + explore hub |
| Audience | Both, academia first: outputs and research lead, and projects and skills get their own tile |
| SIAM MDS 2026 | Poster presented: "Residual-Corrected Frame Kernel Method for Operator Learning", Desmond Kofi Boateng and Grady B. Wright, SIAM Conference on Mathematics of Data Science, Salt Lake City, Utah, Nov. 16–20, 2026 |
| Cross-grid poster | Remove from the site entirely |
| BIRS workshop | Attended, Sept. 13–18, 2026. List as a dated news item |
| Downloadable exhibits | Residual-corrected poster and polyharmonic splines poster. **Files still to come from Desmond.** |
| SVD talk slides | Not public. List the talk without a link |
| AKED | No preprint or code yet. Short description only, labelled "ongoing" |
| ORCID | None. Leave it off |
| W2 graph-wavelet work | Leave off the site |
| Email | University address only: `desmondboateng@u.boisestate.edu` |
| Teaching & service | ISA President and ASBSU Graduate College Senator (2025–2026), MeetMentors Programs Manager (Apr. 2021–present), TA for MATH 307 and MATH 475/575 (Aug. 2024–May 2025), Cape Wesley ML Engineer (Feb.–Jul. 2024) |
| Theme | Light paper theme plus a dark mode toggle. Follows the visitor's system setting by default |
| Photo | Keep `assets/images/desmond-kofi-boateng.jpg` |
| Welcome line | CV facts only: "I also serve as President of the International Student Association at Boise State and manage programs at MeetMentors." |

## 4. Approaches considered

| Option | Based on | Trade-off | Outcome |
| --- | --- | --- | --- |
| A: profile card + tabs | DeLong | Compact and academic, but tabs hide content | Recommended by Claude, not chosen |
| **B: welcome + explore hub** | Baldoni | Personal, with room for service and teaching; less formal | **Chosen by Desmond** |
| C: statement + story | Mindlin | Strongest first impression, but no proper research record | Not chosen |

## 5. Design

### Look
- **Light theme:** warm paper background (around `#faf3ec`), dark brown-black
  text, and a sand/amber top bar (around `#e7b77a`). Links in a burnt orange
  that passes WCAG AA contrast on the paper background.
- **Dark theme:** a deep warm charcoal background, light text, and the same
  amber accent. Both themes must pass AA contrast. The toggle saves the
  choice in `localStorage`. With no saved choice, the site follows
  `prefers-color-scheme`.
- **Type:** monospace headings and navigation (system mono stack; no web-font
  download unless Desmond asks). Body text in a readable serif stack.
- **Tiles:** a white card (charcoal in dark mode) with a 2px border and a
  4px offset amber shadow. Three columns on desktop, two on tablet, one on
  phone.

### Site structure

```
Top bar (every page): "Desmond Kofi Boateng" (link, not h1) · About · Research ·
  Outputs · Projects · Notes · CV · [✉ GitHub Scholar LinkedIn] · [theme toggle]

/            Home: h1 name · photo · welcome paragraph · News · Explore hub
/research/   Research threads (kept from the current page, minus cross-grid)
/outputs/    Posters and talks, each with a context line + link slot
/projects/   Software projects (from _data/projects.yml)
/teaching-service/   NEW: teaching, leadership, mentoring, industry role
/notes/      Research notes (unchanged structure)
/contact/    Email + profiles (Scholar, GitHub, LinkedIn)
/cv/         Link to PDF (unchanged)
```

### Home page

1. `<h1>` Desmond Kofi Boateng.
2. The photo floats left of the welcome text, which reads:
   - "Welcome to my website!"
   - "I'm a PhD student in Computing with a Data Science emphasis at Boise
     State University, working with Grady B. Wright on kernel and
     neural-operator methods for learning solution operators of partial
     differential equations. Before Boise State I earned an MSc in
     Mathematical Sciences at AIMS Rwanda (2024) and a BA in Mathematics with
     Economics at the University of Ghana (2021)."
   - "I also serve as President of the International Student Association at
     Boise State and manage programs at MeetMentors."
3. **News**: newest first, each item dated. It comes from a new
   `_data/news.yml`. Initial items, all confirmed:
   - Nov 2026: poster at SIAM MDS 2026, "Residual-Corrected Frame Kernel
     Method for Operator Learning".
   - Sep 2026: participant, Kernel Approximation and Gaussian Processes
     workshop, Banff International Research Station.
   - Jun 2026: URSSI Summer School, Northeastern University ($1,300 travel
     grant).
   - Dec 2025: poster at CBMS-AMML, University of Houston, "Polyharmonic
     Splines for Operator Learning" ($900 travel grant).
   - Oct 2025: poster at SIAM Pacific Northwest Biennial Meeting, University
     of Washington, same title ($500 travel grant).
4. **Explore**: six tiles, in this order (academia first): Research, Outputs,
   Projects & skills, Research notes, Teaching & service, Get in touch.

### Outputs page

Each entry shows the title, the authors, the venue, the location and date, and
**one sentence of context** written from the existing research-page text.
After that comes a link slot:
- Residual-corrected poster: a "Poster (PDF)" link once Desmond supplies the
  file. Until then, no link and no "coming soon" text.
- Polyharmonic splines poster: the same treatment.
- SVD talk (AIMS Ghana, 2023): no link.
- AKED: listed under Research, not Outputs, as "Ongoing work with Grady B.
  Wright".

The **one sentence of context** for the residual-corrected poster needs
Desmond's wording, because the current site has no description of that method.
I won't write one.

### Research page

Keep the current sections (kernel approximation and operator learning, AKED,
polyharmonic splines, emerging directions, computational practice). **Remove
the "Cross-grid generalization" section.** Desmond decides whether the
residual-corrected frame kernel method gets its own section, and he writes
that text.

### Teaching & service page (new)

These are CV facts only, grouped under Teaching, Leadership, Mentoring and
Industry. Use the CV wording and numbers exactly: "approximately 3,000",
"approximately 200", "95% accuracy on the evaluation set".

### Clean-up
- Delete `_data/comments/`. It holds 2016 Jekyll theme demo data that isn't
  Desmond's.
- Footer: "© 2026 Desmond Kofi Boateng · Last updated <date of build>".
- `MAINTENANCE.md` and `README.md`: update the file table for `news.yml` and
  the new page.

## 6. Left to the builder

- Exact colour values, as long as they pass AA in both themes.
- Icons in the top bar: inline SVG or text. No icon font download.
- Whether the theme toggle is a button with `aria-pressed` or a switch. It
  must work by keyboard and have a label.

## 7. Still needed from Desmond (does not block starting)

1. The PDF (or PNG) files for both posters.
2. One sentence describing the residual-corrected frame kernel method, for the
   Outputs page. Optionally, a short Research-page section on it.
3. Updating his CV source: remove the cross-grid poster and add the
   residual-corrected one. Then the new PDF replaces
   `assets/files/desmond_boateng_CV.pdf`.

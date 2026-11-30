# Website redesign — design options

Status: **Desmond chose Option B ("Welcome + explore hub")** on 2026-11-30,
over my recommendation of A. Open questions at the bottom still need answers
before building. Nothing has been built yet.

Visual previews of all three options: `docs/design-options/options.html`
(open it in a browser). The previews use only facts already on your CV.

---

## 1. What I looked at

| Site | Built with | What it does |
| --- | --- | --- |
| [laurendelong21.github.io](https://laurendelong21.github.io/) | GitHub Pages | A profile card (photo, name, "PhD Candidate in AI", Show Contacts button) sits above a tabbed panel: About, Resume, Service, Blog. The About tab has a short intro, then **News & Announcements**, then **"In a nutshell: what I'm doing"**, which is a set of icon cards, one per project. Dark, rounded cards. |
| [cecibaldoni.github.io](https://cecibaldoni.github.io/) | Quarto, GitHub Pages | Warm off-white background, monospace type, a top nav bar. A friendly first-person welcome next to a photo, then an "explore" hub that links to About, Illustrations, Open Science, Projects, Talks and Workshops, Publications, Media and Blog. It won Best Interactive Website in the 2025 Best Personal Academic Websites contest. |
| [megmindlin.com](https://www.megmindlin.com/) | Squarespace | A black, full-screen title with a three-word positioning line ("Scientist. Artist. Photographer."). Below it is one long page of narrative sections (her path into science, research, science communication, art and science), then the CV and a contact form. |
| [scilio.app — PhD student websites](https://www.scilio.app/examples/phd-student-websites) | — | A critique of six PhD sites, including the three above. Its rules are listed in §2. |

## 2. Rules every option follows (from the Scilio review)

1. **Show the work, don't describe it.** Every research item gets something a
   reader can open: a figure, poster PDF, slides, code or preprint. Scilio's
   test is "whether there is anything to open".
2. **Keep your publication and output list on your own site.** Don't send
   readers to Google Scholar instead, which Scilio counts against the DeLong
   site. A short list is easy to present well, with a sentence of context and
   links for each item.
3. **Use dates.** Every news item is dated, and the footer shows "Last updated".
   Scilio calls dates "the honesty signal": a stale site undercuts the work.
4. **Say where you are now in the first line**, e.g. "PhD student in Computing
   at Boise State University, advised by Grady B. Wright". Scilio criticises
   the Mindlin site for not naming a current position.
5. **Include the academic handles a reader uses to verify you:** ORCID, Google
   Scholar, GitHub and a visible email address. Scilio flags missing ORCID and
   email on the Baldoni site.
6. **Choose one audience.** Committees want publications, venues and a CV.
   Industry wants projects, outcomes and plain English. Scilio says the
   "sites that read as confident picked an audience" (see Open question 1).
7. **Don't list "Manuscript in preparation" as an exhibit.** Scilio says
   "'Manuscript in preparation' is not" an exhibit. AKED gets a project
   description until a preprint or code is public.
8. **Make it outlast the degree.** Keep the site on GitHub Pages under
   `kofidesmondML`, not a university page. Show a personal email next to the
   `@u.boisestate.edu` address, because the university one expires at
   graduation.

These rules apply to the content. Each option below decides how the site looks
and how it's organised.

---

## 3. The three options

### Option A — "Profile card + tabs" (after Lauren DeLong)

```
┌──────────────────────────────────────────────┐
│ [photo]  Desmond Kofi Boateng                │
│          PhD student · Computing · Boise St. │  [Contacts ▾]
└──────────────────────────────────────────────┘
┌──────────────────────────────────────────────┐
│ About | Research | Outputs | CV | Notes      │  ← tabs
│──────────────────────────────────────────────│
│ About me  (3–4 sentences)                    │
│ News  (dated list, newest first)             │
│ In a nutshell: what I'm working on           │
│  ┌──────┐ ┌──────┐ ┌──────┐                  │
│  │ icon │ │ icon │ │ icon │  one card per    │
│  │ PHS  │ │ AKED │ │ grid │  research thread │
│  └──────┘ └──────┘ └──────┘                  │
└──────────────────────────────────────────────┘
```

- **Look:** rounded cards with a dark or light theme (your choice). One accent
  colour.
- **Strengths:** It's compact. The research cards give non-specialists a quick
  picture of your subfield, which is the part Scilio says is "worth stealing".
  News sits at the top, so the site looks active.
- **Weaknesses:** The tabs hide content. Each tab still needs its own URL so
  Google and people sharing links can reach it, so I'd build tabs as separate
  pages that look like tabs.
- **Best for:** academic readers such as advisors, committees and conference
  contacts.

### Option B — "Welcome + explore hub" (after Cecilia Baldoni)

```
 Desmond Kofi Boateng      About  Research  Outputs  Notes  CV   ⌂ ✉ ⌥
 ───────────────────────────────────────────────────────────────────────
 Desmond Kofi Boateng
 ┌────────┐  Welcome! I'm a PhD student in Computing at Boise State…
 │ photo  │  (short first-person paragraph, warm tone)
 └────────┘
 Explore
 ┌───────────┐ ┌───────────┐ ┌───────────┐
 │ Research  │ │ Outputs   │ │ Software  │
 ├───────────┤ ├───────────┤ ├───────────┤
 │ Notes     │ │ Teaching &│ │ Contact   │
 │           │ │ service   │ │           │
 └───────────┘ └───────────┘ └───────────┘
```

- **Look:** warm off-white paper colour, monospace headings, a sticky top bar
  with icon links.
- **Strengths:** It's the most personal option, and it has room for the
  non-research parts of your record (ISA president, ASBSU senator,
  MeetMentors). The Research Notes fit its blog style.
- **Weaknesses:** It's less formal. I won't copy her interactive city
  illustration. If you want an interactive element, it would be something of
  your own, such as a small kernel-interpolation demo, which is extra work.
- **Best for:** a mixed audience, if you want the site to show who you are as
  well as your research.

### Option C — "Statement + story" (after Meg Mindlin)

```
 ███████████████████████████████████████████████████
 █                                                 █
 █            DESMOND KOFI BOATENG                 █
 █   ─────────────────────────────────────────     █
 █   [three-word positioning line — your words]    █
 █                                                 █
 ███████████████████████████████████████████████████
  PATH      Accra → Kigali → Boise (BA · MSc · PhD)
  RESEARCH  kernel methods · operator learning · PDEs
  OUTPUTS   posters & talks, each with a figure
  SERVICE   ISA · ASBSU · MeetMentors
  CV · CONTACT
```

- **Look:** a black or deep-navy hero with large serif type, then one long
  page of sections.
- **Strengths:** It makes the strongest first impression and tells your path
  (Ghana → AIMS Rwanda → Boise) as a story.
- **Weaknesses:** Everything is on one long page, so it's hard to link
  straight to your research. Scilio's main criticism of this site is that it
  has no on-site research record. I'd fix that by adding an Outputs section
  with figures, but the design still favours story over record.
- **Best for:** outreach and visibility, or an industry-leaning audience.

### My recommendation

I recommend **Option A**, with B's warm light palette available if you dislike
dark themes. A is the closest fit for a third-year PhD student whose main
readers are academic. Its research cards solve the "what is operator learning?"
problem, and its News list makes your recent record visible: SIAM MDS 2026,
BIRS 2026, URSSI 2026 and the travel grants. A and B both fit the current
Jekyll setup without new tooling. C fits too, but its best feature, the story,
matters less for your likely readers.

---

## 4a. Answers so far (2026-11-30)

- **Option:** B — Welcome + explore hub.
- **Audience:** both, academia first. The research record leads, and projects
  and skills get their own tile.
- **SIAM MDS 2026 (corrected):** Desmond did **not** present "Cross-Grid
  Generalization for Some Operator Learning Frameworks". He presented a poster
  titled "Residual-Corrected Frame Kernel Method for Operator Learning".
  Confirmed: authors Desmond Kofi Boateng and Grady B. Wright; SIAM Conference
  on Mathematics of Data Science, Salt Lake City, Utah, Nov. 16–20, 2026.
- **Cross-grid poster:** remove it from the site entirely. Desmond needs to fix
  the CV source separately.
- **Email:** university address only (`desmondboateng@u.boisestate.edu`).
- **Teaching & service tile includes:** ISA President and ASBSU Graduate
  College Senator (2025–2026), MeetMentors, the MATH 307 and MATH 475/575 TA
  work, and the Cape Wesley ML Engineer role.
- **Still to answer:** questions 3, 4, 5, 7, 9, 10 and 11 below (BIRS,
  exhibits, ORCID, welcome wording, W2 work, photo, theme).

## 4. Open questions for Desmond (needed before building)

I won't fill these in myself. Every fact on the site will come from your CV or
from your answers here.

1. **Audience:** after the PhD (expected Dec. 2028), are you aiming at
   academia (postdoc or faculty), industry (ML or scientific computing), or
   both? This decides whether outputs or projects lead.
2. **SIAM MDS 2026 (Nov. 16–20) has already happened.** Did you present the
   poster? If so, the site should say "Poster" instead of "Accepted poster".
   Can you share the poster PDF or one figure from it?
3. **BIRS workshop (Sept. 13–18, 2026):** did you attend? Should it appear as
   a dated news item?
4. **Exhibits:** which of these exist and can be public?
   - Polyharmonic splines poster (PDF or figure)
   - Cross-grid poster (PDF or figure)
   - AKED: arXiv preprint or public code? If neither, it stays as a
     description only.
   - SVD compression talk slides (AIMS Ghana, 2023)
5. **ORCID iD:** do you have one? If so, what is it?
6. **Email:** should the site show `desmondboateng@u.boisestate.edu`, a
   personal address, or both?
7. **Positioning line** (used heavily in Option C, lightly in A and B): which
   three or four words describe you? I won't invent this.
8. **Service and leadership:** should the site include ISA President, ASBSU
   Graduate College Senator and MeetMentors? Should it include the Cape Wesley
   ML engineer role and the MATH 307 / MATH 475/575 TA work?
9. **Graph-wavelet W2 transform work** (on your CV): can it be public, and in
   how much detail?
10. **Photo:** keep `assets/images/desmond-kofi-boateng.jpg`, or use a new one?
11. **Theme:** dark, light, or both with a toggle?

## 5. Fact-check notes on the current site

- `_data/outputs.yml` and `index.html` still say "Accepted poster" for SIAM
  MDS 2026, but the meeting ended Nov. 20, 2026.
- `_pages/outputs.html` lists BIRS (Sept. 2026) and URSSI (June 2026) without
  dates relative to today. Both are now in the past, so I'll list them as
  dated news items.
- `_data/comments/` holds comments from a 2016 Jekyll theme demo
  (`welcome-to-jekyll` etc.). They aren't yours, so I'll delete them in the
  rebuild unless you want them kept.

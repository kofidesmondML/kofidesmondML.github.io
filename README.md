# Desmond Kofi Boateng — research portfolio

Minimal academic website for Desmond Kofi Boateng, a PhD student in Computing
at Boise State University working on computational mathematics, kernel
approximation, scientific machine learning, operator learning, and numerical
PDEs. The layout is a warm "welcome + explore" design with a light and dark theme.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

## Update the website

- Edit homepage copy in `index.html`; add dated news items to the top of `_data/news.yml`.
- Edit research descriptions in `_pages/research.html`.
- Add or update software projects in `_data/projects.yml`.
- Add posters and talks in `_data/outputs.yml`. To link a poster, put the PDF in
  `assets/files/` and set `file: /assets/files/<name>.pdf` on that entry.
- Edit teaching, leadership, and service in `_pages/teaching-service.html`.
- Add research-note metadata in `_data/notes.yml`, then create the corresponding
  page in `_pages/`. A starter is available in `_drafts/research-note-template.html`.
- Replace `assets/files/desmond_boateng_CV.pdf` when the CV changes. Keep the
  filename unchanged so links do not break, and remove private contact details.

Before publishing, run:

```bash
npm run build
npm test
```

The production site is published from this repository with GitHub Pages.
See `MAINTENANCE.md` for the update cadence, publication checklist, and search
visibility plan.

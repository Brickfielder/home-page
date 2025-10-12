# Dr. Marco Mion — Home Page (GitHub Pages /docs)

Minimal, accessible, and fast personal homepage. Production file is `/docs/index.html`.
No frameworks. One Google Font max. Soft coral accent `#ff7a6e`. WCAG AA.

## Project goals
- Hero-first layout with dark overlay and readable text on any photo.
- Clear sections (fixed order): About → Research & Ongoing Projects → Publications → Ideas & Other Projects → Talks & Media → Footer.
- Minimal JS: current year + mobile menu only. No analytics, no cookie banners.

## Structure
.
├─ README.md
├─ PROMPT.md                 # “Contract” for Codex edits
├─ DESIGN_GUIDE.md           # Design tokens, components, spacing, copy rules
├─ .editorconfig
├─ .prettierrc.json
├─ .stylelintrc.json
├─ .github/
│  ├─ CODEOWNERS
│  └─ pull_request_template.md
└─ docs/
   ├─ index.html
   ├─ kitchen-sink.html      # Visual baseline for regression-by-eyeball
   ├─ assets/
   │  ├─ SurviveAndThrive-2600.jpg
   │  ├─ favicon.svg
   │  └─ social-card.jpg     # Optional OG/Twitter
   ├─ manifest.webmanifest
   ├─ robots.txt
   └─ sitemap.xml

## GitHub Pages
- Settings → Pages → “Deploy from branch”: `main`, folder `/docs`.

## Editing
- Edit `docs/index.html` only for structure/copy.
- Respect tokens in `DESIGN_GUIDE.md`. If tokens change, reflect them inside the `<style>` of `index.html`.
- Keep section order and headings logical (h1 → h2 → h3).

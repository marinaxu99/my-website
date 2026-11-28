# Marina Mingnan Xu — personal archive

Static personal website (marinamingnanxu.com): design, clay, and film. Plain HTML/CSS with one small script. No build step.

## Pages

- `index.html` — hero, selected work carousel, the full index, lab teaser.
- `lab.html`, `about.html`, `contact.html`.
- Project pages, in index order: `arki-pictures.html`, `wrap-sheet.html`, `nan-typeface.html`, `nan-studio.html` (clay practice), `sous-chef.html`, `everyday-gourmet.html`.
- Redirects for old URLs: `gateway.html`, `claystory.html`, `arki_main.html`, `handwritten-type.html`.

## Files

- `css/base.css` (shared, includes the font faces), `home.css`, `pages.css`, `project.css`, `project-collages.css`.
- `scripts/spotlight.js` — home carousel and the scroll focus effect. The blur only applies when JavaScript runs (`html.js`).
- `fonts/` — self-hosted Space Grotesk and Space Mono (no Google Fonts, so pages also load in mainland China).
- `assets/` — images (WebP where possible, aim for ~200 KB or less) and the Everyday Gourmet PDF.

## Adding a project

Update every place together: the spotlight panel (if it's a highlight), the index row, "Archive entry 0X / 0N" on each project page, the "Next in the archive" chain, and the "All projects / 0N" count on the home page.

## Preview

Run `python3 -m http.server 8000` in this folder and open http://localhost:8000.

# AGENTS.md

## Repo shape
- Static personal portfolio published via GitHub Pages from the repo root; there is no build step, package manager, tests, or CI. Edit `index.html` directly and verify by opening it in a browser.
- `index.html` is fully self-contained: inline `<style>`, inline `<script>`, inline SVG, and Google Fonts via CDN. Keep it that way—do not introduce bundlers or external local assets without reason.
- `README.md` contains only the repo title.

## Content conventions
- All visible copy, comments, and UI labels are in Brazilian Portuguese (`lang="pt-BR"`). Keep additions in pt-BR.
- Maintain the existing design tokens in `:root` (`--azul`, `--paper`, `--ink`, etc.) and the CSS class structure rather than adding ad-hoc styles.
- SEO/social metadata (`<meta>`, JSON-LD Person, canonical URL `https://pedro-resende.dev.br/`, contact links) lives at the top of `index.html`; update it alongside any identity/contact changes.

## Gotchas
- `googleaff1b427630297d0.html` is a Google site-verification file at the root; do not delete or edit it.
- `index.html` links to `./curriculo.pdf`, but that file is not in the repo; don't assume it exists locally.
- GitHub Pages serves the root as-is, so keep asset/link paths relative to the site root.

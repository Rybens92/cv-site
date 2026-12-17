# cv-site — Korneliusz Rybakowski

One-page CV/portfolio (EN + PL), variant **A · Editorial**, pixel avatar **B**.

## Files

- `index.html` — the whole site (CSS + JS inline; fonts from Google Fonts).
- `assets/avatar_512.png` — pixel avatar used in hero (64×64 master, ×8 nearest).
- `assets/favicon16.png`, `assets/favicon32.png`, `assets/avatar_192.png` (apple-touch)
- `assets/og-image.png` — 1200×630 social preview.

## Language

- Default: `navigator.language` → `pl` if it starts with `pl`, else `en`; the choice is stored in `localStorage` (`cvLang`).
- Toggle: the EN / PL buttons in the sticky top strip. Both texts live in `index.html`
  in `<div class="lang en">` and `<div class="lang pl">` — edit both.

## Publish (GitHub Pages)

1. GitHub → new **public** repo `cv` (no README needed).
2. `git init && git add . && git commit -m "cv site" && git push -u origin main` (or upload the two items via the web UI).
3. Settings → Pages → Source: `Deploy from a branch` → `main` → `/ (root)` → Save.
4. Site: https://rybens92.github.io/cv-site/

`index.html` already points `canonical`, `og:url` and `og:image` at `https://rybens92.github.io/cv-site/…`.
If the repo name or domain changes, update those four URLs in `<head>`.

## Print → PDF

The footer has a „print / PDF” link (`window.print()`); a minimal `@media print` style hides
the language switch and decorations. Print to PDF from the browser: keep „background graphics” on.

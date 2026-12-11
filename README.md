# Serac Air India — redesigned website

Static HTML/CSS/JS. Open `index.html`, or run `python -m http.server 8000` in this folder.

- `index.html` – page structure and all company/product copy
- `styles.css` – the single stylesheet (the old duplicate `style.css` was removed)
- `script.js` – animated gauge ticks, mobile menu, product filters, quote-form email handoff

Notes
- The hero gauge, product icons and ring-main diagrams are inline SVG, so no image files are needed.
- The corporate video is a marked placeholder; swap `.frame` for a video/iframe when a file or URL is available.
- The quote form opens an email draft to seracairindia@gmail.com. Connect a form backend before launch.
- Google Fonts (Archivo, IBM Plex Sans) load online with system fallbacks.

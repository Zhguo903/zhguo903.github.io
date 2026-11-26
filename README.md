# Zihan Guo — Personal Website

Live site: https://zhguo903.github.io/

A bilingual personal portfolio with research, projects, education, experience and a downloadable CV. Built with HTML, CSS and JavaScript.

## Local preview

Run `python3 -m http.server 4173` from this directory, then open http://localhost:4173.

## Update and publish

Edit the files in this repository and push to `main`. GitHub Pages publishes directly from the repository root; `.nojekyll` keeps the static files unchanged.

- `index.html`: page content and links.
- `translations.js` and `i18n.js`: Chinese translations and language switching.
- `app.js` and `motion.js`: interactions and animation.
- `styles.css` and `motion.css`: layout and styling.
- `assets/`: portrait, project figures, English CV (`GZH_CV.pdf`) and Chinese CV (`GZH_CV_ZH.pdf`).

When replacing an asset, update its URL version in `index.html` to avoid stale browser caches. Keep both language versions aligned.

The three CV links follow the selected website language, including a saved language preference on reload. English opens `assets/GZH_CV.pdf`; Chinese opens `assets/GZH_CV_ZH.pdf`. The contact download uses `Zihan_Guo_CV.pdf` in English and `郭子涵_中文版CV.pdf` in Chinese.

To update either CV, replace its PDF without modifying the document. Compute its SHA-256 hash and use the first 10 characters for that language's `cvFiles.href` cache query in `i18n.js`. If replacing the English PDF, also update the three English fallback URLs in `index.html`. After editing `i18n.js`, update its script URL in `index.html` with the first 10 characters of the script's SHA-256 hash. Preserve `data-cv-link` on all three CV anchors; JavaScript updates their URL and language together.

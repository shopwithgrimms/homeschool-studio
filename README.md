# Homeschool Studio

A browser-based homeschool workspace with student and teacher modes, courses, schedules, textbooks, assignments, and records.

## Run locally

Open `index.html` in a browser for a quick preview. To use the installable offline features, serve the folder with a local web server or use an HTTPS host such as GitHub Pages.

For example, with Python installed, run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Files

- `index.html` contains the app, styles, and scripts.
- `manifest.webmanifest` and the PNG icons provide installation details.
- `sw.js` caches the app for offline use after the first visit over HTTPS or localhost.

The app stores data in the browser. Export backups from Settings before clearing browser data. Google Fonts are optional and require an internet connection.

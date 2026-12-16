# Suburani — Latin Book 1 — Practice

Version 2.1.0. Independent practice tool, not an official assessment.

## Deploy
Copy index.html, style.css, app.js and the entire data/ directory into the root of the existing GitHub Pages repository. Commit them together. Keep the same Pages URL to retain browser score history. No build or backend required. For local testing run `python3 -m http.server 8000` in this directory and open http://localhost:8000/. Direct file opening is not supported by JSON fetch in many browsers.

## Data
- chapters.json: ordered chapter names
- vocabulary.json: chapter groups and accepted English meanings
- grammar.json: authored questions and verb generation data
- translations.json: original sentence exercises
- culture.json: culture questions

Keep existing chapter and entry ordering if editing content: question IDs are positional in the current generator, and reordering or inserting questions may change saved missed-question references.

## Privacy
The application does not transmit scores, answers or missed questions. It retains the existing `suburani-v2-` localStorage keys. GitHub Pages serves static files; ordinary hosting access logs are separate from quiz progress.

## Changelog
- 2.1.0: split HTML, CSS, JavaScript and JSON; update title and version footer; report data loading errors. No intended question or grading changes.

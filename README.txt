
# Medi Journey — Static Website (GitHub Pages ready)

This is a responsive static website template built in Bondi Pathshala style.
It expects data in `data/responses.json`.

## How to use with your Google Form data (recommended, manual)
1. Open your Google Form -> Responses -> click the green Sheets icon to create a Google Sheet containing responses.
2. In Google Sheets -> File -> Download -> `Comma-separated values (.csv)`.
3. Convert the downloaded CSV to JSON compatible with this template.
   - Each object should have: `name`, `qualification`, `role`, `photo`.
   - `photo` can be a relative path inside `assets/` (e.g. `assets/person1.jpg`) or an external URL.
4. Replace `data/responses.json` with your converted JSON.
5. Put any photos into `assets/` and update `photo` paths in the JSON.
6. Upload the whole folder to a GitHub repository and enable GitHub Pages (branch: main / docs / gh-pages — set in repo settings).

## Files
- index.html — main page
- css/style.css — styles
- js/main.js — loads `data/responses.json` and populates the page
- assets/hero.png — hero image (from your uploaded image)
- data/responses.json — sample data

## Notes about automation
Automating direct fetch from Google Forms requires using Google Sheets API and credentials (OAuth/service account). For security reasons we did not embed keys. If you want, I can:
- provide a node/python script that uses a public Google Sheet (if you publish it) to fetch responses automatically.
- or help convert your CSV to the needed JSON format.


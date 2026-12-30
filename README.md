# Concrete Plus · Portfolio Hub

A single-file dashboard for the Concrete Plus project portfolio. Layout, styles and logic all live in one HTML file, so it runs from a double-click with no server, build step or install.

## Open it

- **Online:** this repo's GitHub Pages site
- **Offline:** download `index.html` and open it in Chrome or Edge

## What it does

- You upload an Excel workbook (`.xlsx` / `.xls`) and the dashboard is built in the browser. The file is parsed locally and is not uploaded anywhere.
- Portfolio value by manager, sector and status, plus project-level progress, planned vs actual, risk scoring, reports and PDF export.
- A Data check panel lists what was read from the workbook, which columns it could not find, and any cells it could not read as a date, a percentage or a number.
- "Protected copy" exports a password-protected version of the page: the exported file asks for the password before it renders anything, and contains no data until a workbook is loaded.

## Notes

- Needs an internet connection: three libraries load from cdnjs (SheetJS, ECharts, qrcodejs).
- No workbook, client or project data is stored in this repository. The page ships empty and opens on the upload screen.

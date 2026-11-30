# GWF Quality Notifications

Internal application for digitizing the `DL05-F0987 - Quality Notification` form.

The application includes form entry, PDF export, local accounts, review and
image-based signatures, SQLite persistence, and shared tracking tables.
See the [architecture and operational concept](docs/architecture-and-operations.md)
for the end-to-end workflow, deployment proposal, access limitations, and
work required before production.

## Stack

- React + Vite
- `@react-pdf/renderer` — PDF built directly from JSX components (not
  html2canvas/screenshot)
- Node.js + Express, SQLite via `node:sqlite`, and ExcelJS

## Structure

- `src/App.jsx` - landing page ("Fill out the form"), hash routing, EN/DE switch
- `src/i18n.jsx` - dictionary + React context (UI only; the PDF is never translated)
- `src/components/FormPage.jsx` - form for sections 1-7, live preview, download
- `src/pdf/QualityNotificationPdf.jsx` - the PDF document (data-driven, used for preview *and* download)
- `src/pdf/geometry.js` - all measured template geometry (pt), one source of truth
- `src/pdf/primitives.jsx`, `src/pdf/sections/*` - cells, rows, checkboxes, one component per section
- `public/fonts` - Arimo (metric-compatible with Arial), loaded locally
- `tools/` - verification: `render.mjs` (render scenarios in node), `extract2.py` (geometry of the
  original), `compare.py` / `diff.py` / `boxes2.py` (numeric + image diff against the original PDF)
- `docs/samples/` - rendered test scenarios (empty / long text / images)

## Running

```bash
npm install
npm run dev      # preview at http://localhost:5173
npm run build    # production build into dist/
npm run dev:full # API (:3001) + Vite with /api proxy in one command (Ctrl+C stops both)
```

## Generating the PDF without a browser (for testing)

```powershell
npm run test:pdf
```

This renders the empty scenario to `.work/out-empty.pdf`.

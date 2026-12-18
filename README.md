# Chennai Company Radar (`chennai.radar`)

A minimal, editorial-style web directory for exploring companies and role tracks across Chennai's major IT parks, modeled after [knok.work](https://knok.work/).

Everything runs inside a single `index.html` file with no build step, backend, or external database required.

---

## Features

- **Top Navigation Bar:** Features the pulsing `chennai.radar` logo, tab switching (`Company Radar`, `Browse Roles`, `My Workspace`), and a live badge showing your total saved items.
- **Chennai IT Parks Dataset:** Covers 13 IT parks and clusters across five major corridors:
  - OMR
  - Guindy
  - Porur / Manapakkam
  - Ambattur
  - GST Road
- **Filtering & View Modes:**
  - Quick-jump park pills
  - Keyword search
  - Corridor and sector dropdown filters
  - **Saved only** toggle
  - Toggle between **Cards Grid** and **Compact Table** views
- **Slide-Over Detail Drawer:** Click any company to view its overview, IT park address, a direct Google Careers search link, one-click role bookmarking, and personal notes that autosave to `localStorage`.
- **My Workspace & CSV Export:** Track application statuses (`Saved`, `Applied`, `Interviewing`, `Offer`), manage notes across saved companies/roles, and export your tracker as a `.csv` file.

---

## Getting Started

1. Place `index.html` in a local folder.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Firefox, Safari).
   - *Optional:* Serve it locally if you prefer using a dev server:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

---

## Project Structure

```text
.
├── index.html   # Single-file application (layout, styles, dataset, and logic)
└── README.md    # Project documentation
```

---

## Data & Persistence

- **Company & Role Data:** The directory includes a built-in dataset of Chennai IT parks, companies, and sample role tracks embedded directly in `index.html`.
- **Saved State & Notes:** Bookmarks, application statuses, and notes are stored locally in your browser via `localStorage`. Clearing your browser's site data will reset your workspace, so use the **CSV export** option to back up your list.

---

## Customization

To add or update companies, parks, or sample role tracks, open `index.html` and edit the embedded dataset object in the `<script>` section. Changes take effect immediately on refresh.

---

## Disclaimer

Company listings, park mappings, and sample role tracks are intended for personal research and job-hunt tracking. Always verify current openings and official application links on each company's careers portal.

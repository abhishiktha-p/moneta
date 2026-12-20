# Moneta

A single-file personal budget tracker and accounting cash ledger styled like green-bar fan-fold computer printout paper, complete with tractor-feed margins, running balances, category budgets, receipt previews, and PDF export. Built for Indian rupees (`₹`).

## Features

- **Transaction Ledger:** Log, edit, and delete income (`In`) and expense (`Out`) lines with dates, categories, and live running balances.
- **Monthly Category Budgets:** Set per-category limits (`Food`, `Housing`, `Transport`, `Bills`, `Fun`, `Other`), browse month by month, and see progress bars highlight near-limit (`>= 85%`) or exceeded spending.
- **Interactive Filtering & Sorting:** Filter by `All lines`, `Paid in`, or `Paid out`, search descriptions, sort by date or amount, and click the stacked category strip or legend to isolate a category.
- **Clear & Reset Controls with Undo:** Clear all ledger entries (`Clear`) or reset monthly category limits (`Reset limits`) with confirmation prompts and a 5-second toast **Undo** action.
- **Receipt Printout & PDF Export:** Open a thermal-style receipt modal for the currently filtered lines, print directly (`80mm` layout), or download a PDF via `jsPDF`.
- **Light / Dark Theme:** Follows system preference by default with a manual toggle persisted in `localStorage`.
- **Local Persistence:** Stores transactions, monthly limits, and theme choice in browser `localStorage` (`ledger_transactions`, `ledger_budgets`, `ledger_theme`) with no backend required.

## Tech Stack

- **Markup & Styling:** HTML5, CSS3 (CSS Grid, custom properties, responsive breakpoints, print media rules)
- **Logic:** Vanilla JavaScript (ES6+), `Intl.NumberFormat` (`en-IN` / `INR`), `localStorage`
- **Typography & Export:** Google Fonts (`IBM Plex Mono`, `Playfair Display`), `jsPDF` (v2.5.1 via CDN)

## Getting Started

Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No build step or package installation is required.

## Project Structure

```text
moneta/
├── index.html    # Complete standalone application (markup, styles, and client-side logic)
└── README.md     # Project documentation
```

## Notes & Limitations

- All data is stored locally in `localStorage` (`ledger_transactions`, `ledger_budgets`, `ledger_theme`); clearing site data or switching browsers/devices will not sync records automatically.
- External network access is required on first load for Google Fonts and `jsPDF` PDF downloads; receipt printing still works offline.
- Running balances and budget indicators reflect client-side entries only and do not connect to bank feeds or multi-user cloud backups.
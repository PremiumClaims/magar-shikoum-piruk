# magar-shikoum-piruk

Hebrew (RTL) price list and bill-of-quantities tool for property damage repair claims.
The whole app is one file: `magar-shikoum-piruk.html`. No build step, no package
manager, no test suite. `CODEGRAPH.md` describes the architecture and fix history
(its line numbers date from the first upload).

## Reading the file

Do not read it whole: it embeds React, ReactDOM and fonts as very long lines.
Locate symbols with a search, then read a narrow range.

- `DB_ITEMS` - static price items (most of the file)
- `CAT_LETTERS`, `CAT_SHORT`, `CAT_REFS` - per-chapter lookup tables
- `load` / `save` - `window.storage`, with `localStorage` fallback
- `App` - tabs: price DB, bill of quantities, printable report
- `AddForm` - add-item modal

## Rules

- Keep it a single self-contained file that makes no network requests.
- It is pre-compiled: write `React.createElement`, not JSX.
- A new chapter needs an entry in `CAT_LETTERS`, `CAT_SHORT` and `CAT_REFS`.
- A new item needs a unique `id`, `pMin <= pRef <= pMax`, and a price source (`src`).
- Rows with unit `%` are priced as a share of all non-`%` works, before VAT.
- VAT comes only from `proj.vatRate`. Never hardcode a rate.
- Claim total is `max(0, works + VAT - deductible)`.
- Do not change unit prices unless asked, and report every price changed.

## Verifying a change

Open the file in headless Chromium with Playwright (preinstalled in cloud
sessions), offline. Check for page errors, then add an item, reload, and open the
report tab. Confirm the totals by hand calculation.

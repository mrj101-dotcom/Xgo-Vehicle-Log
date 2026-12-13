# Xgo Vehicle Log — v100.0

A simple, private logbook for one demo vehicle: record trips, fuel and maintenance, and see the running totals at a glance.

## What it does
- Log a trip: date, from, to, distance (km), purpose (Work / Personal / Errand / Other), optional odometer at arrival
- Log fuel: date, litres, cost (AUD), optional odometer — price per litre is worked out live as you type
- Log maintenance: date, type (Service / Oil change / Tyres / Brakes / Repairs / Other), cost (AUD), optional note
- Totals: total km, trip count, total fuel litres and cost, fuel use (L/100 km), total maintenance cost, total spend (fuel + maintenance), plus average fuel price ($/L), fuel cost per km, current odometer and next service due
- Vehicle details: editable name, fuel type, starting odometer and service interval (km and months) — demo details only, no rego, VIN, owner or location
- Service reminder: next service due date and km remaining, worked out locally from the last Service entry and the service interval (on track / due soon / overdue)
- Monthly summary: trips, km, fuel, maintenance and spend grouped by month, with a km-per-month bar chart
- Find entries: search text, date range and purpose/type filters across all three tables; tap a column heading to sort
- Edit any entry (not just delete), with duplicate-trip and future-date checks, odometer sanity checks and an Undo for the last delete
- Download everything as one CSV (trips, fuel, maintenance, plus totals including avg $/L and odometer), or per-section CSVs (trips / fuel / maintenance)
- Import a CSV in the same format this app exports, and back up / restore everything as JSON — all files stay local, nothing is uploaded
- Print the log with a print-friendly stylesheet (forms and buttons hidden)
- Delete single entries, reset to the starter demo data, or clear all demo data
- Everything is saved in your browser only (localStorage) — nothing is sent anywhere, no account needed. Old v1 data is migrated automatically to the v100 store.

## What it is NOT
- Not a fleet manager and not a GPS tracker — it covers one vehicle only, and it records only what you type in.
- Not a tax or logbook-compliance tool — it is a simple demo record, not advice and not a substitute for a proper logbook. Keep your own proper records for tax purposes.
- It does not track you, share your entries, or connect to any service.

## Demo data only
The vehicle is called **Demo Ute** — a made-up name only. There is no real vehicle, rego, owner or personal location anywhere in this app, and the starter entries use example places (Demo Depot, Demo Town, Demo Beach). Replace the demo entries with your own if you use it for real, or clear them first.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`xgo-fleet-tracker` follows several demo vehicles on a map with live-style status; this one is a single-vehicle logbook — trips, fuel and maintenance with totals and CSV export. `xgo-recovery-tracker` is a personal health diary; this one is for a vehicle.

## Plan
1. Ship as a single-file HTML app (done — `index.html`).
2. Add a simple per-month summary and a printable one-page log (done in v100.0 — monthly summary with bar chart, and Print button with print stylesheet).
3. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price.

## Status
Local draft only. Not published, not on GitHub, not on Gumroad. Awaiting Joel's approval. Suggested GitHub repo name (private): `Xgo-Vehicle-Log`. Suggested Gumroad price if listed: US$19 (Joel to confirm).

## Changelog

### Milestone A — Core logbook depth (v2–v10)
- Editable vehicle details (name, fuel type, starting odometer, service interval in km and months) with validation; demo details only, no rego/VIN/owner/location.
- Optional odometer on trip and fuel entries, current-odometer stat (starting odometer + highest logged reading), and an odometer sanity check that flags readings below the starting odometer.
- Edit any trip, fuel or maintenance entry in place (form pre-fills, Save/Cancel), not just delete.
- Undo for the last delete, restoring the entry to its original position.

### Milestone B — Fuel & cost intelligence (v11–v25)
- Average fuel price ($/L), fuel cost per km and per-entry $/L column, with a live price-per-litre hint while typing a fuel entry.
- Fuel stats (average / cheapest / dearest $/L) in the test hook.
- Upper bounds on inputs (10,000 km per trip, 1,000 L fuel, $100,000 maintenance) so a typo can't silently wreck the totals.

### Milestone C — Maintenance & reminders (v26–v40)
- Service reminder card: next service due date from the last Service entry plus the service interval in months, km remaining from the interval in km, with on-track / due-soon (within 1 month or 1,000 km) / overdue states.
- Next-service stat tile showing the due date and km to go.

### Milestone D — Finding & understanding entries (v41–v55)
- Search, date-range and purpose/type filters across all three tables, with a clear-filters button and a match count.
- Sortable table columns (tap a heading; date defaults newest first, km/cost/litres ascending).
- Monthly summary table (trips, km, fuel litres/cost, maintenance cost, total spend per month) plus a pure-CSS km-per-month bar chart.

### Milestone E — Data safety: import, export & storage (v56–v70)
- Per-section CSV export (trips / fuel / maintenance) alongside the full CSV, which now also totals average $/L, cost/km and current odometer.
- CSV import in the same format the app exports (quoted commas handled), with valid rows added and bad/future-dated rows counted and skipped.
- JSON backup download and JSON restore, with shape and parse validation.
- Storage migrated to `xgoVehicleLogV100`; old `xgoVehicleLogV1` data is migrated automatically on first load, and corrupt/blocked storage falls back to the seed in memory instead of crashing.

### Milestone F — Validation & trust (v71–v85)
- Future dates rejected on all three forms (local Brisbane date, not UTC), duplicate-trip warning, and invalid-date checks.
- All user text is HTML-escaped when rendered, so a place or note can't inject markup.
- Print button with a print stylesheet that hides forms, buttons and the demo log and keeps tables intact.

### Milestone G — Phone, accessibility & polish (v86–v100)
- 375px phone layout: single-column forms, 2-column stats, full-width action buttons, smaller header, tighter table padding, narrower chart labels; tables scroll horizontally inside their cards instead of overflowing.
- `scrollIntoView` calls guarded so edit buttons work even where the method is unavailable.
- Honest limits kept throughout: demo-only badge, local-only privacy note, and an explicit "Not tax advice and not a logbook-compliance tool" footer line.
- Version bumped to v100.0 in the title, header, footer and the `__xgoVehicleLog.version` test hook; no v1.2 strings remain.
- v1.2 (13 Dec 2026): Peak Performance upgrade — all DOM refs cached once at init; adding/deleting an entry re-renders only its own table plus the totals (was all 3 tables + totals every time); CSV export sorts each list once and reuses it; default dates now use the local Brisbane date instead of UTC toISOString (could show yesterday); cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG icon, tabular numbers, 44px touch targets and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging local add/delete/export/reset/clear actions. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.

## Tests
- `node --check` passed on the extracted script.
- Re-tested after v1.1 (13 Dec 2026): 20/20 pass, 0 errors — including demo-log start/cap/clear, add trip/fuel/maintenance logging, delete, CSV, validation, clear-all/reset.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 16/16 pass, 0 errors — including seed totals (105.5 km, $130.40 fuel, $165.00 maintenance, $295.40 total, 68.7 L/100 km), local-today default dates, add trip/fuel/maintenance, validation rejection, delegated delete, CSV, synchronous localStorage persistence, reset and clear-all.
- jsdom functional tests passed 23/23: seed totals (105.5 km, $130.40 fuel, $165.00 maintenance, $295.40 total spend, 68.7 L/100 km), add trip, add fuel, add maintenance, delete entry, CSV export contents, validation rejection, localStorage persistence, clear-all and reset-to-demo.
- Re-tested after v100.0 upgrade (13 Dec 2026): **70/70 pass, 0 errors** (jsdom, `/tmp/vehicle-v100-test.js`) — including seed totals unchanged (105.5 km, $130.40 fuel, $165.00 maintenance, $295.40 total, 68.7 L/100 km, odometer 12,106 km), fuel stats (avg ~$1.80/L, cost/km ~$1.24), service reminder (due 2027-12-05, 9,894.5 km to go), monthly summary (Dec 2026), add/edit/delete/undo, future-date and duplicate rejection, search/date/purpose filters, km sort, full + per-section CSV, CSV import (adds valid, skips bad, escapes commas), JSON backup/restore (incl. bad-shape and invalid-JSON rejection), vehicle-profile edit, v100 localStorage key, legacy v1 migration, XSS escaping, demo-log cap/clear, reset, 375px media query, print stylesheet, viewport meta and not-tax-advice wording.
- Phone (375px) layout verified by CSS audit only — no headless browser was available in this session for a screenshot: single-column forms, 2-column stats, full-width buttons and horizontally scrolling tables are all in the ≤480px rules, and the only fixed widths are `max-width` containers (1100px page, 680px header text) that shrink. A live phone check is still worth doing before any publish.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.

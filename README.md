# Xgo Vehicle Log — v1.2

A simple, private logbook for one demo vehicle: record trips, fuel and maintenance, and see the running totals at a glance.

## What it does
- Log a trip: date, from, to, distance (km), purpose (Work / Personal / Errand / Other)
- Log fuel: date, litres, cost (AUD)
- Log maintenance: date, type (Service / Oil change / Tyres / Brakes / Repairs / Other), cost (AUD), optional note
- Totals: total km, trip count, total fuel litres and cost, fuel use (L/100 km), total maintenance cost, and total spend (fuel + maintenance)
- Delete single entries, reset to the starter demo data, or clear all demo data
- Download everything as one CSV (trips, fuel, maintenance, plus totals)
- Everything is saved in your browser only (localStorage) — nothing is sent anywhere, no account needed

## What it is NOT
- Not a fleet manager and not a GPS tracker — it covers one vehicle only, and it records only what you type in.
- Not a tax or logbook-compliance tool — it is a simple demo record, not advice and not a substitute for a proper logbook.
- It does not track you, share your entries, or connect to any service.

## Demo data only
The vehicle is called **Demo Ute** — a made-up name only. There is no real vehicle, rego, owner or personal location anywhere in this app, and the starter entries use example places (Demo Depot, Demo Town, Demo Beach). Replace the demo entries with your own if you use it for real, or clear them first.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`xgo-fleet-tracker` follows several demo vehicles on a map with live-style status; this one is a single-vehicle logbook — trips, fuel and maintenance with totals and CSV export. `xgo-recovery-tracker` is a personal health diary; this one is for a vehicle.

## Plan
1. Ship as a single-file HTML app (done — `index.html`).
2. Add a simple per-month summary and a printable one-page log.
3. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price.

## Status
Local draft only. Not published, not on GitHub, not on Gumroad. Awaiting Joel's approval. Suggested GitHub repo name (private): `Xgo-Vehicle-Log`. Suggested Gumroad price if listed: US$19 (Joel to confirm).


## Changelog
- v1.2 (13 Dec 2026): Peak Performance upgrade — all DOM refs cached once at init; adding/deleting an entry re-renders only its own table plus the totals (was all 3 tables + totals every time); CSV export sorts each list once and reuses it; default dates now use the local Brisbane date instead of UTC toISOString (could show yesterday); cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG icon, tabular numbers, 44px touch targets and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging local add/delete/export/reset/clear actions. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.

## Tests
- `node --check` passed on the extracted script.
- Re-tested after v1.1 (13 Dec 2026): 20/20 pass, 0 errors — including demo-log start/cap/clear, add trip/fuel/maintenance logging, delete, CSV, validation, clear-all/reset.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 16/16 pass, 0 errors — including seed totals (105.5 km, $130.40 fuel, $165.00 maintenance, $295.40 total, 68.7 L/100 km), local-today default dates, add trip/fuel/maintenance, validation rejection, delegated delete, CSV, synchronous localStorage persistence, reset and clear-all.
- jsdom functional tests passed 23/23: seed totals (105.5 km, $130.40 fuel, $165.00 maintenance, $295.40 total spend, 68.7 L/100 km), add trip, add fuel, add maintenance, delete entry, CSV export contents, validation rejection, localStorage persistence, clear-all and reset-to-demo.

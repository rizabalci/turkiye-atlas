# Türkiye Atlas

An interactive guide to 85 of the best places to visit in Turkey. Filter by region, interest, season and price level, see the local food and a surprising fact for every spot, and build a shortlist with a rough trip budget.

**Live:** https://rizabalci.github.io/turkiye-atlas/

## Features

- 85 destinations across 6 regions: Istanbul and Marmara, the Aegean, the Mediterranean, Cappadocia and Central Anatolia, the Black Sea, and Eastern and Southeastern Anatolia
- Filter by region, interest, best season and price level, plus full-text search across names, food and facts
- Grid view and a coordinate map view that highlights matches live
- Local food to try at each place, the real signature dishes
- Rough 2026 costs: a price level, a casual-meal range and a per-person daily figure, with a note that Turkish citizens pay far less with a Müzekart
- A "Did you know?" fact for every place, written for someone who already knows the basics
- A "My Trip" shortlist that totals the days and a ballpark budget and copies out as plain text
- A "Surprise me" button that opens a random place, respecting any active filters

## Run it

This is a single static HTML file with no build step, no dependencies and no API keys.

- Open `index.html` in any browser, or
- Serve it locally: `python3 -m http.server` then open http://localhost:8000

## Tech

Plain HTML, CSS and JavaScript. The only external request is to Google Fonts. All destination data is embedded in the file. No tracking, no backend, no API calls.

## Notes

Prices are rough mid-range estimates per person for 2026 and the lira moves fast, so treat them as a guide rather than a quote. The shortlist is held in memory and resets when you refresh the page.

## License

Released under the MIT License. See [LICENSE](LICENSE).

Built by Riza Balci.

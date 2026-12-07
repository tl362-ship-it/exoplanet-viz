# Exoplanet Explorer — 系外行星数据可视化

Every confirmed exoplanet humanity has found, in one page. Built for
**MLH Global Hack Week: Open Source Week (Dec 4–10, 2026)**.

## What it shows

- **6,476 confirmed exoplanets** around 4,868 host stars, discovered 1992–2026
- Discoveries per year (bar chart) — the Kepler mission spike is hard to miss
- Discovery methods (donut chart) — Transit, Radial Velocity, Microlensing, Imaging…
- An interactive scatter plot: planet radius vs. orbital period (log–log, 4,808 worlds),
  filterable by discovery method, hover any dot for its name
- A table of 12 famous worlds — 51 Peg b, TRAPPIST-1 e/f/g, Proxima Centauri b,
  Kepler-452 b and more

## Data

NASA Exoplanet Archive, Planetary Systems table (`ps`, `default_flag = 1`),
downloaded 2026-12-07. Counts reflect the archive on that date and grow as new
planets are confirmed. Processed data lives in `data.json`; the raw download is
not committed (re-run the query to refresh).

## Run it

Open `index.html` in any browser — no build step, no server, no dependencies.
Or serve it: `python3 -m http.server` and visit `http://localhost:8000`.

## License

MIT — see `LICENSE`.

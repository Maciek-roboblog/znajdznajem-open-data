# znajdznajem-open-data

**Open data rental market snapshots for Poland.**  
Published weekly from 10 monitored rental sources and channels by [znajdznajem.pl](https://znajdznajem.pl). 21 cities.

Data under [CC BY 4.0](LICENSE-DATA) (attribution required), code under MIT — free to cite, fork, embed, analyze. See [License](#license).

## Content

- `reports/YYYY-MM/` — archived monthly snapshots per city (markdown + full JSON: districts, rooms, sources, price distribution), copied from the app's report archive; not an average of every offer observed during that month
- `data/weekly/YYYY-WNN/` — weekly snapshots: `city-stats.csv`, `<city>.json` (one row per city), `raw/<city>.json` (full report payload)
- `data/latest/` — always-current snapshot (overwritten weekly)
- `methodology.md` — how the data is collected, what counts as an "active offer", refresh cadence
- `scripts/publish.py` — the publisher (stdlib Python, runs from cron on the znajdznajem server)

## For journalists / bloggers

- **Cite freely.** Data is CC BY 4.0 — credit the source, e.g. `Źródło: znajdznajem.pl, CC BY 4.0`. See [License](#license).
- **Press contact**: see `PRESS.md`.
- **Charts**: raw data is in CSV/JSON — plug into your chart tool.
- **Monthly report headlines** live in `reports/YYYY-MM/<city>.md` under `## Headlines` section. Tweetable, quotable.

## For developers

```bash
# Get latest active-offer counts
curl https://raw.githubusercontent.com/Maciek-roboblog/znajdznajem-open-data/main/data/latest/city-stats.csv
curl https://raw.githubusercontent.com/Maciek-roboblog/znajdznajem-open-data/main/data/latest/krakow.json | jq
```

## For researchers

Time series of snapshots in `data/weekly/` — use for academic work, cite the source as described in [License](#license).

## Refresh cadence

Every Monday 06:00 Europe/Warsaw via cron (`scripts/publish.py`). Monthly reports are added on the first Monday after the app publishes the month's archive snapshot (1st of the following month) and are committed with that date.

Directory names identify the publication week or archive month, not a rolling offer-age filter. See [methodology.md](methodology.md#dates-and-periods) for the difference between snapshot dates and data timestamps.

Note: 2026-W17 is the only weekly snapshot before 2026-W35 — the pipeline was not automated until 2026-08-25. Monthly reports 2026-03…2026-07 were backfilled from the app's archive snapshots (`/api/v1/stats/report/archive`).

## License

| What | License | File |
|---|---|---|
| Data: CSV and JSON in `data/` (`weekly/`, `latest/`), `reports/` (JSON and report texts), `charts/` (images and `data-pack.json`) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl) | [`LICENSE-DATA`](LICENSE-DATA) |
| Code: `scripts/` (publisher and chart renderers) | MIT | [`LICENSE`](LICENSE) |

Attribution required for data (CC BY 4.0). Suggested form:

> Źródło: znajdznajem.pl, CC BY 4.0

With links: `Źródło: [znajdznajem.pl](https://znajdznajem.pl), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl)`. Mention whether you changed the data.

The license covers aggregated statistics only. Listing texts and photos belong to the source portals and are not part of this repository. Files published earlier that still say "MIT" in their footer refer to the same data — `LICENSE-DATA` is authoritative (see CHANGELOG, 2026-12-16).

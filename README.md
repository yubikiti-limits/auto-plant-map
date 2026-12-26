# World Auto Plant Map, 1995–2026 — dataset

Plants of the world's 20 largest automakers by revenue (Fortune Global 500), every five years from 1995 to 2025, plus the latest 2026 edition: vehicle assembly, engine and transmission, component and battery sites, with opening and closing years and, for vehicle plants in the 2026 edition, whether they build EVs, hybrids or gasoline cars.

Interactive map (English): https://www.xsciens.com/en/auto-plant-map-en/
Interactive map (Japanese / 日本語): https://www.xsciens.com/auto-plant-map/
Company pages: [Toyota](https://www.xsciens.com/en/toyota-plant-locations/) · [Tesla](https://www.xsciens.com/en/tesla-plant-locations/) · [BYD](https://www.xsciens.com/en/byd-plant-locations/)
Publisher: Xsciens · Last updated: 2026-12-26

The map can open on any edition, maker and country, for example Toyota and BYD in Thailand:
https://www.xsciens.com/en/auto-plant-map-en/?maker=toyota,byd&country=TH

## File

| File | Rows | Contents |
|---|---|---|
| `xsciens-auto-plants-1995-2026.csv` | 1,333 | One row per site (current file) |
| `xsciens-auto-plants-1995-2025.csv` | 1,333 | Previous version (1995–2025), kept for reference |

UTF-8 with BOM (opens correctly in Excel).

## Columns

maker_key, maker, maker_ja, site, site_ja, city, country_code, country, country_ja, type, opened, closed, ev, hybrid, gasoline, source, editions_top20

- `type`: vehicle, engine_transmission, components or battery
- `opened` / `closed`: years. Blank `opened` means the opening year is not confirmed (shown as a current site in the 2025 and 2026 editions). `closed` is blank for operating sites and `unknown` when the site closed in an unknown year.
- `ev`, `hybrid`, `gasoline`: 1 or 0, vehicle plants only, based on current models
- `editions_top20`: the editions (1995, 2000 … 2025, 2026) in which the site appears, that is, its owner was in that year's top 20 and the site was operating in the previous fiscal year (for the 2026 edition: operating as of December 2026, including plants that opened in 2025–26)

Coverage: vehicle plants are covered for all makers from 1995. Engine, component and battery sites can be traced over time only for Ford, GM, Chrysler and Tesla; for other makers they appear as current sites. Chinese joint ventures are listed under the foreign partner. Locations may be approximate (city centre).

## Sources

Company materials and annual reports, Wikipedia plant lists, news reports (including secondary sources) and Xsciens' own plant research. The `source` column gives the main source for each row.

## License

CC BY-SA 4.0, because part of the list is based on Wikipedia. You may share and adapt the data, including commercially, if you credit "Xsciens — World Auto Plant Map" with a link to https://www.xsciens.com/en/auto-plant-map-en/ and share adaptations under the same license.

## How to cite

Xsciens. World Auto Plant Map 1995–2026 (dataset, 2026-12-26). https://www.xsciens.com/en/auto-plant-map-en/

## Corrections

Spotted a closed plant, a missing site or a wrong year? Please open an issue with a source link.

## Changelog

- 2026-12-26: Added the 2026 edition (2026 Fortune Global 500 top 20; GAC and Dongfeng in, Chery and BAIC out). Reviewed closures, opening years, models and duplicates, and added plants that opened in 2024–26. New file xsciens-auto-plants-1995-2026.csv; the 1995–2025 file is kept for reference.
- 2026-12-19: 1995–2025 data.

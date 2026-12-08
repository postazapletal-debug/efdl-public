# EuroFleet Data Lab – public files

Open data behind [FutureOfCars.eu](https://futureofcars.eu/) by Jan Zapletal ([zapletal.jan@centrum.cz](mailto:zapletal.jan@centrum.cz)).
Updated automatically from the EuroFleet Data Lab database.

**Shares only.** These files contain percentage shares derived from public statistics. Source unit counts are not republished, with one exception: `foc_fleet_projection.csv` holds fleet units from Eurostat and the author's fleet model.

## Sources

- [ACEA](https://www.acea.auto/nav/?content=passenger-car-registrations): new passenger car registrations by powertrain
- [Eurostat](https://ec.europa.eu/eurostat/databrowser/view/road_eqr_carpda/default/table): registrations, car fleet and fleet age
- National vehicle registries and statistical offices, for example [KBA](https://www.kba.de/), [SDA](https://portal.sda-cia.cz/), [RDW](https://opendata.rdw.nl/), [Statistics Denmark](https://www.statbank.dk/), [SSB](https://www.ssb.no/en/), [SCB](https://www.scb.se/en/), [Statistics Finland](https://pxdata.stat.fi/), [DGT](https://www.dgt.es/) and [DfT](https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-tables)

## License

- **Derived shares, the fleet model, the v1.1 forecast and the page texts** by Jan Zapletal are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
- **Source statistics** remain the property of their publishers (ACEA, Eurostat, national registries and statistical offices) and are subject to their terms of use. They are not relicensed here; only percentage shares derived from them are published, with the source named.
- **Czech data (SDA, Svaz dovozců automobilů)** are used with the explicit consent of SDA (December 2026), with the source named.
- **Romanian data (ACAROM)** are used with the explicit consent of ACAROM (December 2026), with the source named.

Please cite as: *Jan Zapletal, FutureOfCars.eu / EuroFleet Data Lab, based on ACEA, Eurostat and national registries.*

## Files (data/)

| File | Content |
|---|---|
| `foc_public_series.csv` | powertrain shares by market and quarter, real data and v1.1 forecast |
| `foc_eur31_monthly_public.csv` | monthly BEV share, Europe (31 markets) |
| `foc_market_bev_t5.csv` | monthly BEV share by market, 5-month trailing average |
| `foc_market_bev_ytd.csv` | year-to-date BEV share by market, weighted by registrations |
| `foc_market_weights.csv` | weight of each market in European registrations, by year |
| `foc_dhev_flags.csv` | markets where ACEA's hybrid category has a different scope (flags only) |
| `foc_baseline_level_2026q3.csv` | v1.1 forecast vs. real data in 3Q 2026, percentage points |
| `foc_thresholds.csv` | month when the 20 / 50 / 78 % BEV thresholds were crossed |
| `foc_mhev_share_by_market.csv` | mild-hybrid share by market |
| `foc_powertrain_split_ytd.csv` | ACEA classification vs. FOC classification (MHEV counted as ICE) |
| `foc_fleet_shares.csv`, `foc_fleet_projection.csv` | BEV share in the car fleet, fleet model to 2050 |
| `foc_used_import_shares.csv` | powertrain mix of used car imports |
| `foc_baseline_v1_1*.csv`, `foc_waterfall_v1_1.csv`, `foc_texts_v1_1_podzim2026.json` | frozen autumn 2026 forecast (v1.1) |
| `foc_texts.json`, `foc_map_europe.json` | page texts in 4 languages, map outlines |
| `export_manifest.json` | release, file list and SHA-256 checksums |

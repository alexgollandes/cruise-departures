# Cruise departures by port and month

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25100300.svg)](https://doi.org/10.5281/zenodo.25100300) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

**Open dataset:** how many ocean cruises leave each of **60 departure ports** in every month of the year, split by cruise length and destination region — **12,430 departures** over a 12‑month window.

Maintained by [Reislite](https://reislite.com/), an independent cruise guide in 8 languages. The same data powers the interactive [Cruise Finder](https://reislite.com/travel/cruise-finder/) (also in [Dutch](https://reislite.com/nl/reizen/cruisezoeker/), [German](https://reislite.com/de/reisen/kreuzfahrt-finder/), [French](https://reislite.com/fr/voyages/trouver-une-croisiere/), [Spanish](https://reislite.com/es/viajes/buscador-de-cruceros/), [Portuguese](https://reislite.com/pt/viagens/buscador-de-cruzeiros/), [Russian](https://reislite.com/ru/puteshestvennikam/podbor-kruiza/) and [Chinese](https://reislite.com/zh/travel/cruise-finder/)).

![Ocean cruise departures by region and month](assets/departures-heatmap.svg)

## What you can answer with it

- Which ports have the most cruises in a given month — and which are nearly empty.
- When a region is really in season: fjords, Alaska, the Caribbean, the Mediterranean, South America.
- Whether a port mostly offers short getaways, week-long trips or long voyages.
- How many sailings are round trips, back to the same port.

## Files

| File | What it contains |
|---|---|
| [`data/departures_by_port_month.csv`](data/departures_by_port_month.csv) | One row per port and month: departures, split by length, round trips and regions |
| [`data/ports.csv`](data/ports.csv) | 60 departure ports with country, coordinates and departures per year |
| [`data/regions.csv`](data/regions.csv) | 18 cruise regions with a short description and a month-by-month season rating |
| [`datapackage.json`](datapackage.json) | Machine-readable description of all files ([Frictionless Data](https://specs.frictionlessdata.io/data-package/)) |

### Columns of `departures_by_port_month.csv`

| Column | Meaning |
|---|---|
| `port_id`, `port_name`, `country_code` | Departure port (ISO 3166-1 country code) |
| `month`, `month_name` | Month of departure, 1–12 |
| `departures` | Number of ocean cruises leaving this port in this month |
| `nights_2_5` … `nights_15_plus` | The same departures split by length: 2–5, 6–9, 10–14 and 15+ nights |
| `round_trips` | Departures that return to the same port |
| `regions` | Destination regions and how many departures go to each, e.g. `norway:6;north-eu:3` |
| `main_region` | The region with the most departures |

## Busiest departure ports

| # | Port | Country | Departures per year | Jan → Dec |
|---|---|---|---|---|
| 1 | Miami | United States | 1,335 | `▇▆█▆▅▄▅▄▃▅▇█` |
| 2 | Port Canaveral (Orlando) | United States | 1,186 | `█▇█▇▇▇▇▇▆▇█▇` |
| 3 | Fort Lauderdale | United States | 783 | `█▆▆▅▂▂▂▂▂▂▇▆` |
| 4 | Barcelona | Spain | 702 | `▃▂▄▅█▇▇▇██▇▃` |
| 5 | Rome (Civitavecchia) | Italy | 589 | `▂▁▂▄█▇█▇▇▇▂▃` |
| 6 | Vancouver | Canada | 559 | `   ▁▇▇█▇▄▁▁ ` |
| 7 | Athens (Piraeus, Lavrion) | Greece | 477 | `▁▁▃▄▆▇▇█▆▇▃▁` |
| 8 | Galveston (Houston) | United States | 427 | `█▇▇▇▆▅▆▅▄▆▇▇` |
| 9 | Marseille | France | 414 | `▃▃▄▆▇▅▅▆▅██▅` |
| 10 | Los Angeles (Long Beach) | United States | 383 | `▇▅▅▇▆▃▄▄▅█▅▆` |
| 11 | Southampton | United Kingdom | 345 | `▃▂▂▃█▇██▇▆▃▂` |
| 12 | Seattle | United States | 310 | `   ▁▇▆█▇▆▁  ` |
| 13 | Tampa | United States | 274 | `█▆█▅▄▄▄▄▄▅█▆` |
| 14 | Genoa | Italy | 268 | `▃▃▄▆▆▆▆▆▆█▆▄` |
| 15 | Anchorage (Whittier, Seward) | United States | 222 | `    ▄▇█▇▂   ` |

## Top 3 ports by month

| Month | Busiest ports (departures) |
|---|---|
| January | Miami (140), Fort Lauderdale (128), Port Canaveral (Orlando) (108) |
| February | Miami (124), Port Canaveral (Orlando) (99), Fort Lauderdale (96) |
| March | Miami (158), Port Canaveral (Orlando) (109), Fort Lauderdale (100) |
| April | Miami (120), Port Canaveral (Orlando) (101), Fort Lauderdale (82) |
| May | Vancouver (109), Miami (98), Port Canaveral (Orlando) (97) |
| June | Vancouver (113), Port Canaveral (Orlando) (90), Miami (78) |
| July | Vancouver (128), Port Canaveral (Orlando) (99), Miami (92) |
| August | Vancouver (114), Port Canaveral (Orlando) (96), Miami (80) |
| September | Port Canaveral (Orlando) (86), Barcelona (78), Rome (Civitavecchia) (73) |
| October | Port Canaveral (Orlando) (97), Miami (90), Barcelona (83) |
| November | Miami (133), Fort Lauderdale (105), Port Canaveral (Orlando) (105) |
| December | Miami (154), Fort Lauderdale (99), Port Canaveral (Orlando) (99) |

## Cruise length and round trips

| Length | Share of departures |
|---|---|
| 2–5 nights | 24% |
| 6–9 nights | 55% |
| 10–14 nights | 14% |
| 15+ nights | 7% |

80% of all departures are round trips that end in the port where they started.

## Sources and method

- **What is counted:** scheduled ocean cruise departures, counted by departure port and month of departure. River cruises, ferries and expedition charters are not included.
- **Coverage:** the major cruise lines sailing from Europe, the Americas and Asia, including MSC, Costa, Royal Caribbean, Celebrity, Norwegian, Carnival, Princess, Holland America, Cunard and others. It is a large sample, not every ship in the world: smaller and expedition lines may be missing, so treat the numbers as relative, not absolute.
- **Regions** are assigned from the itinerary’s ports of call. A cruise that visits two regions counts once, in its main region.
- **Season ratings** in `regions.csv` are editorial: they combine the number of sailings with weather and crowds.
- **Updates:** the data is refreshed monthly. Each update replaces the files; earlier versions stay in the commit history.

Found a mistake or a missing port? [Open an issue](../../issues) or write via the [contact page](https://reislite.com/contact/).

## License and citation

The data is published under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). You may copy, share and adapt it, also commercially, as long as you credit the source:

> Reislite (2026). *Cruise departures by port and month* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25100300 — [reislite.com](https://reislite.com/)

Please link to [reislite.com](https://reislite.com/) when you use the data on a website. GitHub’s **“Cite this repository”** button (right side of this page) gives the citation in APA and BibTeX.

---

*Reislite is an independent cruise guide: port-by-port day plans, departure ports, a month-by-month cruise calendar and practical tips. Not affiliated with any cruise line.* · [reislite.com](https://reislite.com/)

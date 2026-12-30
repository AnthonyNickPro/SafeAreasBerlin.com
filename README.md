# Safe Areas Berlin

**Crime & safety map for Berlin — 138 Bezirksregionen (district regions), built on official Polizei Berlin data from the Kriminalitätsatlas Berlin.**

> An independent analytical project by Anthony Nick (Independent Analytics Lab). It turns officially published crime statistics into a comparable, street-aware view of recorded crime across Berlin.

**Live site:** https://safeareasberlin.com/

<img alt="berlin-crime-map — SafeAreasBerlin.com" src="https://safeareasberlin.com/img/map1.jpg" />

## What it is

Official Berlin crime data is published only at the **Bezirksregion** level — aggregated case counts with no incident coordinates — and the official map is not overlaid on a road network. That makes it almost impossible to judge a specific address or street. Safe Areas Berlin applies a uniform analytical model across the **138 Bezirksregionen** to produce a comparable **Local Crime Level**.

- **Source:** Polizei Berlin — [Kriminalitätsatlas Berlin 2025](https://daten.berlin.de/datensaetze/kriminalitatsatlas-berlin), published on [daten.berlin.de](https://daten.berlin.de/) under the **Datenlizenz Deutschland – Namensnennung – Version 2.0** (dl-de/by-2-0).
- **Coverage:** 138 Bezirksregionen across the 12 Berlin boroughs.
- **Method:** incidents weighted by severity (1–10), normalised by area, then expressed as a percentage of the highest zone (=100).
- **Context layer:** the 7 official **kbO** crime-loaded locations (kriminalitätsbelastete Orte) permanently marked with ⚠ from 2026 — Alexanderplatz, Kottbusser Tor, Görlitzer Park / Wrangelkiez, Warschauer Brücke, Rigaer Straße, Hermannplatz / Donaukiez, Hermannstraße / Neukölln station.

## Features

- **Address & hotel lookup** — search any address or hotel; the map centres on it and shows the surrounding Local Crime Level.
- **Crime categories** — filter by offence type: theft (incl. pickpocketing), robbery, assault, drugs, bicycle theft and property damage.
- **City layers** — hotels, attractions and S-Bahn stations on the same map.
- **District pages** — public crime-level pages for Bezirksregionen (e.g. Südliche Luisenstadt, Reuterstraße, Wedding Zentrum), produced with the same methodology.
- **Three languages** — German, English and French.

## What it is not

- Not real-time monitoring and not predictive.
- Not a safe/unsafe label. A lower Local Crime Level does not guarantee safety; a higher one does not imply incidents will occur.
- Data reflects **recorded** crime only; reporting rates vary by area.
- No street-level incident points — Berlin publishes aggregated statistics only, so intra-region differences cannot be mapped to individual streets.

## Methodology (summary)

1. **Categories** relevant to public-space exposure: aggravated assault, assault, robbery, theft (incl. pickpocketing), drugs, bicycle theft, property damage. Housing/property categories (burglary, car theft, theft from vehicles) are excluded.
2. **Severity weighting** — each category gets a 1–10 coefficient (an analytical parameter set by the author, not an official risk rating).
3. **Aggregation** — yearly sum of (incidents × weight) per Bezirksregion.
4. **Normalisation** — divided by area, then scaled so the highest of the 138 zones = 100.
5. **Boundary harmonisation** — geographic units split across several crime regions were merged (e.g. Märkisches Viertel, Schöneberg Nord, Gropiusstadt); where needed, counts were redistributed proportionally by area (e.g. Otto-Suhr-Allee, Kantstraße, Volkspark Wilmersdorf).
6. **Interpretation** — a comparative density indicator of recorded crime, not an absolute measure of safety.

Full legal framework and methodology: https://safeareasberlin.com/legal.php

## About the author

Built by **Anthony Nick** — product architect and developer with 25+ years in web, data analytics and UX/UI.

- GitHub: https://github.com/AnthonyNickPro

## Legal & disclaimer

Data from the Polizei Berlin (Kriminalitätsatlas Berlin), reused under Datenlizenz Deutschland – Namensnennung – 2.0 with source attribution. Map data © OpenStreetMap contributors (ODbL), rendered with Leaflet. The analytical methodology, derived indices, texts and interface are the original work of the author and are protected; copying, extraction or commercial reuse of the processed datasets or methodology is not permitted without written authorisation.

This platform visualises historical police records and provides no real-time monitoring, forecasts or safety guarantees. Crime Level values are comparative indicators only. The kbO markers reflect an official police designation, independent of the computed index.

© SafeAreasBerlin.com, 2026.

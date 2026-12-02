# Subsea Tieback Screening: Norwegian Continental Shelf

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhamadnafhan/subsea-tieback-screening/blob/main/TIEBACK_PROJECT.ipynb)

Conceptual screening of undeveloped oil and gas discoveries in the Northern North Sea as **subsea tieback candidates**, with weight-sensitivity analysis and least-cost routing of conceptual flowlines to existing hosts.

> **Independent academic project** using public data and assumed parameters. It is a conceptual screening, not an engineering design.

**Interactive dashboard:** https://muhamadnafhan.github.io/subsea-tieback-screening/outputs/index.html

![Study area: candidates, hosts, existing pipelines and routes](outputs/peta_overview.png)

## Why tiebacks

A small discovery is often cheaper to develop by connecting it to an existing host facility through subsea flowlines than by building a new platform. This project asks: among undeveloped discoveries in one area, which look most attractive as tieback candidates, and how could a flowline reach the host?

## What was done

1. **Data:** Sodir (Norwegian Offshore Directorate) FactMaps geodatabase (discoveries, fields, facilities, pipelines, wellbores) and a GEBCO_2026 bathymetry subset.
2. **Candidate table:** 34 candidates (status “clarification phase”, “likely but unclarified” or “not evaluated”, with resource data) inside a 0–5.5°E, 59.0–62.5°N box. Resource classes 4, 5 and 7 are summed per discovery. Water depth comes from the discovery well. Hosts are in-service offshore facilities with a processing function.
3. **Scoring:** size, distance to host, water depth and data maturity combined with assumed weights (0.35 / 0.30 / 0.15 / 0.20).
4. **Weight sensitivity:** 5,000 random weight sets show how stable each rank is.
5. **Routing:** least-cost paths on a 500 m grid for five candidates (slope, depth and pipeline-crossing penalties, all assumed), compared with straight lines.
6. **Dashboard:** static interactive page (map, ranking, route table, limitations).

## Main results

- **Atlantis** ranked first and was in the top five for 92% of 5,000 weight sets. **Corvus** (74%) and **Ringhorne Nord** (72%) were also fairly stable.
- Beyond roughly rank 7 the order depends strongly on the weights and should not be read as a ranking.
- Routes were 0 to 10% longer than straight lines. Terrain barely changed them: maximum slope along any route was 1.4°.
- Sodir and GEBCO water depths agree within 3 m at the five candidate points. This checks positions only, not the full route.
- Three routes cross existing trunk pipelines (Ringhorne Nord 1, Røver Nord 1, Toppand 2), the same number as the straight lines. The assumed crossing penalty is too small to change the path.

## Repository

```
TIEBACK_PROJECT_clean.ipynb   full workflow (Google Colab)
outputs/
  kandidat_bersih.csv         candidate table
  ranking_kandidat.csv        scores and rank ranges
  rute_ringkasan.csv          route summary
  *.geojson                   candidates, hosts, pipelines, fields, routes (WGS84)
  *.png                       figures and maps
index.html                    dashboard (static snapshot, served with GitHub Pages)
```

Large raw files are not included. To reproduce, download the Sodir FactMaps file geodatabase and a GEBCO subset (W 2.1, E 4.3, S 58.9, N 61.9; NetCDF), place them as described in the notebook’s setup cell, and run the notebook from top to bottom.

## Limitations

- Conceptual screening only: no flow assurance (hydrates, wax, slugging), pressure drop, mechanical design, production forecast or economics. The geodatabase used has no monthly production data.
- Weights, maturity scores, cost-raster values and the crossing penalty are assumptions, not industry criteria. Route cost totals are unitless.
- Candidates are defined from Sodir status and resource data. OE is recoverable oil equivalent in million Sm³ (Sodir definition); summing classes 4, 5 and 7 is an assumption.
- Only trunk pipelines are available, and 6 of 83 pipeline records had no geometry and were dropped, so crossings are undercounted.
- GEBCO at 500 m cannot resolve pockmarks, boulders or free spans. A low GIS cost does not mean a route is safe to install.
- One water depth (F-Sør) was recorded as 0 and replaced by the median.
- Host capacity, licences, partners and rig schedules are ignored. Results for the Norwegian shelf do not transfer automatically to other regions.
- The dashboard is a static snapshot of the exported results.

## Data and attribution

- Sodir (Norwegian Offshore Directorate) FactMaps open data.
- GEBCO_2026 Grid.

Check each source’s terms of use before reusing the data.

## Author

Muhamad Nafhan Zahirul Haq, Geology student, Universitas Indonesia. [LinkedIn](https://www.linkedin.com/in/mnafhan)

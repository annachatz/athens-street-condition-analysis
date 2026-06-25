# Athens Street Condition Image Analysis

This repository contains output files from an image-based analysis of visible street-condition problems across 10 Athens-area municipalities.

The analysis uses Mapillary street-level images to identify and summarize issues such as parked cars obstructing sidewalks, uneven or cracked pavement, graffiti, overgrown vegetation, scattered debris, traffic congestion, and related maintenance or accessibility concerns.

## Contents

- `street_problem_image_findings.csv` and `street_problem_image_findings.json`: per-image findings with Mapillary links, coordinates, capture dates, detected issue labels, severity, confidence, and evidence text.
- `street_problem_summary_by_municipality.csv`: aggregated issue counts and shares by municipality.
- `cross_municipality_comparison.csv`: high-level comparison across the 10 municipalities.
- `municipality_characterizations.txt`: generated prose summaries for each municipality.
- `discovered_taxonomy.json`: raw and canonicalized issue label taxonomy.
- `debug_failures.txt`: image download and generation failures encountered during processing.
- `downloaded_images/`: downloaded Mapillary thumbnail images used by the analysis.

## Municipalities

- Athens (center)
- Piraeus
- Kallithea
- Nea Smyrni
- Glyfada
- Peristeri
- Marousi
- Chalandri
- Ilioupoli
- Zografou

## Notes

The generated cross-municipality prose report failed because of a CUDA out-of-memory error, but the structured CSV and JSON outputs were produced successfully.

The image observations are snapshots from Mapillary and may not reflect current street conditions.

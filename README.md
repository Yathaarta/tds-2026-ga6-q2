# TDS GA6 Q2 — Daily Revenue Extraction Report

This repository contains the extracted daily revenue report for TDS GA6 Question 2 ("The chart without a CSV").

## Deliverables

- `report.json`: Extracted assignment ID and exact whole-dollar revenue integers for `D01`–`D12`.
- `extract.txt`: Reproducible agent workflow instructions and zero-dependency Python extraction script.
- `README.md`: Overview and verification summary.

## Summary

- **Assignment ID:** `110912dc27ab198133b6ad16`
- **Chart Type:** Line chart (`D01` through `D12`, 12 daily data points)
- **Extraction Method:** Decoded each point's embedded 96x33 grayscale tooltip PNG image from the interactive chart HTML using a pure-Python standard-library PNG decoder (`zlib` + `struct`), downsampled the 3x3 pixel blocks to 5x7 bitmap glyphs, matched exact templates for digits `0`–`9`, and cross-checked every value against both the plotted y-axis bucket (5,000-USD increments) and visual inspection of the rendered PNGs.

| Date Code | Revenue (USD) |
| :--- | ---: |
| `D01` | 95,477 |
| `D02` | 38,659 |
| `D03` | 13,073 |
| `D04` | 86,091 |
| `D05` | 28,469 |
| `D06` | 16,539 |
| `D07` | 61,290 |
| `D08` | 89,691 |
| `D09` | 59,643 |
| `D10` | 28,392 |
| `D11` | 79,936 |
| `D12` | 75,766 |

## Privacy

No authentication URLs, sign-in links, signed query tokens, session credentials, or student email addresses are stored or published in this repository.

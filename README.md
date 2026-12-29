# Earthquake TDA Analysis

Testing whether Topological Data Analysis can pick up precursor signals before major (M7+) earthquakes, using global daily earthquake counts from 2000 to 2025. The method uses Takens embeddings, persistent homology, and Wasserstein distances between successive persistence diagrams.

Part of my final-year dissertation, which won the **Outstanding Dissertation Prize** (Nottingham Trent University, 2026). The same pipeline is applied to two other domains: [S&P 500 crashes](https://github.com/mazza8787/TopologicalDataAnalysis-S-P500---dissertation) and [El Niño events](https://github.com/mazza8787/TopologicalDataAnalysis---ElNino---Dissertation).

## Key findings

- **Tōhoku 2011 (M9.1):** strong topological signals appeared **10 days and 5 days before** the earthquake (strength 0.95), with no comparable signal in the surrounding weeks. This is the headline result of the project.
- **Held-out test performance:** with the threshold tuned on 2000–2015 only and applied unchanged to 2015–2025, **66.7% of alerts** were followed by an M7+ earthquake within 60 days. The F1 drop from training to test was small (0.131 to 0.079), so the result isn't just overfitting.
- **Low recall:** the signal catches only a small share of all M7+ events (about 4–6%, roughly 1 in 16 over the full data). It flags some large events well rather than acting as a general predictor.
- **What drives it:** loops (H1) dominate the precursor signal, roughly 5.7 times the contribution of connected components (H0), suggesting cyclic structure in the build-up.
- **Shorter lookaheads:** 33% of alerts were followed by an M7+ within 7 days and 55% within 14 days.
- **Caveat:** M7+ earthquakes are common worldwide (about 3.8% of days), so a 60-day window has a high chance of containing one by chance. Precision at shorter lookaheads and the Tōhoku case study are the more meaningful evidence.

These are back-tested results on historical data. The method has not been tested in real time.

## Overview

Global daily earthquake counts are embedded into a 3D point cloud with a Takens embedding, windowed, and passed through Vietoris–Rips persistent homology. Changes in shape between consecutive windows are measured with a **proper Wasserstein distance** (via `persim`, projecting unmatched points to the diagonal), compared against a simplified version. Detection is evaluated with a genuine **train/test temporal split**, so the threshold is never tuned on the data it's scored on.

## What's in the notebook

1. **Data loading:** reads a global earthquake catalogue (2000–2025) and builds a daily earthquake-count series.
2. **Event definition:** labels events by magnitude (M7.0+) and by statistical outliers (top 5% of daily counts).
3. **Takens embedding:** normalises counts and embeds them (`dimension=3`, `time_delay=5`, `window_size=90` days).
4. **Embedding visualisation:** a hand-built 3D embedding plot to show the geometry.
5. **Time-delay check:** validates `tau=5` against the mutual-information first minimum.
6. **Vectorised TDA pipeline:** `SingleTakensEmbedding`, `SlidingWindow` and `VietorisRipsPersistence`, about 50–100 times faster than the earlier per-window loop.
7. **Persistence diagrams and landscapes:** sample H0 and H1 diagrams across several windows.
8. **Proper vs simplified Wasserstein distance:** both computed and compared.
9. **Results:** the distance signal plotted against the earthquake-count series.
10. **Tōhoku 2011 case study:** the 90-day window around 11 March 2011.
11. **Performance evaluation:** precision, recall and F1 at a given lookahead and threshold.
12. **Train/test split:** threshold optimised on 2000–2015, evaluated on 2015–2025.
13. **Major-event analysis:** signal behaviour around specific major earthquakes.
14. **H0/H1 decomposition:** which topological feature drives the signal.
15. **Results export:** an annotated results table with parameters, thresholds and alert flags.

## Requirements

- Python 3.9+
- `giotto-tda`, `persim`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`

```bash
pip install -r requirements.txt
```

## Data

A global earthquake catalogue CSV, 2000–2025, with at least `time` and `mag` columns. Place it in `data/earthquakes_global_2000_2025.csv`.

## Running it

```bash
jupyter notebook tdaeqpw.ipynb
```

The notebook was built on Kaggle. Before running locally, point the data path near the top at `data/` and remove the `!pip install` cells.

## Repo structure

```
.
├── tdaeqpw.ipynb    # main analysis notebook
├── data/            # earthquake catalogue CSV (not tracked in git)
├── requirements.txt
└── README.md
```

## License

MIT

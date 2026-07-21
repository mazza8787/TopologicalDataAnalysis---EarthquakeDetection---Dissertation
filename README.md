# Earthquake TDA Analysis

Detecting precursor signals before major (M7+) earthquakes using Topological Data Analysis on global daily earthquake-count time series (2000–2025), via Takens embeddings, persistent homology, and both landscape and proper Wasserstein distances between successive persistence diagrams.

## Overview

Global daily earthquake counts are embedded into a 3D point cloud using a Takens embedding, then windowed and passed through Vietoris-Rips persistent homology. This notebook is the most methodologically thorough of the three TDA case studies in this series: it implements a **proper Wasserstein distance** (via `persim`, correctly projecting unmatched diagram points to the diagonal) alongside a simplified version for comparison, evaluates detection performance with a genuine **train/test temporal split** (to avoid inflating precision/recall by tuning the threshold on the full dataset), and examines the Tohoku 2011 earthquake as a detailed case study.

## What's in the notebook

1. **Data loading** — reads a global earthquake catalogue CSV (`earthquakes_global_2000_2025.csv`, magnitude ≥ some cutoff, 2000–2025) and builds a daily earthquake-count time series.
2. **Event definition** — labels "earthquake events" both via magnitude threshold (M7.0+) and via statistical outliers (95th percentile of daily counts).
3. **Takens embedding setup** — normalises daily counts (MinMax) and sets embedding parameters (`dimension=3`, `time_delay=5`, `window_size=90` days).
4. **Manual embedding visualization (FIG2.1)** — hand-builds a small Takens embedding segment for a 3D plot, illustrating the embedding geometry before the vectorised pipeline runs at scale.
5. **Mutual information (EQ-4)** — validates the `tau=5` time-delay choice against the mutual-information first minimum.
6. **EQ-1: vectorised TDA pipeline** — `SingleTakensEmbedding` + `SlidingWindow` + `VietorisRipsPersistence`, replacing an earlier manual per-window loop (kept commented out for reference, ~50–100x slower).
7. **Persistence diagram visualization** — plots sample diagrams and persistence landscapes (tent functions) for both H0 and H1 across several window indices.
8. **EQ-2: proper Wasserstein distance** — implements diagonal-aware Wasserstein distance via `persim`, alongside a simplified (non-diagonal-projecting) version, and compares both signals directly.
9. **Results & visualization** — builds the main results DataFrame (date, landscape distance, earthquake count, event flags) and plots it against the raw earthquake-count series.
10. **Tohoku 2011 case study (Figure 4.3)** — zooms into the 90-day window around the Tohoku earthquake (2011-03-11) to inspect signal behaviour around a specific, well-known major event.
11. **Performance evaluation** — computes precision/recall/F1 for the TDA signal against major-earthquake ground truth at a given lookahead window and threshold.
12. **EQ-3: temporal train/test split** — splits at 2015-01-01, optimises the detection threshold on training data only, and evaluates on the held-out test set for an honest generalisation estimate (rather than threshold-tuning on the full dataset).
13. **Major-earthquake and top-signal analysis** — inspects TDA behaviour around specific major earthquakes and around the highest-magnitude TDA signals.
14. **EQ-5: H0/H1 decomposition** — separates the Wasserstein distance into H0-only and H1-only contributions to identify which topological feature drives the precursor signal.
15. **Results export** — saves a final annotated results DataFrame (with parameters, thresholds, and alert flags) for downstream use.

## Requirements

- Python 3.9+
- Key libraries: `giotto-tda`, `persim`, `numpy`, `pandas`, `scipy`, `scikit-learn`, `matplotlib`

Install with:

```bash
pip install -r requirements.txt
```

> **Note:** the notebook installs `giotto-tda` and `persim` in-place (`!pip install -U giotto-tda`, `!pip install persim -q`) — a Kaggle convention. Once you have a `requirements.txt`, you can remove those lines.

## Data

This notebook expects a CSV earthquake catalogue at:
```
/kaggle/input/datasets/maxlepone/earthquakes-global-2000-2025/earthquakes_global_2000_2025.csv
```
(a global earthquake dataset, 2000–2025, with at least `time` and `mag` columns). You'll need to update this path to point at wherever you place the file locally — see [Repo structure](#repo-structure) below.

## Running it

```bash
jupyter notebook tdaeqpw.ipynb
```

Update the hardcoded `/kaggle/input/...` CSV path near the top of the notebook to point at your local `data/` folder before running.

## Repo structure

```
.
├── tdaeqpw.ipynb          # main analysis notebook
├── data/                  # place earthquakes_global_2000_2025.csv here (not tracked in git)
├── requirements.txt
└── README.md
```

## Notes

- Originally developed on Kaggle — the hardcoded `/kaggle/input/...` data path and the `!pip install` cells are Kaggle-specific and will need adapting for local/GitHub use.
- "OLD CODE" markers throughout indicate earlier, superseded approaches (a manual embedding loop, a simplified Wasserstein distance, an earlier threshold-sensitivity sweep) kept for dissertation/comparison purposes — the active pipeline is the vectorised version below each.
- The proper vs. simplified Wasserstein distance comparison (EQ-2) and the train/test split (EQ-3) are the most methodologically distinct pieces relative to the other two notebooks in this series.

## License

Add a license of your choice (MIT is a common permissive default for portfolio/analysis projects like this).

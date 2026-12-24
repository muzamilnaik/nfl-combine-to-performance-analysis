# NFL Combine to NFL Game Movement Analysis

## Overview

This project investigates whether movement characteristics measured through NFL Combine tracking data are associated with the movement characteristics demonstrated by wide receivers during regular-season NFL games.

Conducted as a research-oriented project for the **NFL Big Data Bowl 2027**, the study connects sensor-derived Combine measurements with NFL player-tracking observations to examine how movement characteristics relate across controlled Combine drills and actual game situations.

Rather than focusing primarily on predictive modeling, the project follows an exploratory statistical approach involving data understanding, player-level linkage, feature engineering, validation, correlation analysis, regression modeling, and sensitivity analysis.

The goal is to investigate the consistency of movement characteristics across these two different environments and understand the limitations of drawing conclusions from Combine measurements alone.

**Competition Writeup:** [NFL Combine Traits and Game Tracking Analysis](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/nfl-combine-traits-and-game-tracking-analysis)

## Central Research Question

> To what extent are NFL Combine movement characteristics associated with the movement characteristics of wide receivers during regular-season NFL games?

The study focuses on four movement characteristics:

- Mean speed
- Maximum speed
- Mean acceleration
- Maximum acceleration

## Research Objectives

- Understand and validate the available Combine and NFL tracking datasets.
- Identify and link players across Combine and regular-season tracking records.
- Investigate movement characteristics during a selected Combine drill.
- Extract movement-related features from NFL game tracking data.
- Examine associations between Combine and NFL movement characteristics.
- Evaluate the influence of player exposure and unusual observations.
- Apply statistical methods to assess the consistency and robustness of observed relationships.
- Document findings, methodological limitations, and opportunities for further research.

## Datasets

The project uses datasets provided through the NFL Big Data Bowl 2027 competition on Kaggle.

Important datasets include:

| Dataset | Description |
|---|---|
| `players.csv` | Player identification, position, and draft-related information. |
| `combine_results.csv` | Traditional NFL Combine measurements. |
| `combine_tracking.csv` | Sensor-tracking observations from Combine drills. |
| `games.csv` | Game information, including seasons and game types. |
| `player_play.csv` | Player-level information associated with NFL plays. |

The analysis uses player identifiers to establish links between Combine and NFL tracking records.

## Research Methodology

### 1. Data Understanding and Validation

- Examined dataset structures, dimensions, data types, and missing values.
- Investigated player identifiers and record uniqueness.
- Explored player-position distributions.
- Examined Combine measurement availability.
- Investigated differences between Combine and NFL position classifications.
- Validated relationships between relevant datasets.

### 2. Combine Tracking Exploration

- Explored Combine tracking data and drill classifications.
- Investigated players, events, attempts, and observation counts.
- Examined speed, acceleration, trajectories, direction, and recorded distance.
- Compared individual player attempts and movement profiles.
- Investigated unusual observations without automatically treating them as errors.

### 3. Combine Movement Feature Engineering

Converted observation-level tracking data into player-level movement characteristics.

The selected drill for the main investigation was `COMEBACK_ROUTE_RIGHT`, selected descriptively based on player-level maximum acceleration, not predictive performance.

The extracted movement characteristics included:

- Mean speed
- Maximum speed
- Mean acceleration magnitude
- Maximum acceleration magnitude

### 4. NFL Game Tracking Analysis

- Examined NFL player-tracking observations.
- Restricted the main analysis to regular-season games.
- Linked NFL tracking records to Combine participants.
- Examined player participation and tracking exposure.
- Extracted movement characteristics during the first three seconds after the snap (0–3 seconds).
- Aggregated play-level measurements into player-level features.

The three-second window represents an early post-snap movement period, not the complete duration of a receiver's route.

### 5. Player Linkage

Combine and NFL tracking records were linked using player identifiers.

| Sample | Players |
|---|---:|
| Players in the selected Combine drill | 94 |
| Matched Combine and NFL tracking players | 71 |
| Exposure-filtered sample (at least 100 observed plays) | 53 |
| Outlier sensitivity sample | 42 |

### 6. Statistical Analysis

The main analysis examined relationships between corresponding Combine and NFL movement characteristics.

Methods included:

- Pearson and Spearman correlation.
- Multiple-comparison correction using the Bonferroni method.
- Exposure-adjusted ordinary least squares regression.
- HC3 heteroscedasticity-robust standard errors.
- Player-level bootstrap confidence intervals using 5,000 resamples.
- Exposure sensitivity analysis.
- Outlier sensitivity analysis.
- Regression diagnostics and influence assessment.

These methods were used to evaluate whether observed relationships were consistent across different analytical samples and modeling approaches.

## Key Findings

### 1. Full Matched Sample

For the 71 matched players, the observed Spearman correlations between corresponding Combine and NFL movement characteristics were generally weak.

No correlation reached conventional statistical significance at the 0.05 level.

### 2. Exposure-Filtered Sample

Among the 53 players with at least 100 observed NFL tracking plays, the strongest observed relationship was between Combine mean acceleration and NFL mean acceleration.

- Spearman correlation: 0.3231
- p-value: 0.0183

This represents a positive association in the exposure-filtered sample. However, it did not remain statistically significant after applying the Bonferroni correction threshold of 0.00625.

### 3. Sensitivity Analysis

In the 42-player outlier-filtered sample, the corresponding mean-acceleration correlation remained positive:

- Spearman correlation: 0.3007
- p-value: 0.0530

The direction of the association was similar, but the evidence was not statistically significant at the conventional 0.05 level.

### 4. Regression Analysis

Exposure-adjusted regression models were examined using HC3 robust inference.

All four corresponding Combine movement coefficients had confidence intervals containing zero and p-values greater than 0.05.

The regression analysis therefore did not establish statistically significant independent associations.

### 5. Bootstrap Analysis

A total of 5,000 player-level bootstrap resamples were used to evaluate uncertainty.

The exposure-filtered mean-acceleration Spearman correlation had a pointwise 95% confidence interval of [0.0218, 0.5840].

However, the corresponding interval in the outlier sensitivity sample included zero.

These bootstrap intervals were pointwise and were not multiple-comparison adjusted.

## Overall Interpretation

The findings provide limited evidence that Combine movement characteristics consistently correspond to the same movement characteristics demonstrated during regular-season NFL games.

Mean acceleration showed a positive exploratory association in the exposure-filtered sample, but the result was not sufficiently robust to establish a general relationship.

The study does not demonstrate that Combine measurements are useless or that they cannot contribute to player evaluation. Instead, it highlights the difficulty of translating movement measurements from controlled drills into actual game environments.

The results are exploratory and should not be interpreted as evidence of causation or predictive validity.

## Project Structure

```text
NFL/
├── data/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_game_data_understanding.ipynb
│   ├── 03_game_tracking_understanding.ipynb
│   ├── 04_combine_nfl_analysis.ipynb
│   ├── 05_analysis_validation.ipynb
│   └── 06_combine_to_game_linkage.ipynb
├── figures/
│   ├── research_methodology_workflow.png
│   └── final_combine_nfl_relationships.png
└── paper/
    ├── manuscript.md
    ├── references.md
    ├── table_primary_regression_results.csv
    ├── table_bootstrap_confidence_intervals.csv
    └── table_correlation_sensitivity_results.csv
```

## Research Outputs

### Figures

- `research_methodology_workflow.png` — Overview of the research methodology.
- `final_combine_nfl_relationships.png` — Visualization of the relationships between Combine and NFL movement characteristics.

### Manuscript

The complete research manuscript is available at:

`paper/manuscript.md`

Supporting statistical tables and references are maintained in the `paper/` directory.

### Main Research Notebook

The primary investigation and research documentation are available in:

`notebooks/06_combine_to_game_linkage.ipynb`

Earlier notebooks document the foundational data understanding and exploratory stages of the project.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels
- Jupyter Notebook
- Git and GitHub

## Research Principles

This project emphasizes:

1. Understanding data before modeling.
2. Validating player linkage and measurement quality.
3. Using appropriate statistical methods.
4. Investigating uncertainty and sensitivity.
5. Avoiding unsupported causal and predictive claims.
6. Documenting analytical decisions and limitations.
7. Maintaining reproducibility and transparency.

## Limitations

- The matched sample is relatively small.
- The selected Combine drill and NFL game movement windows represent different movement contexts.
- Combine measurements aggregate observations across available drill attempts, whereas NFL measurements are based on early post-snap tracking windows.
- Observed tracking plays are an imperfect measure of player exposure.
- Results may be influenced by player roles, game situations, and other unmeasured factors.
- The findings are observational and do not establish causality.
- The analysis does not establish out-of-sample predictive performance.

## Current Status

**Research analysis completed and NFL Big Data Bowl 2027 University Track Writeup submitted.**

The project has completed its primary statistical analyses, sensitivity checks, bootstrap analysis, manuscript preparation, and competition submission.

The submitted research writeup is publicly available on Kaggle.

## Competition

**NFL Big Data Bowl 2027 — Kaggle**

- [Competition Page](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027)
- [Submitted Research Writeup](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/nfl-combine-traits-and-game-tracking-analysis)

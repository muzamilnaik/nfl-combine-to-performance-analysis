# From Combine to Competition: An Exploratory Analysis of NFL Wide Receiver Movement Characteristics

An exploratory research project investigating whether movement characteristics measured during the NFL Scouting Combine are associated with wide receiver movement during regular-season NFL games.

**Project:** NFL Big Data Bowl 2027  
**Research focus:** Combine-to-game movement analysis  
**Position group:** Wide Receivers (WR)  
**Author:** Muzamil Naik  
**GitHub:** [muzamilnaik](https://github.com/muzamilnaik)

---

## Overview

The NFL Scouting Combine provides standardized measurements of player athleticism and movement capabilities. However, it remains an open question how strongly these measurements are associated with movement observed during actual NFL games.

This project investigates the relationship between selected Combine movement characteristics and regular-season game-tracking measurements among wide receivers.

The analysis connects player-level Combine tracking data with NFL regular-season tracking data using player identifiers. It focuses on movement characteristics such as speed and acceleration, using an exploratory statistical approach.

The objective is to examine associations between controlled Combine drill measurements and movement observed in game situations—not to establish causation or build a validated player-performance prediction model.

## Research Question

**Are movement characteristics measured during the NFL Combine associated with wide receiver movement characteristics during regular-season NFL games?**

The study examines four primary movement measures:

- Mean speed
- Maximum speed
- Mean acceleration
- Maximum acceleration

## Dataset

The project uses data provided through the [NFL Big Data Bowl 2027 competition](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027).

The analysis combines:

1. **NFL Combine tracking data** — movement measurements recorded during Combine drills.
2. **NFL game tracking data** — player movement observations recorded during regular-season games.
3. **Player and game information** — used to identify players, seasons, and regular-season observations.

The selected Combine drill is `COMEBACK_ROUTE_RIGHT`.

Game movement is examined during the first three seconds after the snap, using tracking observations recorded at 10 Hz.

### Sample construction

| Analysis stage | Players |
|---|---:|
| Players with observations in the selected Combine drill | 94 |
| Matched with regular-season game tracking data | 71 |
| Exposure-filtered sample (at least 100 observed plays) | 53 |
| Outlier sensitivity sample | 42 |

The final sample sizes differ across analyses because of matching, exposure restrictions, and outlier sensitivity checks.

## Methodology

The project follows these main stages:

1. **Data understanding:** Inspect the available datasets, variables, data types, and player identifiers.
2. **Game data preparation:** Understand game-level information and identify regular-season observations.
3. **Tracking data exploration:** Examine the structure and movement variables in the tracking data.
4. **Combine-to-game linkage:** Match Combine observations with regular-season tracking data using player identifiers.
5. **Movement feature extraction:** Calculate player-level movement summaries from the selected Combine drill and game-tracking window.
6. **Statistical analysis:** Examine associations using correlation analysis and regression.
7. **Robustness and diagnostics:** Evaluate exposure restrictions, outlier sensitivity, bootstrap confidence intervals, and regression diagnostics.

### Statistical methods

- Descriptive statistical analysis
- Spearman rank correlation
- Exposure-filtered sensitivity analysis
- Outlier sensitivity analysis using the IQR method
- Player-level bootstrap confidence intervals
- Exposure-adjusted ordinary least squares regression
- HC3 heteroskedasticity-robust standard errors
- Regression diagnostics, including Jarque–Bera, Breusch–Pagan, and Cook's distance

## Key Findings

The analysis produced several observations:

- In the full matched sample of 71 wide receivers, none of the four primary Combine-to-game movement correlations was statistically significant at the conventional 5% level.
- In the exposure-filtered sample of 53 players, Combine mean acceleration showed a positive Spearman association with game mean acceleration (ρ = 0.3231, p = 0.0183).
- This association weakened in the outlier sensitivity sample of 42 players (ρ = 0.3007, p = 0.0530).
- After applying the Bonferroni-adjusted significance threshold, none of the correlation tests across the examined samples met the adjusted threshold.
- Exposure-adjusted regression results did not provide strong evidence of independent associations between the four Combine movement measures and their corresponding game movement measures.

Overall, the findings suggest that relationships between controlled Combine movement measurements and movement observed in regular-season games are not straightforward. The results also highlight the importance of player exposure, sample size, and analytical sensitivity when interpreting tracking data.

## Important Interpretation Notes

This study is exploratory and has several important boundaries:

- The first three seconds after the snap represent an early-game movement window, not the complete duration of a route.
- Acceleration (`a`) represents acceleration magnitude; it is not a signed measure of braking or deceleration.
- Combine and game measurements are collected in different contexts and are not directly equivalent.
- The number of observed tracked plays is an exposure measure, not an exact measure of a player's complete career participation.
- The results describe statistical associations and should not be interpreted as causal relationships.
- The analysis does not establish a validated predictive or scouting model.

## Repository Structure

```text
NFL/
│
├── data/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_game_data_understanding.ipynb
│   ├── 03_game_tracking_understanding.ipynb
│   └── 06_combine_to_game_linkage.ipynb
│
├── exploratory/
│   ├── 04_combine_nfl_analysis.ipynb
│   └── 05_receiving_performance_exploration.ipynb
│
├── figures/
│   ├── final_combine_nfl_relationships.png
│   └── research_methodology_workflow.png
│
└── paper/
    └── manuscript.md
    └── references.md
    └── table_bootstrap_confidence_intervals.csv
    └── table_correlation_sensitivity_results.csv
    └── table_primary_regression_results.csv
```

### Notebook organization

- **Notebooks 01–03:** Foundational data understanding and tracking-data exploration.
- **Notebook 06:** Primary analysis for the final Combine-to-game movement study.
- **Exploratory Notebook 04:** Earlier investigation of Combine measurements and NFL career/receiving performance.
- **Exploratory Notebook 05:** Preliminary analysis and validation of Combine-to-receiving-performance relationships.

Notebooks 04 and 05 are preserved for research transparency. They investigate a different research direction and are not the source of the final movement-study results.

## Reproducibility

To reproduce the primary analysis:

1. Download the required datasets from the [NFL Big Data Bowl 2027 Kaggle competition](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data).
2. Place the required data files in the local `data/` directory.
3. Open the notebooks in order to understand the data preparation and analysis workflow.
4. Run `06_combine_to_game_linkage.ipynb` for the primary Combine-to-game movement analysis.

The notebooks use relative paths to access the local data directory. Your local environment should have the Python libraries imported in the notebooks installed.

**Paper directory**

The paper/ directory contains the research manuscript in Markdown format, its references, and CSV files containing supporting analytical results.

## Research Outputs

- **Kaggle Notebook:** [NFL Combine Traits and Game Tracking Analysis](https://www.kaggle.com/code/muzamil6/nfl-combine-traits-and-game-tracking-analysis)
- **Kaggle Competition Write-up:** [NFL Combine Traits and Game Tracking Analysis](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/nfl-combine-traits-and-game-tracking-analysis)
- **Research Manuscript:** Available in the `paper/` directory.
- **Figures:** Available in the `figures/` directory.

## Competition

This project was developed as part of the **NFL Big Data Bowl 2027**, which challenges participants to use NFL player-tracking data to investigate football-related research questions.

## Citation

Michael Lopez, Ally Blake, Tom Bliss, Addison Howard, and Paul Mooney. *NFL Big Data Bowl 2027*. Kaggle, 2026.

## Author

**Muzamil Naik**  
MSc Data Science  
Cluster University Srinagar

- GitHub: [muzamilnaik](https://github.com/muzamilnaik)
- Kaggle: [muzamil6](https://www.kaggle.com/muzamil6)
- ORCID: [0009-0006-9522-2539](https://orcid.org/0009-0006-9522-2539)







# From Combine to Competition: An Exploratory Analysis of NFL Wide Receiver Movement Characteristics

An exploratory research project investigating whether movement characteristics measured during the NFL Scouting Combine are associated with wide receiver movement during regular-season NFL games.

**Project:** NFL Big Data Bowl 2027  
**Research focus:** Combine-to-game movement analysis  
**Position group:** Wide Receivers (WR)  
**Author:** Muzamil Naik  
**Status:** Research preprint published on Zenodo; Kaggle competition write-up submitted.

---

## Research Paper

**From Combine to Competition: An Exploratory Analysis of NFL Wide Receiver Movement Characteristics**

The final research manuscript is publicly available as a research preprint on Zenodo.

**[Read the Research Paper (PDF)](paper/NFL_Combine_to_Game_Movement_Research_.pdf)**

**[View Published Preprint on Zenodo](https://zenodo.org/records/25788425)**

**DOI:** [10.5281/zenodo.25788425](https://doi.org/10.5281/zenodo.25788425)

**Version:** 1.0  
**Publication date:** December 2026  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

The manuscript, references, supporting tables and research figures are also available in this repository.

### Abstract

This study investigates whether movement characteristics measured during the NFL Scouting Combine are associated with wide receiver movement observed during regular-season NFL games. Using NFL Combine and game-tracking data from the NFL Big Data Bowl 2027, the analysis focuses on the `COMEBACK_ROUTE_RIGHT` drill and examines the first three seconds after the snap. Four movement characteristics are considered: mean speed, maximum speed, mean acceleration magnitude and maximum acceleration magnitude.

Of the 94 wide receivers with observations in the selected Combine drill, 71 were matched with regular-season game-tracking data. The analysis uses correlation methods, exposure-adjusted regression, sensitivity analyses and player-level bootstrap confidence intervals.

The results show no consistent evidence of strong Combine-to-game associations. A positive Spearman association between Combine and game mean acceleration appears in the exposure-filtered sample, but it does not meet the Bonferroni-adjusted significance threshold and weakens in the outlier sensitivity analysis. Overall, the findings highlight the differences between controlled Combine measurements and movement observed in actual game situations.

---

## Research Question

**Are movement characteristics measured during the NFL Combine associated with wide receiver movement characteristics during regular-season NFL games?**

The study examines four primary movement measures:

- Mean speed
- Maximum speed
- Mean acceleration magnitude
- Maximum acceleration magnitude

## Dataset

The project uses data provided through the [NFL Big Data Bowl 2027 competition](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027).

The analysis combines:

1. **NFL Combine tracking data** — movement measurements recorded during Combine drills.
2. **NFL game tracking data** — player movement observations recorded during regular-season games.
3. **Player and game information** — used to identify players, seasons and regular-season observations.

The selected Combine drill is `COMEBACK_ROUTE_RIGHT`.

Game movement is examined during the first three seconds after the snap, using tracking observations recorded at 10 Hz.

### Sample construction

| Analysis stage | Players |
|---|---:|
| Players with observations in the selected Combine drill | 94 |
| Matched with regular-season game tracking data | 71 |
| Exposure-filtered sample (at least 100 observed plays) | 53 |
| Outlier sensitivity sample | 42 |

The final sample sizes differ across analyses because of matching, exposure restrictions and outlier sensitivity checks.

## Methodology

The project follows these main stages:

1. **Data understanding:** Inspect the available datasets, variables, data types and player identifiers.
2. **Game data preparation:** Understand game-level information and identify regular-season observations.
3. **Tracking data exploration:** Examine the structure and movement variables in the tracking data.
4. **Combine-to-game linkage:** Match Combine observations with regular-season tracking data using player identifiers.
5. **Movement feature extraction:** Calculate player-level movement summaries from the selected Combine drill and game-tracking window.
6. **Statistical analysis:** Examine associations using correlation analysis and regression.
7. **Robustness and diagnostics:** Evaluate exposure restrictions, outlier sensitivity, bootstrap confidence intervals and regression diagnostics.

### Statistical methods

- Descriptive statistical analysis
- Spearman rank correlation
- Pearson correlation
- Exposure-filtered sensitivity analysis
- Outlier sensitivity analysis using the IQR method
- Player-level bootstrap confidence intervals
- Exposure-adjusted ordinary least squares regression
- HC3 heteroskedasticity-robust standard errors
- Regression diagnostics, including Jarque–Bera, Breusch–Pagan and Cook's distance

## Key Findings

The analysis produced several observations:

- In the full matched sample of 71 wide receivers, none of the four primary Combine-to-game movement correlations was statistically significant at the conventional 5% level.
- In the exposure-filtered sample of 53 players, Combine mean acceleration showed a positive Spearman association with game mean acceleration (ρ = 0.3231, p = 0.0183).
- This association weakened in the outlier sensitivity sample of 42 players (ρ = 0.3007, p = 0.0530).
- After applying the Bonferroni-adjusted significance threshold, none of the correlation tests across the examined samples met the adjusted threshold.
- Exposure-adjusted regression results did not provide strong evidence of independent associations between the four Combine movement measures and their corresponding game movement measures.

Overall, the findings suggest that relationships between controlled Combine movement measurements and movement observed in regular-season games are not straightforward. The results also highlight the importance of player exposure, sample size and analytical sensitivity when interpreting tracking data.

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
    ├── NFL_Combine_to_Game_Movement_Research_.pdf
    ├── manuscript.md
    ├── references.md
    ├── table_bootstrap_confidence_intervals.csv
    ├── table_correlation_sensitivity_results.csv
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
3. Open the notebooks to understand the data preparation and analysis workflow.
4. Run `06_combine_to_game_linkage.ipynb` for the primary Combine-to-game movement analysis.

The notebooks use relative paths to access the local data directory. Your local environment should have the Python libraries imported in the notebooks installed.

### Paper directory

The `paper/` directory contains:

- The final compiled research paper in PDF format.
- The research manuscript in Markdown format.
- References used in the study.
- CSV files containing supporting analytical results.

## Research Outputs

- **Published Research Preprint:** [Zenodo Record](https://zenodo.org/records/25788425)
- **Research DOI:** [10.5281/zenodo.25788425](https://doi.org/10.5281/zenodo.25788425)
- **Final Research Paper:** [Download PDF](paper/NFL_Combine_to_Game_Movement_Research_.pdf)
- **GitHub Repository:** [NFL Combine to Performance Analysis](https://github.com/muzamilnaik/nfl-combine-to-performance-analysis)
- **Kaggle Notebook:** [NFL Combine Traits and Game Tracking Analysis](https://www.kaggle.com/code/muzamil6/nfl-combine-traits-and-game-tracking-analysis)
- **Kaggle Competition Write-up:** [NFL Combine Traits and Game Tracking Analysis](https://kaggle.com/competitions/nfl-big-data-bowl-2027/writeups/nfl-combine-traits-and-game-tracking-analysis)
- **Research Figures:** Available in the `figures/` directory.

## Competition and Publication Status

This project was developed as part of the **NFL Big Data Bowl 2027**.

The corresponding Kaggle University Track competition write-up has been submitted.

The research manuscript has been published as a public preprint on Zenodo.

**Publication details:**

- Repository: Zenodo
- Record: [25788425](https://zenodo.org/records/25788425)
- DOI: [10.5281/zenodo.25788425](https://doi.org/10.5281/zenodo.25788425)
- Version: 1.0

The manuscript is a research preprint and has not undergone journal peer review.

## Citation

If you use or refer to this research, please cite:

Naik, M. (2026). *From Combine to Competition: An Exploratory Analysis of NFL Wide Receiver Movement Characteristics* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25788425

## Author

**Muzamil Naik**  
MSc Data Science  
Cluster University Srinagar

- GitHub: [muzamilnaik](https://github.com/muzamilnaik)
- Kaggle: [muzamil6](https://www.kaggle.com/muzamil6)
- ORCID: [0009-0006-9522-2539](https://orcid.org/0009-0006-9522-2539)



# From Combine to Competition: An Exploratory Analysis of NFL Wide Receiver Movement Characteristics


## Abstract

This study investigates whether NFL Combine movement characteristics are associated with wide receiver movement during regular-season games. Combine tracking measurements from the COMEBACK_ROUTE_RIGHT drill were matched with regular-season tracking data for 71 wide receivers. Four features—mean speed, maximum speed, mean acceleration, and maximum acceleration—were examined. NFL movement was measured during the first three seconds following the snap and aggregated across tracked receiver-plays. Exposure-adjusted regression, correlation analysis, sensitivity testing, and player-level bootstrap confidence intervals were used. No statistically significant associations were identified in the regression models. A positive mean-acceleration correlation appeared in the exposure-filtered sample but weakened after outlier exclusion and did not survive multiple-comparison correction. Overall, the findings provide limited evidence that movement characteristics in the selected Combine drill consistently reflect early-game movement patterns.

## 1. Introduction

The NFL Scouting Combine provides standardized physical and athletic assessments of prospective professional football players. Although these measurements offer information about athletic capabilities, their relationship with movement during actual NFL competition remains an important area of investigation.

Player-tracking data makes it possible to examine movement characteristics beyond conventional performance statistics. For wide receivers, these include speed, acceleration, and directional movement during individual plays.

This study examines whether movement characteristics recorded during the NFL Combine are associated with those observed during regular-season games among matched wide receivers. It focuses on the COMEBACK_ROUTE_RIGHT drill and compares Combine movement measurements with NFL movement during the first three seconds following the snap.

Rather than predicting player performance or establishing causal relationships, this research uses an exploratory statistical approach involving correlation analysis, exposure-adjusted regression, sensitivity testing, and bootstrap confidence intervals.

## 2. Research Questions

**RQ1:** To what extent are movement characteristics in the COMEBACK_ROUTE_RIGHT Combine drill associated with corresponding movement characteristics during regular-season NFL games?

**RQ2:** Do these associations remain consistent after accounting for differences in NFL tracking exposure?

**RQ3:** How sensitive are the observed relationships to influential observations and statistical outliers?

**RQ4:** How uncertain are the estimated relationships based on player-level bootstrap confidence intervals?

## 3. Data and Methodology

### 3.1 Data Sources and Player Selection

The study uses NFL Combine tracking and regular-season NFL player-tracking data, supported by player, game, and player-play records obtained through the NFL Big Data Bowl 2027 competition dataset on Kaggle [1].

A total of 94 wide receivers had available tracking observations in the selected Combine drill. Matching these players with regular-season NFL tracking records using NFL player identifiers produced a final sample of 71 players. Regular-season observations were identified using game metadata, excluding preseason and postseason games.

### 3.2 Combine Movement Features

The COMEBACK_ROUTE_RIGHT drill was selected following a descriptive comparison of available wide receiver drills. Selection was based on player-level movement summaries, particularly maximum acceleration, rather than evidence of superior predictive performance.

Four player-level features were extracted:

- Mean speed
- Maximum speed
- Mean acceleration magnitude
- Maximum acceleration magnitude

Acceleration represents the magnitude of the recorded acceleration variable, not signed braking or deceleration.

### 3.3 NFL Game Movement Features

NFL tracking observations were linked with wide receiver play participation records. Movement was examined during the first three seconds following the snap (0–3 seconds), representing an early-play window rather than the complete duration of a receiver's route.

For each receiver-play, four features were calculated and subsequently averaged across the player's available plays:

- Mean speed
- Mean maximum speed across plays
- Mean acceleration magnitude
- Mean maximum acceleration magnitude across plays

Thus, the maximum-speed and maximum-acceleration measures represent averages of per-play maxima, not season-wide maximum values.

### 3.4 Sample Construction and Tracking Exposure

The full matched sample contained 71 players. Because players differed in observed NFL tracking exposure, an exposure-filtered sample retained players with at least 100 observed plays, resulting in 53 players.

A separate outlier sensitivity sample was constructed using the 1.5 × interquartile range criterion for Combine maximum speed and maximum acceleration. The union of flagged observations was excluded, producing a sample of 42 players. Statistical outliers were not automatically considered data errors.

### 3.5 Statistical Analysis

Pearson correlation assessed linear associations, while Spearman rank correlation assessed monotonic relationships. Both were evaluated across the full, exposure-filtered, and outlier sensitivity samples.

Exposure-adjusted ordinary least squares regression models were fitted for each movement feature. The corresponding NFL measure was the outcome, with the Combine measure and log-transformed observed-play count as explanatory variables.

Bonferroni correction was applied separately within each sample across eight correlation tests (four feature pairs and two correlation methods), giving a significance threshold of 0.00625.

HC3 heteroscedasticity-robust standard errors and confidence intervals were used for regression inference. Diagnostics included the Jarque–Bera test, Breusch–Pagan test, and Cook's distance.

Finally, 5,000 player-level nonparametric bootstrap resamples were used to estimate percentile-based 95% confidence intervals for Pearson and Spearman correlations. Analyses were conducted using Python and its scientific computing libraries.

![Research methodology workflow](../figures/research_methodology_workflow.png)

**Figure 1.** Overview of the research methodology, from Combine and NFL tracking data preparation through player matching, feature extraction, and statistical analysis.

## 4. Results

### 4.1 Primary Regression Analysis

Exposure-adjusted regression models were evaluated using the full matched sample of 71 wide receivers. None of the four Combine movement features demonstrated a statistically significant association with its corresponding NFL movement measure using HC3 robust inference.

Mean speed produced a coefficient of 0.0112 (p = 0.8597, 95% CI [-0.1150, 0.1374]), while maximum speed produced a coefficient of 0.0028 (p = 0.7073, 95% CI [-0.0119, 0.0175]). Mean acceleration produced a coefficient of 0.0355 (p = 0.4780, 95% CI [-0.0638, 0.1347]), and maximum acceleration produced a coefficient of 0.0116 (p = 0.0960, 95% CI [-0.0021, 0.0254]).

Adjusted R-squared values ranged from -0.0048 to 0.0503, indicating limited explanatory power.

**Table 1. Exposure-adjusted regression results for Combine and NFL movement characteristics.** HC3-robust confidence intervals and p-values are reported for the four models fitted to the 71-player matched sample.

| Movement Feature | N | Combine Coefficient | HC3 95% CI | HC3 p-value | Adjusted R² |
|---|---:|---:|---:|---:|---:|
| Mean Speed | 71 | 0.0112 | [-0.1150, 0.1374] | 0.8597 | -0.0048 |
| Maximum Speed | 71 | 0.0028 | [-0.0119, 0.0175] | 0.7073 | 0.0503 |
| Mean Acceleration | 71 | 0.0355 | [-0.0638, 0.1347] | 0.4780 | 0.0346 |
| Maximum Acceleration | 71 | 0.0116 | [-0.0021, 0.0254] | 0.0960 | -0.0032 |

### 4.2 Correlation Analysis

The full matched sample (N = 71) showed no statistically significant correlations between the selected Combine and NFL movement features.

In the exposure-filtered sample (N = 53), mean acceleration showed the strongest monotonic association (Spearman ρ = 0.3231, p = 0.0183). Maximum speed showed a weaker positive association (ρ = 0.2300, p = 0.0975), while the remaining relationships were weak.

![Combine and NFL movement relationships](../figures/final_combine_nfl_relationships.png)

**Figure 2.** Relationships between Combine and NFL movement characteristics in the exposure-filtered sample (N = 53). The four panels compare mean speed, maximum speed, mean acceleration, and maximum acceleration.

### 4.3 Sensitivity Analysis

After excluding statistical outliers, the sensitivity sample contained 42 players. The positive mean-acceleration association remained similar in magnitude (Spearman ρ = 0.3007) but its p-value increased to 0.0530. Maximum speed showed a correlation of 0.2327 (p = 0.1381).

None of the correlation tests across the three samples survived the Bonferroni-adjusted significance threshold of 0.00625. This threshold was applied separately within each sample across eight tests (four feature pairs evaluated using Pearson and Spearman correlations).

### 4.4 Bootstrap Confidence Intervals

Bootstrap analysis using 5,000 player-level resamples provided additional evidence about uncertainty. The exposure-filtered mean-acceleration Spearman correlation was the only estimate whose pointwise 95% bootstrap confidence interval excluded zero (95% CI [0.0218, 0.5840]).

After outlier exclusion, its corresponding interval included zero (95% CI [-0.0648, 0.6149]). The remaining intervals also included zero, indicating substantial uncertainty in the estimated relationships.

Overall, the results provide limited evidence of consistent associations between the selected Combine movement characteristics and NFL movement during the first three seconds following the snap.

## 5. Discussion

This study examined whether wide receivers' movement characteristics during the NFL Combine were associated with their movement during regular-season games. The exposure-adjusted regression models provided no statistically significant evidence of associations across the four features.

Mean acceleration showed a possible positive relationship in the exposure-filtered sample (Spearman ρ = 0.3231, p = 0.0183). However, this association weakened after outlier exclusion and did not survive multiple-comparison correction. It should therefore be interpreted as an exploratory signal rather than robust evidence.

Movement during a standardized Combine drill may not directly reflect movement during competition. Game situations involve play design, opponent positioning, tactical responsibilities, and other contextual demands. These factors may contribute to differences between controlled drill performance and game movement, although this study does not directly test these explanations.

The findings highlight the importance of evaluating Combine tracking measurements alongside actual game-tracking data rather than assuming that controlled drill performance translates directly into equivalent competitive movement.

## 6. Limitations

Several limitations should be considered. First, the matched sample was relatively small (71 players), with smaller exposure-filtered and outlier sensitivity samples of 53 and 42 players. This limits statistical power and estimate precision.

Second, players had unequal NFL tracking exposure. Although regression models included a logarithmic observed-play count, this adjustment may not capture differences in playing time, role, or opportunity.

Third, the measurement windows differed. Combine metrics summarized observations across the available drill tracking data, whereas NFL metrics represented movement during the first three seconds after the snap, averaged across tracked receiver-plays. These measurements are therefore not directly equivalent.

Fourth, the analysis focused on one selected Combine drill and four aggregated movement features. Other drills, movement characteristics, and contextual features may reveal different relationships.

Finally, statistical outliers could not be established as measurement errors. Furthermore, acceleration represented magnitude rather than signed acceleration or braking. The findings should consequently be interpreted as exploratory, not as evidence about braking ability or general athletic potential.

## 7. Conclusion

This study investigated the relationship between movement characteristics measured during the NFL Combine and those observed in regular-season NFL games among matched wide receivers. Across four movement features, no statistically robust associations were identified after accounting for tracking exposure and evaluating uncertainty.

Although mean acceleration showed a positive exploratory correlation in the exposure-filtered sample, it weakened in the outlier sensitivity analysis and did not survive multiple-comparison correction. The findings therefore do not establish a consistent relationship between movement in the selected Combine drill and early-game movement.

This research provides an exploratory framework for linking Combine tracking measurements with professional game-tracking data. Future work could examine additional drills, larger samples, route-specific movement, and contextual game features.

## 8. References

[1] National Football League. NFL Big Data Bowl 2027: Competition Dataset and Rules. Kaggle. https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/rules
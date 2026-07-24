# sleep-lifestyle-cognitive-performance
Identifying and predicting the lifestyle factors behind high cognitive performance, using correlation analysis and regression modelling on sleep and behavioural data.
Analysing lifestyle and sleep behaviour data to identify what separates high cognitive performers from low performers, and extending the analysis with regression models to predict sleep quality and cognitive performance from lifestyle factors alone.

## Business Problem

Organisations investing in employee wellness programs need to know which levers actually move the needle on cognitive performance, sleep coaching, stress management, exercise incentives, or something else. Without evidence, wellness budgets get spread thin across low-impact initiatives (napping pods, office temperature) instead of the few factors that matter most.

This project asks: can lifestyle data alone distinguish high performers from low performers, and can it predict performance directly — without relying on clinical or physiological testing?

## Objective

- Identify which lifestyle and behavioural factors most strongly differentiate high vs low cognitive performers.
- Extend the analysis beyond group comparison into prediction — build regression models that estimate **sleep_quality_score** and **cognitive_performance_score** directly from lifestyle inputs, so the findings can be used prescriptively (e.g. "if this employee's inputs look like X, expect Y performance") rather than only descriptively.

## Data

Research-grounded synthetic dataset (calibrated against CDC NHIS, Sleep Foundation, and Framingham Heart Study population statistics) covering sleep duration, caffeine and alcohol intake, exercise, stress, mental health condition, chronotype, and demographic factors across 15 countries and multiple occupations.

## Approach

### Part 1: Data preparation

- Data profiling via ydata-profiling to identify missing values, skew, and correlated/redundant columns.
- Dropped 7 columns with limited analytical value (e.g. person_id, and columns redundant with a retained variable such as **steps_that_day** vs **exercise_day**).
- Group-based imputation by occupation and country (median for skewed/zero-inflated variables, mean for the more normally distributed resting heart rate) rather than a single global statistic, a nurse in Japan and a student in the US don't share the same sleep or work patterns, so a global average would flatten real behavioural differences.
- IQR-based outlier review, distinguishing genuine extreme values (e.g. very high caffeine intake) from statistical artefacts of zero-inflated distributions (several variables produced negative IQR lower bounds purely because most values are legitimately zero).

### Part 2: Group comparison & correlation analysis

Split respondents into high vs low cognitive performers via median split.
Compared sleep quality, sleep duration, exercise frequency, nap duration, and mental health condition prevalence between groups.
Ranked all lifestyle variables by Pearson correlation with **cognitive_performance_score**.

### Part 3: Predictive modelling (extension)

- Framed two regression targets: sleep_quality_score and cognitive_performance_score, using the same cleaned feature set as Part 2.
- Compared a Linear Regression baseline (for interpretable coefficients) against Random Forest and Gradient Boosting (to capture non-linear interactions, e.g. caffeine's effect varying by chronotype).
- Evaluated with R², RMSE, and MAE, plus feature importance ranking from the tree-based models.
- **sleep_quality_score** was also tested as an input feature for predicting **cognitive_performance_score**, to reflect the two-stage relationship suggested by Part 2 (lifestyle → sleep → cognitive performance).

### Key Findings

**From group comparison and correlation analysis:**

Sleep quality, stress, and exercise consistently separated high from low performers, and these factors reinforce each other rather than acting independently - better sleep reduces stress, lower stress improves sleep, and regular exercise supports both.
Sleep quality (r = 0.86), stress score (r = -0.59), and sleep duration (r = 0.61) were the three strongest correlates of cognitive performance - all behavioural and measurable without clinical testing.
The sharpest group contrast was in mental health: low performers were nearly three times more likely to report a mental health condition (45% vs 16%).
Exercise showed a 20-percentage-point gap in weekly frequency favouring high performers, making it the most immediately actionable lever.
Passive/environmental factors - BMI, napping, room temperature, season — showed negligible difference between groups, indicating controllable habits matter more than external circumstances.

**From predictive modelling:**

[To be completed]

### Business Recommendations

- Prioritise sleep quality and mental health support as the two highest-leverage intervention targets, based on both correlation strength and group contrast size.
- Treat exercise frequency as the most actionable lever for a wellness program, given the size and controllability of the gap.
Deprioritise environmental/passive interventions (temperature control, napping policy) — the data shows they have negligible association with performance outcomes.

### Limitations

- Several variables were zero-inflated (58–69% zero values), complicating standard outlier detection and requiring careful interpretation of IQR bounds.
- Group-based imputation encountered data sparsity for some occupation-country combinations, requiring a global fallback statistic.
Pooling data across 15 countries may mask cultural and lifestyle differences (e.g. work-hour norms vary substantially by country), potentially neutralising localised effects.
- All findings are correlational; causality (e.g. whether poor sleep impairs performance, low performance disrupts sleep, or a third variable drives both) cannot be established from this data.
- The dataset is synthetic, calibrated against real population research rather than drawn from real individuals.
  
### Next Steps

- Test country-level subgroup models to check whether the sleep–performance relationship holds consistently across cultural contexts.
- Explore classification of sleep_disorder_risk (Healthy/Mild/Moderate/Severe) as a complementary predictive target.

### Tools

Python (pandas, NumPy, scikit-learn, seaborn/matplotlib), ydata-profiling

### Data Source & Citations

Dataset: Sleep Health and Daily Performance Dataset (Kaggle), synthetic but calibrated against CDC National Health Interview Survey, Sleep Foundation population studies, Frontiers in Sleep, and the Framingham Heart Study.

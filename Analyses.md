# Data preparation

In R, use this script: [Data_prep_int_irr_nle_5.26.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Data_prep_int_irr_nle_5.26.R) to prepare the ABCD data for analyses.

## Prepare data for analyses

* Load the ABCD 5.1 dataset.
* Convert participant ID, sex, study site, and family ID to factors.
* Generate overall irritability sum scores at baseline and the first-year follow-up.
* Generate tonic and phasic irritability sum scores at baseline and the first-year follow-up.
* Save the complete wide-format dataset for diagnostic, demographic, descriptive, and correlational analyses.
* Calculate Cronbach's alpha for overall, tonic, and phasic irritability at baseline and the first-year follow-up.
* Examine skewness of parent- and youth-reported negative life events, irritability variables, and depressive, anxiety, and somatic symptoms.
* Select the demographic, irritability, negative life event, and internalizing symptom variables required for the primary and sensitivity analyses.
* Convert depressive, anxiety, and somatic symptom data from wide to long format across the first-, second-, and third-year follow-ups.
* Code time numerically as Y1 = 0, Y2 = 1, and Y3 = 2.
* Save the final long-format dataset.

# Primary and sensitivity analyses

In R, use these scripts to complete the analyses:

* [Parent_analyses_int_irr_nle_8.26.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Parent_analyses_int_irr_nle_8.26.R)
* [Youth_analyses_int_irr_nle_8.26.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Youth_analyses_int_irr_nle_8.26.R)

Both scripts:

* Load the long-format dataset and prepare grouping and demographic variables.
* Create separate first-year follow-up and longitudinal analysis datasets.
* Fit linear mixed-effects models with random intercepts for study site and family in first-year follow-up analyses, and for study site, participant, and family in longitudinal analyses.
* Calculate standardized coefficients and the unique number of participants included in each model.
* Apply Benjamini-Hochberg false discovery rate (FDR) correction within the specified model families.
* Use 500-simulation parametric bootstrap confidence intervals as robustness checks for depression models.
* Save formatted results tables as CSV files and significant interaction figures as publication-quality PNG files.

# Models using parent-reported negative life events

## Prepare data and output directories

* Load the long-format analysis dataset.
* Verify and convert grouping and demographic variables to factors.
* Define 0, 2, and 6 negative life events as meaningful values for plotting and probing interactions.
* Create output directories for results tables and figures.
* Define helper functions for extracting model results, calculating sample sizes, formatting bootstrap confidence intervals, saving tables, and extracting simple slopes and pairwise comparisons.

## Run moderation models at the first-year follow-up

* Test whether parent-reported negative life events moderate associations between overall, tonic, and phasic irritability and depressive, anxiety, and somatic symptoms at Y1.
* Include phasic irritability as a covariate in tonic irritability models and tonic irritability as a covariate in phasic irritability models.
* Examine residual normality, homoscedasticity, and potentially influential observations for the depression models.
* Calculate bootstrap confidence intervals for the depression interactions.
* Apply FDR correction separately to the overall, tonic, and phasic irritability interaction families across the three outcomes.
* Save the first-year follow-up interaction results table.
* Plot and save the significant moderation effects.

## Determine the best-fitting shape of symptom trajectories

* Plot mean depressive, anxiety, and somatic symptoms across Y1, Y2, and Y3.
* Fit linear and quadratic unconditional trajectory models for each outcome.
* Compare AIC, BIC, marginal R-squared, and conditional R-squared across models.
* Save the trajectory-model comparison table.
* Use a linear time effect for depressive and somatic symptoms and linear and quadratic time effects for anxiety symptoms in subsequent analyses.

## Run longitudinal irritability models

* Test whether overall irritability predicts depressive, anxiety, and somatic symptom trajectories.
* Test tonic and phasic irritability in separate trajectory models while controlling for the other irritability component.
* Examine model diagnostics and calculate bootstrap confidence intervals for depression models.
* Apply FDR correction separately to the overall, tonic, and phasic irritability model families across outcomes.
* Conduct simple-slopes analyses at low, moderate, and high levels of overall, tonic, and phasic irritability.
* Save the longitudinal irritability results table.
* Plot and save the significant depressive, anxiety, and somatic symptom trajectories.

## Run longitudinal negative life event models

* Test whether parent-reported negative life events predict depressive, anxiety, and somatic symptom trajectories.
* Examine model diagnostics and calculate a bootstrap confidence interval for the depression model.
* Apply FDR correction across the three outcomes.
* Conduct simple-slopes analyses at 0, 2, and 6 negative life events.
* Save the longitudinal negative life event results table.
* Plot and save the significant depressive, anxiety, and somatic symptom trajectories.

## Run longitudinal irritability by negative life event models

* Test whether parent-reported negative life events moderate associations of overall, tonic, and phasic irritability with depressive, anxiety, and somatic symptom trajectories.
* Include phasic irritability as a covariate in tonic irritability models and tonic irritability as a covariate in phasic irritability models.
* Calculate bootstrap confidence intervals for the depression models.
* Apply FDR correction separately to the overall, tonic, and phasic irritability interaction families across outcomes.
* Conduct simple-slopes analyses for significant depressive symptom interactions using low, moderate, and high irritability and 0, 2, and 6 negative life events.
* Save the longitudinal irritability by negative life event results table.
* Plot and save the significant depressive symptom interactions.

## Examine sex differences

* Add sex to the significant first-year follow-up moderation models and test three-way irritability by negative life event by sex interactions.
* Save the cross-sectional sex sensitivity results table and plot the significant anxiety interaction.
* Add sex to the longitudinal irritability, negative life event, and internalizing symptom models.
* Test whether the significant longitudinal irritability by negative life event interactions differ by sex using four-way interaction models.
* Calculate bootstrap confidence intervals for the longitudinal depression sensitivity models.
* Save the longitudinal sex sensitivity results table.
* Conduct and export simple-slopes analyses for significant longitudinal sex interactions.
* Plot and save significant sex differences in depressive symptom trajectories.

## Assess missingness

* Identify participants included in the longitudinal depression models.
* Compare included and excluded participants on sex, race/ethnicity, household income, and parent education.
* Use chi-square tests and calculate Cramer's V effect sizes.
* Save the missingness results table.

## Export post hoc results

* Combine and save simple-slopes estimates for significant longitudinal irritability, negative life event, and irritability by negative life event models.
* Combine and save pairwise comparisons across the selected irritability and negative life event values.
* Combine and save simple-slopes estimates for significant longitudinal sex sensitivity analyses.

# Models using youth-reported negative life events

The youth-reported negative life event analyses serve as sensitivity analyses. The script does not repeat the unconditional trajectory comparison or the irritability-only longitudinal models, which are completed in the parent-report script.

## Prepare data and output directories

* Load the long-format analysis dataset.
* Verify and convert grouping and demographic variables to factors.
* Define 0, 2, and 6 youth-reported negative life events as meaningful values for plotting.
* Create separate output directories for youth-report results tables and figures.
* Define helper functions for extracting model results, calculating sample sizes, formatting bootstrap confidence intervals, and saving tables.

## Run moderation models at the first-year follow-up

* Test whether youth-reported negative life events moderate associations between overall, tonic, and phasic irritability and depressive, anxiety, and somatic symptoms at Y1.
* Include phasic irritability as a covariate in tonic irritability models and tonic irritability as a covariate in phasic irritability models.
* Examine residual normality, homoscedasticity, and potentially influential observations for the depression models.
* Calculate bootstrap confidence intervals for the depression interactions.
* Apply FDR correction separately to the overall, tonic, and phasic irritability interaction families across outcomes.
* Save the first-year follow-up interaction results table.
* Plot and save the significant youth-report moderation effects.

## Run longitudinal negative life event models

* Test whether youth-reported negative life events predict depressive, anxiety, and somatic symptom trajectories.
* Use linear time effects for depressive and somatic symptoms and linear and quadratic time effects for anxiety symptoms.
* Examine diagnostics and calculate a bootstrap confidence interval for the depression model.
* Apply FDR correction across the three outcomes.
* Save the longitudinal youth-reported negative life event results table.

## Run longitudinal irritability by negative life event models

* Test whether youth-reported negative life events moderate associations of overall, tonic, and phasic irritability with depressive, anxiety, and somatic symptom trajectories.
* Include phasic irritability as a covariate in tonic irritability models and tonic irritability as a covariate in phasic irritability models.
* Calculate bootstrap confidence intervals for the depression models.
* Apply FDR correction separately to the overall, tonic, and phasic irritability interaction families across outcomes.
* Save the longitudinal youth-reported irritability by negative life event results table.

## Examine sex differences at the first-year follow-up

* Add sex to the significant first-year follow-up youth-report moderation models.
* Test three-way interactions involving overall or tonic irritability, youth-reported negative life events, and sex for depressive symptoms and tonic irritability, youth-reported negative life events, and sex for anxiety symptoms.
* Calculate bootstrap confidence intervals for the depression sensitivity models.
* Save the cross-sectional sex sensitivity results table.

# Descriptives

In R, use this script: [Descriptives_int_irr_nle_5.26.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Descriptives_int_irr_nle_5.26.R) to obtain diagnostic, demographic, correlational, and descriptive statistics from the complete wide-format dataset.

## Summarize baseline diagnoses

* Calculate the number and percentage of participants meeting criteria for selected baseline KSADS diagnoses.
* Apply readable disorder labels and sort the diagnostic summary alphabetically.

## Obtain baseline demographic information

* Calculate the mean and standard deviation of baseline age.
* Calculate counts and percentages by sex.
* Calculate counts and percentages for race/ethnicity categories.
* Calculate counts and percentages for household-income categories, including missing income data.
* Calculate counts and percentages for parent-education categories.

## Obtain first-year follow-up demographic information

* Check missingness in first-year follow-up age and household income.
* Calculate the mean and standard deviation of age at the first-year follow-up.
* Calculate counts and percentages for first-year follow-up household-income categories, including missing income data.

## Calculate correlations

* Select the baseline irritability and internalizing symptom variables.
* Select the first-year follow-up irritability, parent-reported negative life event, and internalizing symptom variables.
* Use listwise-complete cases within each correlation dataset.
* Calculate baseline Pearson correlations.
* Calculate first-year follow-up Pearson correlations.
* Calculate first-year follow-up Spearman correlations as a sensitivity analysis.

## Calculate descriptive statistics

* Calculate means and standard deviations for baseline overall, tonic, and phasic irritability and depressive, anxiety, and somatic symptoms.
* Calculate means and standard deviations for first-year follow-up overall, tonic, and phasic irritability, parent-reported negative life events, and depressive, anxiety, and somatic symptoms.

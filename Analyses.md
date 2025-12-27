# Data preparation 

In R, use this script: [Data_prep_int_irr_nle.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Data_prep_int_irr_nle.R) to prepare the ABCD data for analyses.

Prepare data for analyses

* Load data
* Generate the sum score for irritability at baseline and first-year follow-up
* Generate the sum score for tonic and phasic irritability at baseline and follow-up
* Get alpha for baseline and follow-up irritability measures 
* Log-transform the parent and youth ple (NLE) variables due to skewness
* Remove missing data to finalize and save sample for demographics 
* Convert df_sub data from wide to long format
* Save the final long format data

In R, use these scripts: [Parent_analyses_int_irr_nle.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Parent_analyses_int_irr_nle.R) and [Youth_analyses_int_irr_nle.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Youth_analyses_int_irr_nle.R) complete all analyses.

# Models using parent-reported negative life events 

Prepare data 

* Load data
* Verify variable types
* Define meaningful values for negative life events for plotting

Run moderation models at Year 1 and plot significant results

* Run models looking at the relationship of overall irritability, tonic irritability, and phasic irritability with depressive, anxiety, and somatic symptoms moderated by endorsement of negative life events 
 * Plot significant results

Determine best fitting shape of symptoms

* Plot symptom change over time 
* Run linear, quadratic, and cubic models examining change over time of depressive, anxiety, and somatic symptoms 
* Compare AIC/BIC/R-square of models for each symptom 

Run longitudinal analyses and plot significant results 

* Run models using baseline overall irritability, tonic irritability, and phasic irritability symptoms to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results
* Run models using negative life events to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results
* Run models using the interaction of negative life events and overall irritability, tonic irritability, and phasic irritability to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results

Look at sex differences in significant model 

* Run all significant models with sex as an added interaction term 

# Models using youth-reported negative life events 

Prepare data 

* Load data
* Verify variable types
* Define meaningful values for negative life events for plotting

Run moderation models at Year 1 and plot significant results

* Run models looking at the relationship of overall irritability, tonic irritability, and phasic irritability with depressive, anxiety, and somatic symptoms moderated by endorsement of negative life events 
 * Plot significant results

Run longitudinal analyses and plot significant results 

* Run models using baseline overall irritability, tonic irritability, and phasic irritability symptoms to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results
* Run models using negative life events to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results
* Run models using the interaction of negative life events and overall irritability, tonic irritability, and phasic irritability to predict depressive, anxiety, and somatic symptoms 
  * Plot significant results

Look at sex differences in significant model 

* Run all significant models with sex as an added interaction term 

# Descriptives

In R, use this script: [Descriptives_int_irr_nle.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_NLE/blob/main/Descriptives_int_irr_nle.R) to obtain the demographics and descriptives statistics for the final sample included in the primary analyses (N = 9,710).

Get demographic information

* Load cleaned data
* Find mean and SD of sample age
* Find number and percentage of each sex
* Find number and percentage of each race/ethnicity category
* Find number and percentage of each income category
* Find number and percentage of each parental education category

Get correlations and descriptive statistics for first-year follow-up variables 

* Select variables of interest and create correlation tables 
* Find mean and standard deviations of variables of interest 
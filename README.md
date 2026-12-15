# MRI-based Neuroplasticity and Cognitive Aging: Whole-Brain Volume and Cognition from Structural MRI

## Project Overview
Independent research project using OASIS Longitudinal data (150 subjects, 371 visits) to test whether education protects brain structure and cognition, and whether longitudinal change predicts dementia conversion.


## Data
- Source: OASIS Longitudinal (open dataset, same data throughout)
- Visit 1: 150 subjects (88 Female, 62 Male), 371 visits total
- Variables: Age, EDUC, SES, MMSE, CDR, eTIV, nWBV, ASF, Group (Nondemented / Demented / Converted)
- Missing SES: 8 / 150

## Methods
- Cross-sectional: Visit 1 only (OLS, Random Forest, Logistic Regression)
- Longitudinal: All visits (per-subject slopes, conversion prediction, survival analysis)
- No leakage: Visit 1 baseline only for prediction, change features from follow-up
- Tools: Python, pandas, scikit-learn, statsmodels, SHAP, lifelines, Google Colab

## Main Results

### Step 3 - Cross-sectional Regression
- MMSE ~ Age + EDUC + nWBV: EDUC +0.217, p=0.006; nWBV +34.9, p<0.001; R2=0.18
- nWBV ~ Age + EDUC + eTIV: EDUC +0.0006, p=0.48 (NOT significant); Age -0.0028, p<0.001
- Conclusion: Education predicts cognition, not brain size.

### Mediation (Extension 1)
- Total effect EDUC -> MMSE: +0.217; Direct effect: +0.212 (97.5%); Indirect via nWBV: +0.005 (2.5%)
- Conclusion: Education protects cognition independent of brain volume - cognitive reserve, not brain maintenance.

### Conversion Prediction (Extension 2 v2)
- Baseline-only model: AUROC 0.393 (worse than chance, groups identical at baseline)
- Longitudinal change model (delta nWBV/year + delta MMSE/year): AUROC 0.675
- Conclusion: Change predicts conversion, baseline does not.

### Brain Age (Extension 3)
- Brain Age from nWBV only: MAE 6.62 years, Brain Age Gap not predictive of dementia.
- Conclusion: Whole-brain volume alone insufficient for brain age.

### Improvement 1 - Sex-Stratified + SES (n=150, n=142 with SES)
- Female (n=88): EDUC -> MMSE +0.221, p=0.020; Male (n=62): EDUC -> MMSE +0.259, p=0.056
- Interpretation: Effect size similar in both sexes; male p=0.056 is underpowered (smaller n), not no effect.
- nWBV: EDUC not significant in either sex (Female p=0.508, Male p=0.698)
- With SES: EDUC drops from +0.217 (p=0.006) to +0.136 (p=0.246), SES -0.248 (p=0.409), both non-significant.
- SES vs EDUC correlation r=-0.726 - multicollinearity. SES 1 group EDUC 17.4 years, SES 5 group EDUC 8.0 years.
- Interpretation: SES and education share variance and cannot be separated in n=142. Education effect should be read as combined education/SES advantage.

### Improvement 2 - SHAP Explainability (n=136, 64 Demented / 72 Nondemented)
- Mean |SHAP|: MMSE 0.281, nWBV 0.062, EDUC 0.048, Age 0.042, eTIV 0.028
- Model is almost entirely a MMSE model. With MMSE 84.6% accuracy, without MMSE 64.0%.
- Example: Healthy 87-year-old with smaller brain (nWBV 0.696) classified healthy due to MMSE 27, while demented 75-year-old with larger brain (0.736) classified demented due to MMSE 23.
- File: results/shap_summary.png

### Improvement 3 (Alternative, Same Data) - Longitudinal Slopes (n=149 with >=2 visits)
- Mean nWBV slope: -0.00506 / year (brain shrinking). Mean MMSE slope: -0.386 points / year.
- By group - nWBV slope: Nondemented -0.00366, Converted -0.00571, Demented -0.00651
- By group - MMSE slope: Nondemented -0.031, Converted -0.595, Demented -0.747
- EDUC for nWBV slope: +0.0002, p=0.204 (NOT significant). EDUC for MMSE slope: +0.042, p=0.257 (NOT significant).
- Interpretation: Education predicts baseline cognition (reserve) but does NOT slow rate of atrophy or cognitive decline (maintenance). Demented decline ~2x faster in brain, ~24x faster in cognition.
- Limitation: Slopes from 2-3 visits are noisy (e.g., one subject MMSE slope +2.39/year due to 1.25-year follow-up and practice effect).
- File: results/longitudinal_slopes.csv

### Improvement 4 - Survival Analysis (Cox, n=86, 14 events / 72 censored)
- Survival data: 86 Nondemented + Converted subjects, mean duration 3.32 years (censored) vs 3.86 years (converted)
- Cox: Age HR 1.03, p=0.45; EDUC HR 0.95, p=0.66; MMSE HR 1.15, p=0.73; nWBV HR 0.01, p=0.62 (very wide CI 0.00 to 5.85e+06)
- Concordance 0.59, log-likelihood ratio test 1.74 on 4 df (p ~0.78)
- Interpretation: No variable significantly predicts time-to-conversion. This is underpowered, not proof of no effect: rule of thumb needs ~10 events per predictor, here 14 events for 4 predictors (3.5 per predictor). MMSE HR >1 is counterintuitive and reflects small-sample instability / collinearity, not that higher MMSE increases risk.
- File: results/survival_data.csv

## Honest Limitations
- n=150, n=86 for survival, n=14 conversions - small, underpowered for survival and for sex-stratified tests.
- SES and EDUC highly correlated (r=-0.726), cannot separate.
- Slopes noisy with 2-3 visits.
- No external validation on another cohort.
- No raw MRI segmentation (FreeSurfer) - not feasible on Colab.

## Files in This Repo
- README.md (this file)
- PIPELINE.md
- pipeline.txt
- results/longitudinal_change.csv
- results/conversion_change.csv
- results/brain_age_gap.csv
- results/survival_data.csv
- results/longitudinal_slopes.csv
- results/shap_summary.png
- Large data / models: Google Drive (link in repo description)

## Reproducibility
All code runs on Google Colab, open datasets only, same OASIS data throughout. No IIT Mandi data used.
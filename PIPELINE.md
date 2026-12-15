# PIPELINE.md - Project 2: MRI-based Neuroplasticity and Cognitive Aging

## Data
OASIS Longitudinal (open) -> 150 subjects, 371 visits -> Visit 1 = 150, >=2 visits = 149, Survival = 86

## Steps
1. Download OASIS Longitudinal CSV -> oasis_longitudinal.csv
2. Clean: drop missing, Visit 1 = 150, 88 Female / 62 Male, Missing SES 8
3. Cross-sectional regression (Visit 1): MMSE ~ Age + EDUC + nWBV; nWBV ~ Age + EDUC + eTIV
4. Mediation: EDUC -> nWBV -> MMSE (direct 97.5%, indirect 2.5%)
5. ML classification: Random Forest Demented vs Nondemented (with/without MMSE)
6. Conversion v2: Baseline AUROC 0.393 -> Change features AUROC 0.675
7. Brain Age: nWBV only, MAE 6.62y, gap not predictive
8. Improvement 1: Sex-stratified + SES - EDUC effect similar in both sexes; SES/EDUC multicollinearity r=-0.726
9. Improvement 2: SHAP - MMSE 0.281 dominates, nWBV 0.062, EDUC 0.048
10. Improvement 3 (Alternative, Same Data): Longitudinal slopes - nWBV -0.00506/year, MMSE -0.386/year; EDUC does NOT predict slope (p=0.204, p=0.257) - Reserve, not Maintenance
11. Improvement 4: Survival Cox (n=86, 14 events) - No variable significant, Concordance 0.59, underpowered (3.5 events/predictor)

## Outputs
- longitudinal_change.csv, conversion_change.csv, brain_age_gap.csv, survival_data.csv, longitudinal_slopes.csv, shap_summary.png
# Predicting Building CO₂ Emissions in Aragón, Spain (2015–2024)

A multiple linear regression study modeling CO₂ emissions from residential buildings in Aragón, Spain, built on nearly 180,000 official energy-certificate records — with a full statistical treatment of multicollinearity, non-normal/heteroscedastic residuals, and influential observations, not just a fitted model.

## Overview

Course project for *Análisis de Regresión* at UNI (June 2025), co-authored with Sebastian Romero. The dataset (179,853 records, 2015–2024) comes from Aragón's official energy-certification registry (aragon.es), covering each building's physical characteristics, energy consumption, and CO₂ emissions per square meter. The goal: identify which certificate variables most explain CO₂ emissions, and whether building type and pre-1950 construction carry a measurable effect.

## Why this stands out

- **Real government administrative data at scale** — not a curated teaching dataset. 179,853 raw records required deduplication, missing-value handling, one-hot encoding, unit standardization, and feature engineering (building age, consumption per m², splitting GPS coordinates) before modeling.
- **Multicollinearity diagnosed and resolved methodically**, not just flagged. Starting from 24 candidate predictors, variables were removed one at a time based on correlation matrix, VIF/tolerance, and an eigenvalue/condition-index analysis of X′X — with a documented reason for every removal — down to 18, then narrowed further by stepwise selection (16 significant) and finally to an 11-variable parsimonious model chosen via the point where R², adjusted R², and Mallows' Cp stopped improving meaningfully.
- **Residual diagnostics that actually changed the model.** The initial fit showed non-normal, fan-shaped (heteroscedastic) residuals; a Box-Cox estimate (λ̂ ≈ 0.187) pointed to a log transform, which was applied to the response and re-validated end to end (normal probability plot, residuals vs. fitted, histogram, Durbin-Watson).
- **Formal influence analysis, not eyeballed outlier removal.** Leverage (hᵢᵢ), DFFITS, COVRATIO and DFBETAS were each computed with their standard decision thresholds, combined into a single influence indicator, and used to compare a model with vs. without influential cases before deciding to exclude them.
- **Validated like a predictive model, not just fit.** A train/test split confirms the model generalizes (R² ≈ 0.769 in-sample vs. R²_pred ≈ 0.765 out-of-sample — no overfitting) and the PRESS statistic (PRESS/SST ≈ 0.40) independently supports its predictive capacity.

## Methodology

1. **Cleaning & feature engineering.** Deduplication, one-hot encoding of categorical variables (building type, building status, province), ordinal encoding of the A–G emissions/consumption labels, and derived features: building age, consumption per m², and separated GPS coordinates.
2. **Full model & global F-test.** Initial specification with 24 predictors; global significance confirmed (F = 11,539.86, p < 0.001).
3. **Multicollinearity treatment.** Correlation matrix → VIF/tolerance → eigenvalue/condition-index diagnostics, with variables removed sequentially and each removal justified individually.
4. **Variable selection.** Stepwise selection (Fin ≤ 0.001, Fout ≥ 0.005) narrowed 18 candidates to 16 significant variables; Mallows' Cp and the point of diminishing R² improvement were then used to settle on an 11-variable parsimonious model.
5. **Residual & assumption diagnostics.** Normal probability plots, residuals-vs-fitted, histograms, and Durbin-Watson for autocorrelation — repeated after a Box-Cox-motivated log transform of the response.
6. **Influence analysis.** Leverage, DFFITS, COVRATIO, and DFBETAS computed against their formal thresholds; models with and without influential observations compared before finalizing the dataset.
7. **Categorical/interaction exploration.** Interactions between building type and days-to-expiration, and between building age and both emission year and latitude, were tested; several were statistically significant but inflated VIF unacceptably and were dropped in favor of a simpler, stable main-effects model.
8. **Validation.** Train/test R² comparison and PRESS statistic to confirm out-of-sample predictive capacity.

## Results

**Final model** (log-transformed response, fit after removing influential observations): **Año_emisión, Días_hasta_expiración, coord_y (latitude), Clasificación_Emisiones (ordinal), Tipo_edificio (bloque completo / local / unifamiliar), and Muy_antiguo** (pre-1950 indicator).

| Check | Result |
|---|---|
| R² / adjusted R² (training) | 0.7688 / 0.7688 |
| R² (test, held out) | 0.7650 — confirms no overfitting |
| PRESS / SST | 0.40 — good predictive capacity |
| Durbin-Watson | ≈1.7 — no meaningful autocorrelation |
| Influential observations | 93.3% of cases met no influence criterion; the rest were reviewed and excluded |

With the emissions classification further dummy-encoded, the model's explanatory power rose to **R² = 0.776 (F = 44.06, all predictors p < 0.001)**.

**Findings:** the ordinal emissions classification (A–G) is the single strongest predictor. Buildings classified as "Bloque completo" and "Local" show consistently higher predicted emissions than "Unifamiliar" or other categories. Buildings built before 1950 show a measurable, if modest, positive association with emissions — supported both by the fitted coefficient and by graphical evidence, even though the richer age×year and age×location interaction terms were ultimately excluded for inflating multicollinearity.

## Repository layout

```
Paper/
  Paper_Proyecto_CO2_prediction_Regresión.pdf   Full write-up: methodology, diagnostics, results, conclusions
Anexos/
  Anexo 1. Base de datos (LINK).docx             Link to the full dataset (hosted externally; not included in the repo)
  Anexo 2. Diccionario de variables.pdf           Data dictionary for the raw variables
  Anexo 3. Cp_Mallows.xlsx                        Mallows' Cp behind the stepwise model comparison
  Anexo 4. Analisis_CO2_sin_valores_de_influencia.ipynb - Colab.pdf   Python (pandas/statsmodels) implementation: cleaning, dummy encoding, regression, and the full influence-diagnostics pipeline
```

## Authors

Ibeth Sofia Dextre Simangas, Sebastian Matias Romero Davila.

## Future work (per the paper)

Replicate the model on other regions to test generalization; compare against machine-learning alternatives (decision trees, random forests, regularized regression) that don't require the strict linearity/normality assumptions; and enrich the feature set with variables the current administrative dataset lacks — occupancy, insulation quality, HVAC systems, and renewable energy sources.

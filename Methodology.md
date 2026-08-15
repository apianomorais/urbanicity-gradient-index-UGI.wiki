# UGI Methodology

This page provides a detailed explanation of the mathematical formulation and validation of the Urbanicity Gradient Index (UGI).

## Overview

The UGI combines four dimensions to produce a continuous score from 0 to 100:

| Component | Maximum Points | Function Type |
|-----------|----------------|---------------|
| Population Size | 40 | Sigmoid |
| Population Density | 10 | Exponential |
| Distance to Urban Center | 10 | Linear Decay |
| Infrastructure | 40 | Weighted Sum (PCA) |
| Total | 100 | - |

## 1. Population Size Score (S_N)

Uses a sigmoid function:

S_N = W_N / (1 + exp(-alpha * (log10(N) - log10(R_N))))

Where:
- W_N = 40 (maximum weight)
- N = population size
- R_N = 2000 (inflection point)
- alpha = 2 (steepness parameter)

## 2. Population Density Score (S_D)

Uses an exponential function with diminishing returns:

S_D = W_D * (1 - exp(-beta * D))

Where:
- W_D = 10 (maximum weight)
- D = population density (people/km²)
- beta = 0.001 (decay rate)

## 3. Distance Score (S_L)

Uses a linear decay function:

S_L = W_L * max(0, (L_max - L) / L_max)

Where:
- W_L = 10 (maximum weight)
- L = distance to nearest urban center (km)
- L_max = 50 km (threshold)

Localities beyond 50 km receive a score of 0 for this component.

## 4. Infrastructure Score (S_I)

A weighted sum of 37 binary infrastructure variables:

S_I = sum(w_i * I_i)

Where:
- w_i = PCA-derived weight for variable i
- I_i = 1 if present, 0 if absent
- Maximum S_I = 40 points

Weights are calculated using Principal Component Analysis (PCA):

w_i = W_I * (sigma1 * |loading_PC1_i| + sigma2 * |loading_PC2_i|) / sum(importance)

## 5. Final UGI Score

UGI = S_N + S_D + S_L + S_I

## Interpretation

| Score Range | Classification |
|-------------|----------------|
| 76 – 100 | Highly Urban |
| 51 – 75 | Urban |
| 26 – 50 | Semi-Rural (transitional) |
| 0 – 25 | Rural |

## Validation

### Classification Accuracy
- Cohen's kappa: 1.00 (perfect agreement)
- ROC AUC: 1.00

### Robustness Testing
- 5,000 simulations across sample sizes (50, 60, 70, 80, 90 localities)
- Mean Absolute Error (MAE) < 0.25 UGI points at minimum sample size
- Correlation: 1.000 across all simulations

### Factor Analysis
- Five factors explained 100% of variance
- First three factors explained 85.6% of variance

## Reference

For full methodological details, see the original article:

Rangel, J.M.L., Morais, A.F. & Ramos, M.A. Beyond binary urban-rural classifications: a continuous urbanicity gradient index. Front. Urban Rural Plan. 4, 18 (2026).
https://doi.org/10.1007/s44243-026-00089-2

[⬅️ Back to Home](Home)
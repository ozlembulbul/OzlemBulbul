# Estimating chronological age from DNA methylation

**Forensic epigenetics** · Four published studies, 2024–2026

How well does a DNA methylation model estimate chronological age when the tissue, health status or exposure history of the people tested differs from the original study setting?

## From model development to evaluation

| Study | Research question |
|---|---|
| [Blood, 2024](https://doi.org/10.1111/1556-4029.15478) | How can methylation measurements in blood be combined to predict age? |
| [Semen, 2024](https://doi.org/10.1002/elps.202400054) | How robust is a tissue-specific model under environmental challenges? |
| [Leukemia, 2026](https://doi.org/10.1007/s12024-026-01238-1) | How accurately does a six-CpG model trained on healthy blood predict age in people with leukemia? |
| [Buccal swabs, 2026](https://doi.org/10.1111/1556-4029.70523) | How does age prediction error vary with alcohol consumption in a buccal swab study? |

## What the published errors tell us

**Blood and leukemia.** In [47 participants with leukemia](https://pubmed.ncbi.nlm.nih.gov/42053891/), the mean absolute error (MAE) was 9.74 years (95% CI 7.14–12.29). The root mean squared error (RMSE) was 13.11 years. RMSE gives larger errors more weight.

**Buccal swabs and alcohol consumption.** The [three-CpG model](https://pubmed.ncbi.nlm.nih.gov/43040784/) used markers in SLC12A5, ASPA and FHL2. The reported MAE was 7.7 years in the development group of 90 non-drinkers and 9.9 years in the evaluation group of 62 regular drinkers. The groups differed in age distribution and in their roles in model development and evaluation. The observed difference alone cannot establish causation.

These studies used different samples and models. Their errors should be interpreted within each study. A discrepancy between predicted and chronological age does not by itself demonstrate accelerated biological aging.

## Why report both bias and absolute error?

This original base R exercise uses four invented observations. All ages are in years.

```r
age <- c(30, 40, 50, 60)
predicted <- c(34, 36, 58, 52)
error <- predicted - age
round(c(bias = mean(error),
        MAE = mean(abs(error)),
        RMSE = sqrt(mean(error^2))), 2)
```

The signed errors cancel, so bias is zero. Yet the predictions miss by **6 years on average** in absolute terms, with an RMSE of **6.32 years**.

This page summarizes published findings and illustrates evaluation metrics. It contains no participant records or fitted prediction models.

[Research portfolio](https://github.com/ozlembulbul)

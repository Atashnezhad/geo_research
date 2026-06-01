# R07 — Rock-Mechanics Parameter Prediction from Vibration-While-Drilling Spectral Features

**Song et al. (2025) — Applied Geophysics**

> ⚠️ **Author correction:** Verified lead author is **Jia-kang Song** (corresponding author: Jian-ning Wang). Full author list: Song, Wang, Ma, Xue, Cai, Kong, Gao. Earlier draft incorrectly labelled this "Liu et al."

## Plain-English Summary
Collected **three-component vibration-while-drilling (VWD)** signals and extracted spectral features (dominant frequency, low-frequency energy, spectral centroid). Mapped them to rock mechanical parameters via **ridge regression**. The **low-frequency (0–20 Hz) energy** correlated strongly with rock strength.

## Citation
- **Authors:** Song, J.; Wang, J.; Ma, Z.; Xue, Y.; Cai, R.; Kong, F.; Gao, L.
- **Year:** 2025
- **Journal:** *Applied Geophysics*, 23(1):99–108
- **DOI:** 10.1007/s11770-025-1336-3
- **Link:** https://link.springer.com/article/10.1007/s11770-025-1336-3

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2025) |
| Setting | Lab experiments on tuff specimens |
| Industry | General drilling |
| Approach | Hybrid (signal processing + ridge regression) |
| Dataset | Multiple lithologies; validated on tuff |

## Input Features

| Feature | Description |
|---|---|
| Three-axis accelerometer | Raw VWD signal |
| Dominant frequency | Spectral peak |
| **Low-frequency (0–20 Hz) energy** | Strongest correlation with strength |
| Spectral centroid | Spectral "center of mass" |

## Target / Output Features

| Target | Description |
|---|---|
| Rock mechanical parameters | Strength / stiffness suite |
| Lithology-dependent stiffness | Implicit elastic indicator |

> Note: abstract refers to "rock mechanical parameters" generally; specific UCS/E numbers would be inside the paywalled full text.

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Hybrid |
| ML used | Ridge regression |
| Real-time capable | Yes (after feature extraction) |
| Lab or field | Lab |

## Key Finding
Mean R² > 0.80 on tuff validation. Spectral descriptors outperform conventional drilling parameters; **0–20 Hz vibration energy is the strongest strength-sensitive band**.

## Why This Matters for Lit Review
Concrete, actionable spectral feature engineering for rock mechanics. Notably **low-frequency-dominant** — useful contrast with high-frequency lineage (R03 Zhao, R09 Senjoba, P10 HFTO).

## Verbatim Quotes from Source *(ABSTRACT-ONLY — paywalled at Springer)*
> "To enable real-time prediction of rock mechanical parameters during drilling, this study proposes a method based on vibration-while-drilling (VWD) spectral features."
— *Abstract*

> "Three-component vibration signals were collected experimentally, and their dominant frequency, low-frequency energy, and spectral centroid were extracted as predictors."
— *Abstract*

> "A ridge regression model was developed to map these spectral features to rock mechanical parameters."
— *Abstract*

> "Compared with conventional drilling parameters, the spectral descriptors capture lithology-dependent stiffness more effectively, with the low-frequency (0–20 Hz) energy showing a strong correlation with rock strength."
— *Abstract*

> "Validation on tuff specimens achieved high accuracy (mean R² > 0.80) and stable calibration between predicted and measured values."
— *Abstract*

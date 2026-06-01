# R08 — GA-BP Neural Network for UCS Prediction from Drill-Bit Vibration

**Liu Heqing et al. (2024) — Chinese Journal of Geotechnical Engineering**

## Plain-English Summary
Extracted time- and frequency-domain eigenvalues (via FFT) from drill-bit vibration on five common rocks (granite, limestone, shale, sandstone, coal) and used a **Genetic Algorithm–optimized BP neural network (GA-BP)** to predict UCS. GA improved R² by 9.4% over plain BP.

## Citation
- **Authors:** LIU Heqing; LIU Jiankang; HAO Jian; ZHENG Yining; XIAO Yong; HU Hui; LUAN Xuekun
- **Year:** 2024
- **Journal:** *Chinese Journal of Geotechnical Engineering*, 47(8):1700–1710
- **DOI:** 10.11779/CJGE20240378
- **Link:** https://cgejournal.com/en/article/doi/10.11779/CJGE20240378?viewType=HTML

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2024) |
| Setting | Lab drilling on five rock types |
| Industry | Geotechnical / mining |
| Approach | **Data-driven (GA-optimized BP NN)** |
| Dataset | Granite, limestone, shale, sandstone, coal |

## Input Features

| Feature | Description |
|---|---|
| Time-domain eigenvalues | RMS, kurtosis, etc. |
| Frequency-domain eigenvalues | FFT-derived |

## Target / Output Features

| Target | Description |
|---|---|
| **UCS** | Unconfined Compressive Strength |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Data-driven** |
| ML used | GA-BP (Genetic Algorithm + BP neural network) |
| Real-time capable | Yes (post-training) |
| Lab or field | Lab |

## Key Finding
GA optimization improved R² by **9.4%** over plain BP (training R² ≈ 0.778).

## Why This Matters for Lit Review
Quantifies the value of NN tuning for vibration → UCS, with a clear baseline.

## Verbatim Quotes from Source *(ABSTRACT-ONLY — full text paywalled, Chinese-language)*
> "In order to reveal the response relationship between the vibrating signals with drilling and the uniaxial compressive strength(UCS) of rock and to realize the rapid sensory prediction of the UCS, a hybrid genetic algorithm optimization (GA-BP) artificial neural network rapid prediction method for the UCS is proposed based on the vibrating signals with drilling."
— *Abstract*

> "The Fourier transform and mathematical operations are used to extract the eigenvalues of the vibrating signals of granite, limestone, shale, sandstone and coal in the time and frequency domains to establish different neural network prediction models and to analyze and compare the prediction performance of each model."
— *Abstract*

> "The results show that the coefficient of determination R² of the GA-BP neural network model optimized by the genetic algorithm for the training set is 0.778, which is improved by 9.4% compared with that by the BP neural network model."
— *Abstract*

> "The proposed model has a good prediction capability for the UCS, and the method used provides a new technological path for the development of intelligent and automated techniques for rapid [prediction of UCS]."
— *Abstract (truncated as displayed publicly)*

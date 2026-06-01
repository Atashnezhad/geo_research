# R02 — Rock Strength Prediction in Real-Time While Drilling Employing Random Forest and Functional Network Techniques

**Gamal, Alsaihati, Elkatatny, Haidary, Abdulraheem (2021)**

> ⚠️ **Corrections after full verification:**
> - Final ASME-published title is *"Rock Strength Prediction in Real-Time While Drilling Employing Random Forest and Functional Network Techniques"* (NOT the ResearchGate-listed UCS title).
> - Reported metric is **R = 0.99** (correlation coefficient), not R² > 0.98.

## Plain-English Summary
Trained two ML models — **PCA-based Random Forest** and **Functional Network** — to predict UCS in real time from surface MWD drilling data. Achieved correlation R = 0.99 (RF) and R = 0.97 (FN). Validation on a separate well in the same field held R ≈ 0.99 / 0.96.

## Citation
- **Authors:** Gamal, H.; Alsaihati, A.; Elkatatny, S.; Haidary, S.; Abdulraheem, A.
- **Year:** 2021
- **Journal:** *Journal of Energy Resources Technology*, 143(9):093004
- **DOI:** 10.1115/1.4050843
- **Link:** https://doi.org/10.1115/1.4050843

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2021) |
| Setting | Field surface MWD data |
| Industry | Oil & Gas |
| Approach | **Data-driven (PCA + RF, FN)** |
| Dataset | 2333 training points (well A) + 1300 validation points (well B) |

## Input Features

| Feature | Description |
|---|---|
| WOB | Weight on bit |
| RS / RPM | Rotation speed |
| T | Drilling torque |
| SPP | Standpipe pressure |
| Q | Mud pumping rate |
| ROP | Rate of penetration |

> Note: surface measurements, not near-bit acceleration. Included as a benchmark.

## Target / Output Features

| Target | Description |
|---|---|
| **UCS** | Unconfined compressive strength |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Data-driven** |
| ML used | PCA-based Random Forest, Functional Networks |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Finding
RF (PCA): R = 0.99, AAPE = 4.3% (train); R = 0.99, AAPE = 4% (validation).
FN: R = 0.97, AAPE = 8.5% (train); R = 0.96, AAPE = 7.9% (validation).

## Why This Matters for Lit Review
Strong, well-documented benchmark for ML-based UCS prediction from surface drilling data — what vibration-augmented models should compare against.

## Verbatim Quotes from Source *(ABSTRACT-ONLY — paywalled at ASME)*
> "The rock unconfined compressive strength (UCS) is one of the key parameters for geomechanical and reservoir modeling in the petroleum industry."
— *Abstract*

> "Random forest (RF) based on principal component analysis (PCA), and functional network (FN) techniques were employed to build two UCS prediction models based on the drilling data such as weight on bit (WOB), drill string rotating speed (RS), drilling torque (T), stand-pipe pressure (SPP), mud pumping rate (Q), and the rate of penetration (ROP)."
— *Abstract*

> "The models were built using 2333 data points from well (A) with 70:30 training to testing ratio. The models were validated using unseen dataset (1300 data points) of well (B) which is located in the same field and drilled across the same complex lithology."
— *Abstract*

> "The overall accuracy for PCA-based RF was R of 0.99 and AAPE of 4.3%, and for FN yielded R of 0.97 and AAPE of 8.5%. The validation results showed that R was 0.99 for RF and 0.96 for FN, while the AAPE was 4% and 7.9% for RF and FN models, respectively."
— *Abstract*

> "The developed PCA-based RF and FN models provide an accurate UCS estimation in real-time from the drilling data, saving time and cost, and enhancing the well stability by generating UCS log from the rig drilling data."
— *Abstract*

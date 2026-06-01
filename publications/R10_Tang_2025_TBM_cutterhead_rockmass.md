# R10 — Tunnel-Face Rock-Mass Class Identification from TBM Cutterhead Vibration

**Tang et al. (2025) — Scientific Reports**

## Plain-English Summary
Monitored a tunnel boring machine's (TBM) **cutterhead vibration** during tunneling. Built an end-to-end deep-learning model (1D-CNN + BiLSTM + self-attention, with multi-scale 1DCNN inspired by Inception-v2) that classifies rock-mass class at the tunnel face in real time. Achieved **95.89% test accuracy**, outperforming both traditional ML and other DL architectures.

## Citation
- **Authors:** Tang, Q.; Hu, Q.; Wang, G.; Liu, X.; Huang, P.
- **Year:** 2025
- **Journal:** *Scientific Reports*, 15:11563
- **DOI:** 10.1038/s41598-025-96875-x
- **Link:** https://www.nature.com/articles/s41598-025-96875-x

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2025) |
| Setting | TBM tunneling field data |
| Industry | Tunneling / underground construction |
| Approach | **Data-driven (1DCNN + BiLSTM + self-attention)** |
| Dataset | 45 raw signals → 450 segmented identifications |

## Input Features

| Feature | Description |
|---|---|
| Axial cutterhead acceleration | On cutterhead, installation radius 2.33 m |
| Radial cutterhead acceleration | On cutterhead |
| Tangential cutterhead acceleration | On cutterhead |

## Target / Output Features

| Target | Description |
|---|---|
| **Rock-mass class** | Tunnel-face geomechanical classification |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Data-driven (end-to-end DL)** |
| ML used | 1DCNN (Inception-v2-inspired) + BiLSTM + self-attention |
| Real-time capable | Yes (field-deployable) |
| Lab or field | **Field (TBM project)** |

## Key Finding
95.89% test-set accuracy vs 85.34% for traditional ML; 95.11% accuracy / 94.8% F1-Score on validation with 450 segmented identifications.

## Why This Matters for Lit Review
Closest analog to **in-bit sensing** in the tunneling domain. Open-access, field-scale, with all numbers verifiable from the article.

## Verbatim Quotes from Source *(OPEN ACCESS — Sci. Rep.)*
> "Rapid identification of the rock mass condition at the tunnel face is a key problem for TBM operating parameters optimization and subsequent tunnel support measures selection."
— *Abstract*

> "In this study, an end-to-end deep learning (DL) method was developed for rock mass class identification of TBM tunnel working faces based on the measurement of TBM cutterhead vibration signals, including cutterhead vibration signal measurement, signal preprocessing, model training and optimization, and application verification."
— *Abstract*

> "The model combines the advantages of 1DCNN, BiLSTM, and self-attention mechanisms, where the structural innovation of 1DCNN inspired by Inception v2 for multi-scale feature extraction."
— *Abstract*

> "The accuracy on the test set is 95.89% compared to 85.34% for a traditional ML model, and it has better performance than other DL model architectures."
— *Abstract*

> "The data acquisition module was installed on the back of the cutterhead to measure the axial, radial, and tangential accelerations as shown in Fig. 5. The installation radius was 2.33 m."
— *Installation of the cutterhead vibration monitoring system*

> "A total of 45 original vibration signals were automatically collected in this section. After signal segmentation (20 s), 450 times rock mass identifications were performed, achieving 95.11% accuracy and a 94.8% F1-Score."
— *Model validation*

> "It enables real-time ground condition detection at the tunnel face without interrupting operations, allowing timely TBM parameter adjustments."
— *Conclusion*

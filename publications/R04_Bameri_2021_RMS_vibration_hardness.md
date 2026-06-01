# R04 — Predicting Rock Texture and Hardness Using Vibration Measurement While Drilling

**Bameri et al. (2021) — Bull. Eng. Geol. Environ.**

## Plain-English Summary
Simple but rigorous lab study: drill different rocks, compute the **RMS of vibration acceleration**, and correlate it with the rock's texture coefficient, Vickers hardness, and Schmidt rebound. They found a clear linear relationship — strongest for texture coefficient, weakest for Schmidt rebound.

## Citation
- **Authors:** Bameri, A., Cheraghi Seifabad, M., Hoseinie, S.H.
- **Year:** 2021
- **Journal:** Bulletin of Engineering Geology and the Environment, 80, **8311–8318** *(corrected page range)*
- **DOI:** 10.1007/s10064-021-02465-2
- **Link:** https://link.springer.com/article/10.1007/s10064-021-02465-2

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2021) |
| Setting | Lab drill rig |
| Industry | Mining / general rock mechanics |
| Approach | Physics-statistical (regression) |
| Dataset | Multiple rock samples |

## Input Features

| Feature | Description |
|---|---|
| RMS of vibration acceleration | Single scalar per rock-drill test |

## Target / Output Features

| Target | Description |
|---|---|
| **Texture coefficient (TC)** | Petrographic texture metric (strongest correlation) |
| **Vickers hardness** | Microhardness |
| **Schmidt rebound number** | Surface hardness (weakest correlation) |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Physics-statistical |
| ML used | Linear regression |
| Real-time capable | Yes (simple computation) |
| Lab or field | Lab |

## Key Finding
RMS vibration linearly correlates with rock hardness/texture. Texture coefficient correlation is the strongest — RMS encodes grain-scale heterogeneity well.

## Why This Matters for Lit Review
Cleanest "single feature → hardness" baseline. Anyone using sophisticated features should compare lift over this simple RMS regression.

## Verbatim Quotes from Source *(ABSTRACT-ONLY — paywalled at Springer)*
> "Rock hardness and texture are two dominant factors controlling such engineering characteristics of rocks as drillability, blastability, and machinability."
— *Abstract*

> "For this purpose, 10 different rock types were studied. The texture coefficient, Vickers hardness, and Schmidt hammer rebound number were tested and assigned to each rock type."
— *Abstract*

> "As a standard method for vibration analysis, the 'root mean square (RMS)' value was applied to present the vibration level in each rock type."
— *Abstract*

> "The regression analysis revealed that, totally, the RMS values of vibration did have linear correlations with the texture coefficient, Vickers hardness, and Schmidt hammer rebound number."
— *Abstract*

> "The most reliable correlation was found between vibration and rock texture, while the weakest one was between vibration while drilling and Schmidt hammer rebound number. Therefore, vibration while drilling can be measured based on the texture coefficient."
— *Abstract*

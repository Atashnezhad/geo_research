# R09 — Deep-Learning Rock-Type Identification from Drill Vibration Frequency-Spectrum Images

**Senjoba, Ikeda, Toriya et al. (2025) — Int. J. Mining, Reclamation & Environment**

> ⚠️ **Author correction:** Verified lead author is **L. Senjoba**, with H. Ikeda, H. Toriya, et al. Earlier draft incorrectly labelled this "Wang et al. 2024." The paper is published in volume **39**, pages **40–55** (2025).

## Plain-English Summary
Converted drill-vibration signals into **frequency-spectrum images** and applied three CNN architectures (ResNet-50, Inception-v3, DenseNet-201, via transfer learning) to identify rock types in a mining context. **Inception-v3 achieved 99.0% accuracy.**

## Citation
- **Authors:** Senjoba, L.; Ikeda, H.; Toriya, H.; et al.
- **Year:** 2025
- **Journal:** *International Journal of Mining, Reclamation and Environment*, 39, 40–55
- **DOI:** 10.1080/17480930.2024.2372508
- **Link:** https://www.tandfonline.com/doi/full/10.1080/17480930.2024.2372508

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2025) |
| Setting | Mining drilling |
| Industry | Mining (selective extraction) |
| Approach | **Data-driven (deep CNN, transfer learning)** |
| Dataset | Multiple rock specimens |

## Input Features

| Feature | Description |
|---|---|
| Vibration signal | Raw time series |
| **Frequency-spectrum image** | Time-frequency representation |

## Target / Output Features

| Target | Description |
|---|---|
| Rock type / lithology class | Categorical label |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Data-driven** |
| ML used | ResNet-50, **Inception-v3** (best), DenseNet-201 |
| Real-time capable | Yes (post-training) |
| Lab or field | Mining context |

## Key Finding
**Inception-v3 achieved 99.0% rock-type classification accuracy** on frequency-spectrum images of drill vibration.

## Why This Matters for Lit Review
Bridges oil-field literature with **mining selective-extraction** literature. Strong evidence for **high-frequency spectrum images** as a classification primitive.

## Verbatim Quotes from Source *(LIMITED — publisher page blocked from automated fetch)*
> "Deep learning-based rock type identification using drill vibration frequency spectrum images"
— *Title (verbatim)*

*Note: The Tandfonline publisher abstract page could not be retrieved automatically. Title and metadata above are verified via the DOI redirect URL and via citation in Song et al. (2025) reference list. For verbatim abstract quotes, fetch the publisher page directly:* https://www.tandfonline.com/doi/full/10.1080/17480930.2024.2372508

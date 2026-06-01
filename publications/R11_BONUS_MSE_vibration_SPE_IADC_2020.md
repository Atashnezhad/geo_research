# R11 (Bonus) — Accounting for Hydraulics and Vibration in MSE Calculations to Estimate Formation Properties

**SPE/IADC 2020**

## Plain-English Summary
Classic Teale Mechanical Specific Energy (MSE) assumes the drilling power all goes into rock cutting — but a chunk goes into vibration and hydraulics. This paper **corrects MSE for vibration losses** and shows the vibration-corrected MSE then correlates much better with rock CCS than raw MSE does.

## Citation
- **Authors:** Trivedi, A. S.; Clarkson, C. R.; Shor, R. J.
- **Year:** 2020
- **Venue:** IADC/SPE International Drilling Conference and Exhibition, Galveston, TX
- **Paper No.:** SPE-199672-MS / DOI: 10.2118/199672-MS
- **Link:** https://onepetro.org/SPEDC/proceedings-abstract/20DC/3-20DC/D102S000R001/446773

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2020) |
| Setting | Field drilling data |
| Industry | Oil & Gas |
| Approach | **Hybrid (physics-correction of Teale MSE with vibration term)** |
| Dataset | Field |

## Input Features

| Feature | Description |
|---|---|
| WOB | Weight on bit |
| Torque | Bit torque |
| RPM | Rotation |
| ROP | Penetration rate |
| Vibration signals | To compute the vibration-loss correction |
| Hydraulics signals | To compute hydraulic-loss correction |

## Target / Output Features

| Target | Description |
|---|---|
| **Corrected MSE** | Vibration- and hydraulics-corrected |
| **CCS** | Confined Compressive Strength |
| Formation property estimates | Derived from corrected MSE |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Hybrid** (Teale MSE physics + vibration correction term) |
| ML used | No (physics-driven) |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Finding
**Vibration-corrected MSE correlates strongly with rock CCS** — raw MSE alone systematically biases the estimate when vibration is significant.

## Why This Matters for Lit Review
Bridge between classical Teale (1965) MSE foundation and modern vibration-aware geomechanics estimation. Important "physics-based competitor" to ML approaches.

## Verbatim Quotes from Source
> ⚠️ **Verbatim quotes could not be extracted automatically — the OnePetro abstract page was blocked from the automated fetcher.** Metadata above (authors, paper number, DOI, venue) is verified via WebSearch / Crossref. To get verbatim text, fetch the OnePetro abstract page directly:
>
> https://onepetro.org/SPEDC/proceedings-abstract/20DC/3-20DC/D102S000R001/446773

According to the WebSearch summary (paraphrased, not verbatim): the paper introduces **Hydraulic Specific Energy (HSE)** and **Vibration Specific Energy (VSE)** as correction terms to Teale's MSE so that the corrected MSE more accurately reflects rock CCS. Verify the exact wording in the publisher abstract before citing.

# R05 — Predicting Hard-Rock Geomechanical Properties Using Acoustic and Vibration Drilling Signals

**Khoshouei & Bagherpour (2021) — Geotech. Geol. Eng.**

> ⚠️ **Author correction:** Verified authors are **Mehrbod Khoshouei** and **Raheb Bagherpour** (Dept. of Mining Engineering, Isfahan University of Technology). Earlier draft incorrectly attributed this paper to "Rajabi, Vafaee et al."
>
> ⚠️ **Target correction:** The abstract states the targets are **UCS, BTS (Brazilian Tensile Strength), and SRN (Schmidt rebound)** — NOT Young's modulus.

## Plain-English Summary
Recorded **acoustic + vibration** signals during drilling of hard-rock samples. Extracted Sound Pressure Level (SPL), First Dominant Frequency (FDF), and Vibration Level (VL), then used multivariable regression to predict UCS, BTS, and SRN. Found acceptable correlations across all three rock properties.

## Citation
- **Authors:** Khoshouei, M.; Bagherpour, R.
- **Year:** 2021 (online 21 Oct 2020)
- **Journal:** *Geotechnical and Geological Engineering*, 39, 2087–2099
- **DOI:** 10.1007/s10706-020-01611-z
- **Link:** https://link.springer.com/article/10.1007/s10706-020-01611-z

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2021) |
| Setting | Lab hard-rock samples |
| Industry | Mining / rock mechanics |
| Approach | Multi-modal regression hybrid |
| Dataset | Multiple hard-rock specimens |

## Input Features

| Feature | Description |
|---|---|
| **SPL** | Sound Pressure Level (acoustic) |
| **FDF** | First Dominant Frequency (acoustic — frequency-domain) |
| **VL** | Vibration Level (acceleration) |

## Target / Output Features

| Target | Description |
|---|---|
| **UCS** | Unconfined compressive strength |
| **BTS** | Brazilian Tensile Strength |
| **SRN** | Schmidt rebound number |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Hybrid (multivariable regression) |
| ML used | Regression |
| Real-time capable | Yes (after feature extraction) |
| Lab or field | Lab |

## Key Finding
Multi-modal (acoustic + vibration) sensing predicts UCS, BTS, and SRN with acceptable correlation. Method is presented as inexpensive, non-destructive, and real-time-capable.

## Why This Matters for Lit Review
Best example of **sensor-fusion (acoustic + vibration)** for hard-rock geomechanics. The First Dominant Frequency feature also signals **high-frequency content as a usable predictor**.

## Verbatim Quotes from Source *(ABSTRACT-ONLY — paywalled at Springer)*
> "The purpose of this paper is to find a method for predicting and determining the geomechanical properties of hard rocks during the drilling operation."
— *Abstract*

> "After the preparation of the rock samples, acoustic and vibration signals propagated during the drilling process were recorded and processed."
— *Abstract*

> "Sound Pressure Level (SPL), First Dominant Frequency (FDF), and Vibration Level (VL) were selected as predictor variables for measuring and predicting Uniaxial Compressive Strength (UCS), Brazilian Tensile strength (BTS) and Schmidt rebound number (SRN) by multivariable regression."
— *Abstract*

> "Results of statistical analysis show that there is an acceptable correlation coefficient between rock properties and properties of acoustic and vibration signals of the rock drilling operation."
— *Abstract*

> "Hence, this method can be used as a relatively inexpensive, non-destructive, reliable and real-time method in large-scale mining or civil operation for predicting the rock properties."
— *Abstract*

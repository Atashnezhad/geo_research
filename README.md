# Literature Review: In-Bit Vibration & Acceleration Sensing for Rock Geomechanical Property Estimation

Compiled: 2026-05-31. Last updated with verbatim quotes + author corrections: 2026-05-31.

This is a literature-review workspace covering patents and peer-reviewed publications that use **acceleration / vibration data from in-bit (or near-bit) sensors during drilling** to estimate **geomechanical properties of rock** — UCS, CCS, hardness, lithology, elastic moduli, drillability, bedding-layer identification, rock-mass class, etc.

**Click any title to open the full markdown summary.** Every file contains a *Verbatim Quotes from Source* section so you can copy/paste a quote into the original PDF or publisher page to verify the claim.

---

## ⭐ Highlighted Section — Works that use HIGH-FREQUENCY data to predict rock geomechanical properties

These are the works in this review that explicitly use **high-frequency vibration / acoustic / spectral content** (frequency ranges above the low-frequency drilling regime — i.e., above the ~0–20 Hz "tool state" band, into the spectral / kHz / acoustic-emission territory) to infer rock properties.

| # | Source | What "high-frequency" means here | Why it qualifies |
|---|---|---|---|
| **P03** | US7404456B2 — Halliburton (FFT of bit acoustic) | **FFT spectra of bit-generated acoustic signal** | Patent explicitly applies FFT to bit-generated acoustic signal to identify rock strength / lithology. *"In at least one embodiment, processor 350 performs Fourier transform on the signals received at sensors 310-330 using of a Fast Fourier Transform (FFT) to generate FFT data. Processor 350 then applies a strata identification algorithm to the FFT data."* |
| **P10** | US11905828B1 — Halliburton (torsional vibration → UCS/CCS per layer) | **HFTO (High Frequency Torsional Oscillation) + HFTN (High Frequency Torsional Noise)** | Explicitly names HFTO/HFTN: *"the four types of torsional vibrations are stick-slip vibration (SS), low frequency torsional oscillation (LFTO), high frequency torsional oscillation (HFTO), and high frequency torsional noise (HFTN)."* Each lithology layer is associated with a type of torsional vibration. |
| **P11** | US11486202B2 — Saudi Aramco (Acoustic Emission on PDC bit) | **Acoustic emission (kHz–MHz)** | AE is inherently a high-frequency measurement (tens of kHz – MHz). The patent measures AEs from cutting-element micro-/macroscale changes during drilling. |
| **R03** | Zhao et al. 2020 — CNN on vibration spectra | **High-frequency band of vibration carries the lithology signal** | Strongest direct statement: *"The lower frequency band reflects the working status of the drilling tool, and a higher frequency band reflects the lithological characteristics."* CNN exploits the high-frequency band specifically for lithology. |
| **R05** | Khoshouei & Bagherpour 2021 — Acoustic + vibration | **First Dominant Frequency (FDF) of acoustic signal** | FDF is an explicit spectral / high-frequency descriptor in the predictor set. *"Sound Pressure Level (SPL), First Dominant Frequency (FDF), and Vibration Level (VL) were selected as predictor variables…"* |
| **R08** | Liu Heqing et al. 2024 — GA-BP NN on FFT features | **FFT-derived frequency-domain eigenvalues** | *"The Fourier transform and mathematical operations are used to extract the eigenvalues of the vibrating signals … in the time and frequency domains."* Frequency-domain features feed the NN that predicts UCS. |
| **R09** | Senjoba et al. 2025 — Inception-v3 on spectrum images | **Frequency-spectrum images of drill vibration** | CNNs classify rock type from frequency-spectrum images — the entire feature space is spectral / high-frequency. |
| **R10** | Tang et al. 2025 — TBM cutterhead vibration | **Multi-scale 1DCNN feature extraction over raw accelerations** | End-to-end DL on raw axial / radial / tangential cutterhead acceleration. Multi-scale (Inception-v2-inspired) extractor learns features across frequency scales including the high-frequency band. |

**Contrast — works that explicitly emphasize LOW-frequency:**
- **R07 (Song et al. 2025)** — explicitly says the **0–20 Hz** energy band correlates most strongly with rock strength. *"the low-frequency (0–20 Hz) energy showing a strong correlation with rock strength."* Useful comparison point against the high-frequency lineage above.

---

## How to read this folder

- `patents/` — granted patents (10 core + 1 bonus)
- `publications/` — peer-reviewed journal & conference papers (10 core + 1 bonus)
- Each file follows the same template: plain-English summary, citation, input-feature table, target-feature table, approach classification, key finding, *and a Verbatim Quotes section*.

---

## Patents — Quick Index

| # | Patent | Year | Approach | Primary Targets | File |
|---|---|---|---|---|---|
| P01 | US4903245A — Downhole vibration monitoring | 1990 | Physics | Vibration severity (foundational) | [P01](patents/P01_US4903245A_downhole_vibration_monitoring.md) |
| P02 | US5226332A — Vibration monitoring system (Baker Hughes) | 1993 | Physics | Axial/lateral/torsional decomposition | [P02](patents/P02_US5226332A_vibration_monitoring_drillstring.md) |
| P03 | US7404456B2 — Rock properties while drilling (Halliburton) ⭐ HF | 2008 | Physics (FFT) | Lithology, strength, fluid | [P03](patents/P03_US7404456B2_rock_properties_while_drilling.md) |
| P04 | US7650241B2 — Dynamic downhole as lithology indicator (Baker Hughes) | 2010 | Hybrid | Lithology, shear strength, drillability | [P04](patents/P04_US7650241B2_dynamic_downhole_lithology_indicators.md) |
| P05 | US9567844B2 — Multiple accelerometer-pair dynamics (Weatherford) | 2017 | Physics | Vibration mode + formation response | [P05](patents/P05_US9567844B2_drillstring_dynamics_accel_pairs.md) |
| P06 | US8757291B2 — At-bit evaluation (Baker Hughes) | 2014 | Hybrid | Lithology, hardness | [P06](patents/P06_US8757291B2_at_bit_evaluation_formation.md) |
| P07 | US9328561B2 — Drill bits with sensors (Baker Hughes) ⚠️ caveat | 2016 | Physics (sensor placement) | Enables in-bit sensing (primary: gamma; method generalizes) | [P07](patents/P07_US9328561B2_drill_bits_with_sensors.md) |
| P08 | US10697294B2 — ML vibration → 3D geomechanics (Orica / ex-Datacloud) | 2020 | **Data-driven (ANN + GAM)** | Vp, Vs, UCS, shear modulus | [P08](patents/P08_US10697294B2_vibration_while_drilling_ML.md) |
| P09 | US11299975B2 — At-bit sensing of rock lithology (SMSE + ML) | 2022 | **Hybrid (physics-informed ML)** | UCS, porosity, density, gamma, fractures | [P09](patents/P09_US11299975B2_at_bit_sensing_rock_lithology.md) |
| P10 | US11905828B1 — Torsional vibration → UCS/CCS per layer (Halliburton) ⭐ HF | 2024 | **Hybrid (Detournay physics)** | UCS, CCS, bedding layers, bit wear | [P10](patents/P10_US11905828B1_drilling_conditions_rock_properties.md) |
| P11 | US11486202B2 — Bonus: Acoustic emission on PDC bit (Saudi Aramco) ⭐ HF | — | Hybrid | Bit wear + implicit hardness | [P11](patents/P11_BONUS_US11486202B2_acoustic_emission_PDC_bit.md) |

---

## Publications — Quick Index

| # | Paper | Year | Approach | Primary Targets | File |
|---|---|---|---|---|---|
| R01 | Esmaeili et al. — SPE-158933-MS | 2012 | Physics / statistical | Formation classification | [R01](publications/R01_Esmaeili_2012_SPE158933.md) |
| R02 | Gamal, Alsaihati, Elkatatny et al. — Real-time UCS (RF, FN) | 2021 | **Data-driven (RF, FN)** | UCS (R = 0.99) | [R02](publications/R02_Gamal_Elkatatny_2021_realtime_UCS.md) |
| R03 | Zhao et al. — CNN lithology from vibration (Energies) ⭐ HF | 2020 | **Data-driven (CNN)** | Lithology class | [R03](publications/R03_Zhao_2020_CNN_lithology_vibration.md) |
| R04 | Bameri et al. — RMS vibration → hardness/texture | 2021 | Regression | Vickers H, Schmidt rebound, TC | [R04](publications/R04_Bameri_2021_RMS_vibration_hardness.md) |
| R05 | Khoshouei & Bagherpour — Acoustic + vibration for hard rock ⭐ HF | 2021 | Hybrid (regression) | UCS, BTS, SRN | [R05](publications/R05_Khoshouei_Bagherpour_2021_acoustic_vibration_hardrock.md) |
| R06 | Romanenkova et al. — Real-time rock-type change (MWD-only) | 2019 | **Data-driven (GBM)** | Rock-type change in directional wells | [R06](publications/R06_Romanenkova_2019_realtime_rocktype_directional.md) |
| R07 | Song et al. — Frequency-spectrum → rock mechanics (0–20 Hz key) | 2025 | Hybrid (spectral + ridge) | Rock-mechanics params | [R07](publications/R07_Song_2025_spectrum_features_rock_mechanics.md) |
| R08 | Liu Heqing et al. — GA-BP UCS prediction (CJGE) ⭐ HF | 2024 | **Data-driven (GA-BP NN)** | UCS | [R08](publications/R08_LiuH_2024_GABP_UCS_vibration.md) |
| R09 | Senjoba, Ikeda, Toriya et al. — Inception-v3 on spectrum images ⭐ HF | 2025 | **Data-driven (deep CNN)** | Rock type (mining) | [R09](publications/R09_Senjoba_2025_inception_rocktype.md) |
| R10 | Tang et al. — TBM cutterhead vibration → rock-mass class ⭐ HF | 2025 | **Data-driven (1DCNN+BiLSTM+attn)** | Rock-mass class (tunneling) | [R10](publications/R10_Tang_2025_TBM_cutterhead_rockmass.md) |
| R11 | Bonus: Trivedi, Clarkson, Shor — Vibration-corrected MSE → CCS (SPE-199672) | 2020 | Hybrid (Teale + correction) | CCS, MSE | [R11](publications/R11_BONUS_MSE_vibration_SPE_IADC_2020.md) |

Legend: **⭐ HF** = uses high-frequency data (see Highlighted Section above).

---

## High-Level Synthesis

### The big picture

```
in-bit / near-bit accelerometer
        │
        ▼
  time-domain features (RMS, kurtosis)
  + frequency-domain features (FFT bands, spectral centroid)
  + sometimes acoustic emission / hydraulics correction
        │
        ▼
  PHYSICS path:                DATA-DRIVEN path:           HYBRID path:
  MSE / Teale            Random Forest, CNN, GBM,    Engineered physics
  → CCS / UCS            ANN, GA-BP, Inception-v3    feature (SMSE, vibration-
  (R04, R11, P03–P05)    (R02, R03, R06–R10, P08)    corrected MSE) → ML model
                                                     (P09, P10, R11)
```

### Trend over time

| Era | Dominant approach |
|---|---|
| 1990–2010 (P01, P02, P03, P04, R01) | Sensor engineering, signal-processing, FFT signatures |
| 2014–2017 (P05, P06, P07) | Putting sensors *into* the bit, multi-DOF dynamics |
| 2019–2025 (P08, P09, P10, R02–R10) | ML — first off surface data, then on vibration; physics-informed features make a comeback (SMSE, vibration-corrected MSE) |

### Target features — what gets predicted from vibration

| Target | Patents | Publications |
|---|---|---|
| **UCS** | P08, P09, P10 | R02, R05, R07, R08 |
| **CCS** | P10 | R11 |
| **Young's modulus (E)** | P08 | R07 (implicit via "stiffness") |
| **BTS** | — | R05 |
| **Vp / Vs** | P08 | — |
| **Lithology / rock type** | P03, P04, P06, P07, P09 | R01, R03, R06, R09 |
| **Bedding layers / change points** | P04, P10 | R06 |
| **Hardness (Vickers, Schmidt)** | — | R04, R05 |
| **Texture coefficient** | — | R04 |
| **Rock-mass class** | — | R10 |
| **Porosity / density** | P09 | — |
| **Fracture indicators** | P09 | — |
| **Bit wear** | P10, P11 | — |
| **MSE-based properties** | P08 | R11 |

### Input-feature taxonomy

| Feature family | Description | Used in |
|---|---|---|
| Axial acceleration | Bit-bounce direction | P01, P02, P04, R01, R03 |
| Lateral acceleration | Whirl direction | P02, P05, R01, R03 |
| **Torsional acceleration** | Stick-slip / layer ID | **P10**, P02, R01, R03 |
| **HFTO / HFTN (high-freq torsional)** | Layer-resolved rock-property signature | **P10** ⭐ |
| Vibration RMS (time-domain scalar) | Simple intensity | R04, R08 |
| FFT spectra / spectral band energy | Frequency content | P03 ⭐, R03 ⭐, R07, R08 ⭐ |
| Spectrum-image (CNN-ready) | Time-frequency representation | R03 ⭐, R09 ⭐ |
| First Dominant Frequency (acoustic) | Spectral peak | R05 ⭐ |
| Acoustic emission (kHz–MHz) | High-freq cutter–rock interaction | P11 ⭐, R05 ⭐ |
| MSE / SMSE | Engineered physics feature | P09, R11 |
| 6-DOF / paired-accelerometer dynamics | Angular + linear | P05 |

### Physics vs Data-Driven vs Hybrid — count

| Approach | Patents | Publications |
|---|---|---|
| Physics-based | P01, P02, P03, P05, P07 (5) | R01, R04 (2) |
| Data-driven (ML/DL) | P08 (1) | R02, R03, R06, R08, R09, R10 (6) |
| Hybrid (physics + ML / physics-informed) | P04, P06, P09, P10, P11 (5) | R05, R07, R11 (3) |

**Key insight:** The patent literature still leans on **physics + sensor engineering** as the value proposition (because that's what's protectable). The academic literature has clearly shifted to **data-driven and hybrid methods**, especially since 2019. The most interesting recent work in *both* corpora is **hybrid** — engineered physics features (SMSE, vibration-corrected MSE) feeding ML models.

### Open gaps / opportunities (for your own research)
- **Geothermal drilling**: very thin coverage; almost all sources are O&G, mining, or tunneling. A vibration-based geomechanics paper on geothermal would be novel.
- **Cross-domain transfer**: TBM cutterhead (R10) ↔ in-bit drilling (P10). Same physics, almost no cross-cited literature.
- **Uncertainty quantification**: most ML papers report point estimates; almost none give predictive intervals.
- **Physics-informed neural networks**: P09 is the closest; the academic PINN literature on vibration → geomechanics is sparse.
- **Field-scale labeled datasets**: most papers are lab; R02, R06, R10 are field, but datasets are proprietary.
- **High-frequency vs low-frequency feature comparison**: R07 (0–20 Hz wins) contradicts R03 (high-freq wins). A controlled study would resolve this.

---

## Verification & quote-search notes

Every per-source markdown file ends with a **Verbatim Quotes from Source** section. To verify any claim in this review:

1. Copy the quote from the per-source markdown file.
2. Paste it into Google or the publisher PDF search to find the exact location.
3. Open the source link and confirm.

### Files where quotes were extracted from full text (highest confidence)
- **P01–P11 (all patents)**: Google Patents (open)
- **R03 (Zhao 2020)**: MDPI open access
- **R06 (Romanenkova 2019)**: arXiv preprint open
- **R10 (Tang 2025)**: Scientific Reports open access

### Files where quotes are abstract-only (paywalled full text)
- R01 (Esmaeili 2012) — OnePetro
- R02 (Gamal 2021) — ASME J. Energy Res. Tech.
- R04 (Bameri 2021) — Springer
- R05 (Khoshouei 2021) — Springer
- R07 (Song 2025) — Springer
- R08 (Liu Heqing 2024) — CJGE (Chinese-language)

### Files where verbatim quotes could not be retrieved automatically
- R09 (Senjoba 2025) — Tandfonline page blocked from automated fetch; title verified.
- R11 (Trivedi 2020) — OnePetro abstract page blocked; metadata verified via Crossref.

### Corrections logged during quote verification
- **P07** is primarily a *gamma-ray sensor* placement patent; method generalizes to accelerometers but accelerometers are not the named primary embodiment. Treat as *enabler*, not direct prior art.
- **P08** inventor is **Daniel Palmer + James Rector** (not "Aaron Palmer"); current assignee **Orica International Pte Ltd**.
- **R02** published title is "Rock Strength Prediction…" (not the UCS preprint title); metric is **R = 0.99** not R² > 0.98.
- **R04** pages are **8311–8318** (corrected from 7011–7021).
- **R05** authors are **Khoshouei & Bagherpour** (not Rajabi/Vafaee); targets are UCS/BTS/SRN (no Young's modulus).
- **R06** does NOT use vibration as an explicit input feature — its MWD inputs are WOB, RPM, torque, flow rates, SPP, ROP, hookload. Keep as MWD-ML benchmark; do not cite for vibration-features claim.
- **R07** lead author is **Jia-kang Song** (not "Liu").
- **R09** lead author is **L. Senjoba** (not "Wang"); year **2025**, vol. 39, pp. 40–55.
- **R10** authors are Tang, Hu, Wang, Liu, Huang.
- **R11** authors are **Trivedi, Clarkson, Shor**; paper SPE-199672-MS.

This is a starting literature map, not an exhaustive search. Add new files following the same template and update this index.

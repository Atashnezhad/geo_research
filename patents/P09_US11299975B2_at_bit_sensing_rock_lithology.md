# P09 — At-Bit Sensing of Rock Lithology

**Patent: US11299975B2**

## Plain-English Summary
Defines a new physics-based feature called **Specific Mechanical Specific Energy (SMSE)** computed right at the cutting surface, and feeds it together with downhole vibration/dynamics into ML models that predict UCS, porosity, density, gamma, and natural-fracture indicators. A clean example of physics-informed ML for in-bit geomechanics.

## Citation
- **Inventor:** Peter R. Harvey (individual)
- **Filed:** April 22, 2020 (priority Apr 29, 2019) / **Granted:** April 12, 2022
- **Link:** https://patents.google.com/patent/US11299975B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2022) |
| Sensor location | At-bit / downhole |
| Industry | Oil & Gas |
| Approach | **Hybrid (physics-informed ML)** |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| At-bit mechanical-power measurement | Power delivered at cutting surface |
| Volumetric rock-failure rate | Volume removed per unit time |
| Downhole subterranean response | Vibration / dynamics signals |
| SMSE (engineered feature) | Specific Mechanical Specific Energy |

## Target / Output Features

| Target | Description |
|---|---|
| Geomechanical strength | Strength index |
| UCS | Unconfined Compressive Strength |
| Porosity | Rock porosity |
| Density | Bulk density |
| Natural gamma proxy | Synthetic gamma log |
| Natural-fracture-network indicator | Fracture intensity |
| Lithology | Rock type |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Hybrid (physics-informed ML)** |
| ML used | Yes, on engineered features |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Defines **SMSE** as the central physics-informed feature feeding the ML model, rather than letting ML chew raw vibration alone.

## Why This Matters for Lit Review
Best-in-class example of physics-informed feature engineering for in-bit ML geomechanics — useful template if you don't want to go fully data-driven.

## Verbatim Quotes from Source
> "A method is described for determining a measure of geo-mechanical strength of subterranean rock at the cutting surface of a drill bit during drilling using a single measurement related to mechanical power at the drill bit. This measurement in combination with a measure of volumetric rate of rock failure defines an expression for mechanical specific energy (SMSE). SMSE is the mechanical power at the drill bit divided by volumetric rate of rock failure over any time interval."
— *Abstract*

> "A method is described for predicting geo-mechanical and physical properties (lithology) of subterranean rock at the cutting surface of a drill bit during drilling operations using machine learning (data analytical) model(s). Said models are driven by a set of subterranean measurements related to the structural, physical response of subterranean rock mechanical failure in combination with the measure of SMSE. The geo-mechanical and physical properties of subterranean rock may include measures of rock geo-mechanical strength, unconfined compressive strength (UCS), porosity, density, natural gamma ray, and/or borehole natural fracture network."
— *Abstract*

> "MSE may be further simplified (to simplified MSE or 'SMSE') because principally drill bits used in lateral well drilling are fixed cutter or hybrid drill bits, where variation caused by MSE of the WOB term is negligible and may be ignored."
— *Detailed Description*

> "Sensors located along the BHA may be complimented with developed ML models to predict natural gamma ray, density, porosity, rock mechanical strength, as well as natural fracture network characteristics at the cutting surface of the drill bit, while drilling in underway."
— *Detailed Description*

> "Determination of SMSE at the drill bit during drilling may be possible using low cost sensors such as strain gauges and accelerometers located in common drilling assembly components (e.g., MWD and LWD sensor systems disposed above the drilling motor) thereby avoiding unnecessary drilling assembly complexity to enable effectively geo-steering using, for example, UCS as a target parameter."
— *Detailed Description*

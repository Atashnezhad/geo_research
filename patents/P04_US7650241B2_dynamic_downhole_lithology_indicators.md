# P04 — Use of Dynamic Downhole Measurements as Lithology Indicators

**Patent: US7650241B2** (App. US20060212224A1)

## Plain-English Summary
Treats the bit's dynamic response — including its axial acceleration — as a primary lithology log. Combines downhole WOB, torque, RPM, ROP, and bit axial acceleration with pre-built lithology models to detect formation changes, bed boundaries, and formation interfaces in real time. A cornerstone of "drilling as logging."

## Citation
- **Inventors:** Pushkar N. Jogi, Joachim Oppelt, Gerald Heisig, Volker Krueger, John Macpherson
- **Assignee:** Baker Hughes Incorporated
- **Filed:** Feb 17, 2006 / **Granted:** Jan 19, 2010
- **Link:** https://patents.google.com/patent/US7650241B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Mid (2010) |
| Sensor location | Downhole / near-bit |
| Industry | Oil & Gas |
| Approach | Hybrid (physics + classifier) |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Downhole WOB | Weight on bit measured downhole |
| Bit torque | Torque at the bit |
| Bit revolutions / RPM | Rotational speed |
| ROP | Rate of penetration |
| **Bit axial acceleration** | Primary vibration feature |

## Target / Output Features

| Target | Description |
|---|---|
| Lithology classification | Categorical rock type |
| Formation-change indicator | Boundary detection |
| Formation shear strength | Mechanical strength estimate |
| Rock drillability | Ease-of-cutting metric |
| Bed-boundary depths | Geological interface locations |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Hybrid |
| ML used | Lithology models / classifiers |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Treats bit dynamics (incl. axial acceleration) as a **primary lithology log** rather than diagnostic noise — explicitly produces shear strength and drillability estimates from drilling dynamics.

## Why This Matters for Lit Review
Highly cited industry patent that legitimized using bit acceleration as a quantitative geomechanics input. Important "before-the-ML-era" benchmark.

> **Correction:** J. D. Macpherson is cited as a reference author within the patent body, NOT as a named inventor on the bibliographic page. Confirmed inventors: Jogi, Oppelt, Heisig, Krueger.

## Verbatim Quotes from Source
> "A drilling system provides indications of the lithology of the formation being drilled by dynamically measuring at least one parameter of interest that is affected by the lithology of the formation being drilled. Suitably positioned sensors make dynamic measurements of parameters such as downhole weight on bit, bit torque, bit revolutions, rate of penetration and bit axial acceleration."
— *Abstract*

> "One or more processors use the sensor measurements in conjunction with predetermined lithological models to determine whether the measurements indicate a change in formation lithology. Suitable models can be on derived expressions such as rock drillability, drilling response, dynamic drilling response, normalized or dimensionless torque; and formation shear strength."
— *Abstract*

> "The lithological indications provided by the processor can be used to adjust drilling parameters, steer the BHA, monitor BHA health, and provide depth locations for bed boundaries and formation interfaces."
— *Abstract*

> "Exemplary parameters of interest measured by the downhole sensors include downhole weight on bit (WOB), bit torque (TOR), bit revolutions (RPM), bit axial acceleration, tangential acceleration and lateral acceleration."
— *Summary of the Invention*

> "The lithology indications can also be used to supplement surface seismic data with more precise depth locations for bed boundaries and formation interfaces."
— *Detailed Description*

# P06 — At-Bit Evaluation of Formation Parameters and Drilling Parameters

**Patent: US8757291B2**

## Plain-English Summary
Puts the sensors — including accelerometers and vibration sensors — **directly in the drill bit itself**, right at the cutting surface. That way the formation evaluation (lithology, hardness) and the drilling dynamics are measured at exactly the same point where the rock is being broken. Predecessor architecture to Baker Hughes' in-bit sensing services.

## Citation
- **Assignee:** Baker Hughes Incorporated
- **Granted:** June 24, 2014
- **Link:** https://patents.google.com/patent/US8757291B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2014) |
| Sensor location | **Embedded in the bit body** |
| Industry | Oil & Gas |
| Approach | Hybrid (physics + multi-sensor fusion) |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| At-bit acceleration | 3-axis vibration at cutting surface |
| Co-located bit-load sensors | Collocated mechanical sensing |
| Other downhole channels | Pressure, temperature, etc. |

## Target / Output Features

| Target | Description |
|---|---|
| Formation lithology | Rock type |
| Formation hardness indicators | UCS-like properties |
| Drilling-dynamics state | Vibration mode |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Hybrid |
| ML used | Sensor fusion + heuristics |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Geomechanics sensors live **inside the bit body** — closest possible measurement to the rock-failure interface.

## Why This Matters for Lit Review
Cornerstone of "at-bit sensing" as a category. Industry baseline that academic ML studies aim to mimic with surface or near-bit data.

## Verbatim Quotes from Source
> "An apparatus for forming a wellbore in a formation may include a bit body and a sensor in the bit body. The sensor may include at least one cutting element and may be configured to generate information relating to a parameter of interest when the drill bit engages a wellbore surface."
— *Abstract*

> "The cutting elements 25 and/or the bit body 11 may be instrumented with sensors that provide information relating to the drill bit 10 and/or the surrounding formation."
— *Detailed Description*

> "Illustrative downhole parameters include, but are not limited to, stress, strain, weight-on-bit (WOB), vibration, bending moment, torque, pressure, temperature, resistivity, permeability, porosity, etc."
— *Detailed Description*

> "The present disclosure provides a drill bit that evaluates the formation being drilled and/or measures one or more drilling dynamics parameters."
— *Summary / Detailed Description*

> "The information obtained by the drill bit may be used to characterize the formation, monitor the health or condition of the drill bit, and/or adjust drilling parameters to optimize drilling (e.g., increase rate of penetration (ROP), reduce unfavorable vibrations, etc.)."
— *Detailed Description*

> "Current Assignee: Baker Hughes Holdings LLC"
— *Patent bibliographic data*

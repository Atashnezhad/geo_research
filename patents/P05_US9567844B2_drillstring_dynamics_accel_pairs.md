# P05 — Analysis of Drillstring Dynamics Using Angular and Linear Motion Data from Multiple Accelerometer Pairs

**Patent: US9567844B2**

## Plain-English Summary
Adds paired accelerometers along the drill string so you can measure not just linear motion but also angular motion of the BHA. This gives a more complete 6-DOF picture of how the bit is moving, so you can classify whirl, stick-slip, and axial bounce more accurately — and adjust drilling parameters to whatever rock you're in.

## Citation
- **Inventor:** Charles L. Mauldin
- **Assignee:** Weatherford/Lamb, Inc.
- **Granted:** February 14, 2017
- **Link:** https://patents.google.com/patent/US9567844B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2017) |
| Sensor location | Multiple accelerometer pairs along drill string |
| Industry | Oil & Gas |
| Approach | Physics-based motion decomposition |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Linear accelerations | From each accelerometer pair |
| Angular accelerations | Inferred from pair geometry |
| Pair-spacing geometry | Physical layout of sensors |

## Target / Output Features

| Target | Description |
|---|---|
| Vibration type | Whirl / stick-slip / axial bounce / coupled |
| Vibration severity | Magnitude per mode |
| Formation-response classification | Linked to drilling-parameter modulation |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Physics-based |
| ML used | No |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Paired accelerometers recover full 6-DOF drillstring motion, improving accuracy of vibration-mode identification near the bit.

## Why This Matters for Lit Review
Establishes the sensor-fusion / 6-DOF angle on near-bit dynamics that subsequent ML papers consume.

> **Correction:** Current Assignee is **Weatherford Technology Holdings LLC** (not "Weatherford/Lamb"). Inventor: Charles L. Mauldin (confirmed).

## Verbatim Quotes from Source
> "Downhole drilling vibration analysis uses angular and linear motion data on a drilling assembly. During drilling operations, pairs of accelerometers measure the angular and linear motion of the drilling assembly. Processing circuitry is operatively coupled to the accelerometer pairs and is configured to determine type and severity of vibrations occurring during drilling based on the angular and linear motion data."
— *Abstract*

> "To detect and measure detrimental vibration, a drilling assembly obtains downhole motion measurements of the assembly using at least two accelerometer pairs so that the instantaneous motion (e.g., linear and angular displacement, velocity, and acceleration) can be derived at the drilling assembly, which offers several advantages."
— *Summary*

> "The teachings of the present disclosure detect and measure detrimental vibrations, such as angular vibration (e.g., torsional vibration) and/or linear vibration (e.g. lateral, axial, or whirl vibration)."
— *Summary*

> "For example, stick-slip is a severe torsional vibration in which the drillstring sticks for a phase of time as the bit stops and then slips for a subsequent phase of time as the drillstring rotates rapidly. When it occurs, stick-slip can excite severe torsional and axial vibrations in the drillstring that can cause damage."
— *Background*

> "In whirl vibrations (also called bit whirl), the bit, BHA, or the drillstring rotates about a moving axis (precessional movement) at a different rotational velocity with respect to the borehole wall than what the bit would rotate about if the axis were stationary."
— *Background*

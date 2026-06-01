# P02 — Vibration Monitoring System for Drillstring

**Patent: US5226332A** (Foundational sensor architecture)

## Plain-English Summary
Uses four accelerometers arranged around the BHA so that the three different kinds of drilling vibration — up-and-down (axial), side-to-side (lateral), and twisting (torsional) — can each be measured separately. This decomposition is what later patents use to relate vibration patterns to specific rock-formation behavior.

## Citation
- **Assignee:** Baker Hughes Incorporated (inventor list unverified)
- **Granted:** July 13, 1993
- **Link:** https://patents.google.com/patent/US5226332A/en

## At a Glance

| Field | Value |
|---|---|
| Era | Foundational (1993) |
| Sensor location | 3 tangential + 1 axial accelerometers on BHA |
| Industry | Oil & Gas |
| Approach | Physics-based |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| 3× tangential accelerometers | Spaced 120° on outer diameter — captures lateral + torsional motion |
| 1× axial accelerometer | Captures longitudinal motion |

## Target / Output Features

| Target | Description |
|---|---|
| Decomposed axial vibration | Bit-bounce indicator |
| Decomposed lateral vibration | Whirl indicator |
| Decomposed torsional vibration | Stick-slip indicator |
| Indirect formation-change signal | Vibration-mode shifts at lithology boundaries |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Physics-based (geometric vector decomposition) |
| ML used | No |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Sensor geometry that cleanly separates the three vibration modes — the basis for modern 3-axis in-bit dynamics packages.

## Why This Matters for Lit Review
Defines the standard "3-axis at the bit" architecture cited by virtually every later vibration-based rock-property paper or patent.

## Verbatim Quotes from Source
> "A vibration monitoring system operates down-hole in the bottom hole assembly above the drill bit. This system includes four spaced accelerometers which measure and differentiate between lateral, longitudinal and torsional drillstring vibrations."
— *Abstract*

> "Three of the four accelerometers are in a cooperative spaced arrangement and measure tangential acceleration forces on the outer diameter of the drillstring for determining and measuring both lateral and torsional vibrations. The fourth accelerometer measures longitudinal vibration."
— *Abstract*

> "The drillstring can exhibit three types of vibrational motion, longitudinal (or axial), transverse (or lateral) and torsional. Longitudinal or axial vibrations are associated with bit and kelly bounce. Transverse vibrations are associated with bending of the drillpipe. Torsional vibrations can lead to stick slip drilling problems as well."
— *Background of the Invention*

> "The vibration measurement system of this invention will accurately measure and distinguish lateral, longitudinal and torsional vibration amplitudes in a drillstring during the drilling operation. The feature of this invention wherein lateral and torsional vibrations are determined individually is an important advantage over prior art vibration measurement systems."
— *Summary of the Invention*

> "Original Assignee: Baker Hughes Inc"
— *Patent bibliographic data*

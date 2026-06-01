# P01 — Downhole Vibration Monitoring of a Drillstring

**Patent: US4903245A** (Foundational)

## Plain-English Summary
This is one of the earliest patents to put accelerometers inside the bottom-hole assembly (BHA) so you can "feel" what the bit is doing downhole. It established the basic sensor setup that almost every later vibration-to-rock-property patent builds on.

## Citation
- **Inventors:** David A. Close, Steven C. Owens, Trevor K. C. Pugh
- **Assignee:** Exploration Logging, Inc.
- **Filed:** 1988 / **Granted:** 1990
- **Link:** https://patents.google.com/patent/US4903245A/en

## At a Glance

| Field | Value |
|---|---|
| Era | Foundational (1990) |
| Sensor location | BHA-mounted accelerometers |
| Industry | Oil & Gas drilling |
| Approach | Physics-based |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Axial acceleration | Vertical motion of BHA |
| Lateral acceleration | Side-to-side motion of BHA |
| Vibration time series | Raw accelerometer signals |

## Target / Output Features

| Target | Description |
|---|---|
| Vibration severity | Magnitude diagnostic |
| Drilling condition inference | Indirect formation indicators |
| Bit-state characterization | What the bit is doing in the rock |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Physics-based (signal processing) |
| ML used | No |
| Real-time capable | Yes (with downhole electronics) |
| Lab or field | Field |

## Key Novelty
First patent to formally place an accelerometer in the BHA for systematic monitoring of drilling dynamics — the architectural foundation for all later "vibration-as-rock-property-log" work.

## Why This Matters for Lit Review
Anchor citation. Every modern in-bit vibration patent (Baker Hughes, Halliburton) traces sensor placement lineage back to this work.

## Verbatim Quotes from Source
> "Apparatus for monitoring vibration of a bottom hole assembly used to drill a well includes at least one accelerometer mounted in the bottom hole assembly to generate data in the form of electrical signals corresponding to the acceleration experienced by the assembly."
— *Abstract*

> "At least one accelerometer mounted in the bottom hole assembly generates data in the form of electrical signals corresponding to acceleration experienced by the drillstring bottom hole assembly, which includes the usual drill bit, drill collars, crossover subs, stabilizers, and the like, and equipment mounted within the assembly."
— *Summary of the Invention*

> "The preferred form of the invention includes three orthogonally mounted accelerometers in the bottom hole assembly to measure acceleration in three mutually perpendicular directions. A magnetometer is also included in the bottom hole assembly for measuring rpm and rotational acceleration."
— *Summary of the Invention*

> "The computer, including a real-time clock, is mounted in the assembly and programmed to collect data from the accelerometer at a rate of at least 10 times per second, and to compute magnitude of the assembly acceleration versus real-time."
— *Summary of the Invention*

> "Reliable control of bottom hole assembly vibration requires collection and analysis of enormous amounts of field data, which have not been economically available before this invention."
— *Background of the Invention*

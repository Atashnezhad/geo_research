# P10 — Monitoring Drilling Conditions and Estimating Rock Properties

**Patent: US11905828B1**

## Plain-English Summary
An in-bit sensor package specifically uses **torsional bit vibrations** to identify bedding layers in a depth interval and then estimates UCS, confined compressive strength (CCS), and bit wear separately *per layer*. Layer-resolved geomechanics from in-bit dynamics.

## Citation
- **Inventors:** Shilin Chen, Van Jordan Brackin, Jonathan Kollar
- **Assignee:** Halliburton Energy Services, Inc.
- **Filed:** July 27, 2022 / **Granted:** February 20, 2024
- **Link:** https://patents.google.com/patent/US11905828B1/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2024) |
| Sensor location | **In-bit sensor package** |
| Industry | Oil & Gas |
| Approach | **Hybrid (Richard/Detournay scratch-test physics + signal)** |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Bit response measurements | In-bit sensor package |
| **Torsional bit vibrations** | Primary geomechanics-driving signal |
| Depth interval | Spatial window |

## Target / Output Features

| Target | Description |
|---|---|
| Bedding-layer identification | Layer segmentation |
| **CCS per layer** | Confined Compressive Strength |
| **UCS per layer** | Unconfined Compressive Strength |
| Bit wear per layer | Cutter degradation |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Hybrid (cites Richard/Detournay scratch-test rock-strength formulation)** |
| ML used | Bit-response models |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Uses **torsional vibration** specifically as a *bedding-layer identifier* and per-layer UCS/CCS estimator — the cleanest "vibration → layer-resolved geomechanics" link in recent patent literature.

## Why This Matters for Lit Review
Most recent state-of-art Halliburton in-bit geomechanics patent. Latest authoritative answer to: "what does torsional vibration tell us about the rock?"

> **Note: This patent explicitly invokes HIGH-FREQUENCY torsional vibration** as a per-layer rock-property signature — see HFTO (High Frequency Torsional Oscillation) and HFTN (High Frequency Torsional Noise) quotes below.

## Verbatim Quotes from Source
> "A method and a system for a confined compressive strength (CCS) and an unconfined compressive strength (UCS) for one or more bedding layers. The method may include identifying a depth interval during a drilling operation as a distance between a first depth and a second depth, measuring one or more drill bit responses within the depth interval using a sensor package disposed on the drill bit, identifying one or more torsional bit vibrations, and identifying one or more bedding layers of the formation within the depth interval from the one or more torsional bit vibrations."
— *Abstract*

> "Sensor package 224 may be utilized to identify four types of torsional vibrations… the four types of torsional vibrations are stick-slip vibration (SS), low frequency torsional oscillation (LFTO), high frequency torsional oscillation (HFTO), and high frequency torsional noise (HFTN)."
— *Detailed Description*

> "Each lithology layer is associated with a type of torsional vibration."
— *Detailed Description*

> "If the torsional bit vibration types change along a depth interval, the change may be indicative of a change between bedding layers or type of material within the depth interval."
— *Detailed Description*

> "Identifying UCS may allow for bit wear to be determined in real time during drilling operations or after drilling operations. Bit wear may be determined by identifying the action of a single fixed cutter 212 on formation 120."
— *Detailed Description*

> Cited reference: "Thomas Richard; Fabrice Dagrain; Edmond Poyol; Emmanuel Detournay (2012). Rock strength determination from scratch tests."
— *Non-patent literature citation*

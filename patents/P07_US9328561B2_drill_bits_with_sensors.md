# P07 — Drill Bits with Sensors for Formation Evaluation

**Patent: US9328561B2**

> ⚠️ **Important caveat after full-text verification:** This patent's *primary* sensor focus is **gamma ray detectors** (with pressure, temperature, acoustic transducers, and "other sensors" as additional options). The disclosure does NOT explicitly call out accelerometers / in-bit vibration sensors as a primary embodiment — its novelty is the stress-map-driven sensor-placement method, which *generalizes* to acoustic transducers and other sensor types. Include for completeness as an *enabler* patent for any in-bit sensor (including future vibration sensors), but do not cite it as direct prior art for accelerometer-based geomechanics.

## Plain-English Summary
Sensors mounted on a rotating drill bit get destroyed by the brutal mechanical environment. This patent shows how to *map the bit's internal stress field first*, then place sensors (the patent's worked example is a gamma ray detector; the method is general and lists acoustic transducers, pressure, and temperature among other suitable sensors) only at the bit's low-stress spots. That way you can keep them alive long enough to actually measure formation properties.

## Citation
- **Inventors:** Xiaomin C. Cheng, Gregory C. Prevost, Jason R. Habernal
- **Assignee:** Baker Hughes Incorporated
- **Filed:** 2012 / **Granted:** May 3, 2016
- **Link:** https://patents.google.com/patent/US9328561B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2016) |
| Sensor location | On bit body — stress-optimized placement |
| Industry | Oil & Gas |
| Approach | Physics-based sensor-placement methodology |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Accelerometers | At bit body low-stress locations |
| Vibration sensors | High-frequency dynamics |
| Acoustic sensors | Bit-rock interaction sound |
| Other channels | Resistivity, gamma, pressure, temperature |

## Target / Output Features

| Target | Description |
|---|---|
| Formation lithology | Rock type |
| Formation properties | Generic geomechanics + petrophysics |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | Physics-based (sensor-placement engineering) |
| ML used | No (enables ML downstream) |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
Stress-mapping-driven sensor placement — solves the "sensors die at the bit" problem that gates everything else.

## Why This Matters for Lit Review
Enabler patent. Without this kind of mechanical engineering, in-bit acceleration measurement at field scale is impossible.

## Verbatim Quotes from Source
> "In one aspect, a method of making a drill bit is disclosed that includes selecting a drill bit configuration, obtaining a stress map for the drill bit configuration relating to a drilling operation, performing a mechanical test with an actual drill bit having the selected configuration, and selecting a location on a surface of the drill bit for installing a sensor thereat based on a location of low stress from the stress map and results of the mechanical test, and placing a sensor at the selected location."
— *Abstract*

> "Sensors placed at the face of the drill can reduce mechanical strength of the drill and thus it is desirable to locate such sensors at bit face locations that are less prone to reducing the mechanical integrity of the drill bit."
— *Background / Summary*

> "The areas of interest are low stress areas on the face of the blades. FIG. 4 shows that area 430 on the face of blade 414 is under relatively under low stress and is thus may be a suitable place for placement of a sensor, such a gamma ray sensor."
— *Detailed Description (FIG. 4)*

> "This test further confirms that the selected location 840 and 842 are suitable for installing sensors, such as gamma ray sensors, pressure, sensors, temperature sensors, acoustic transducers and other suitable sensors."
— *Detailed Description*

> *(Note: No verbatim quote naming "accelerometers" as a sensor type was found on this patent's page; the method is general and would accommodate them as "other suitable sensors.")*

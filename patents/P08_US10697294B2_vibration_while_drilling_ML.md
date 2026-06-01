# P08 — Vibration While Drilling Data Processing Methods

**Patent: US10697294B2** (App. US20190257197A1)

## Plain-English Summary
A full machine-learning pipeline: it takes raw drill-string vibration signals, transforms them into elastic rock properties, and uses neural networks plus generalized additive models (GAMs) to build a **3D geomechanical model of the well** and an MSE-based cost function. Squarely targets data-driven UCS/elastic-property prediction.

## Citation
- **Inventors:** **Daniel Palmer** and **James Rector** *(corrected from earlier "Aaron M. Palmer")*
- **Current Assignee:** **Orica International Pte Ltd** *(Original Assignee: DataCloud International, Inc.)*
- **Filed:** 2019 / **Granted:** June 30, 2020
- **Link:** https://patents.google.com/patent/US10697294B2/en

## At a Glance

| Field | Value |
|---|---|
| Era | Modern (2020) |
| Sensor location | Rotating drill-string vibration sensors |
| Industry | Oil & Gas + mining |
| Approach | **Data-driven (ML)** |
| Status | Granted |

## Input Features

| Feature | Description |
|---|---|
| Vibration signals | From rotating drillstring sensors |
| Depth/time alignment | Spatial registration |
| Training labels | Logs, cores (optional, for supervised learning) |

## Target / Output Features

| Target | Description |
|---|---|
| Compressional velocity (Vp) | Elastic property |
| Shear velocity (Vs) | Elastic property |
| UCS | Rock strength |
| Shear modulus | Elastic |
| Compressional modulus | Elastic |
| 3D geomechanical model | Synthetic well log |
| Drilling cost function | MSE-based optimization output |

## Approach Classification

| Aspect | Detail |
|---|---|
| Physics-based or data-driven | **Data-driven** |
| ML used | ANN + GAMs |
| Real-time capable | Yes |
| Lab or field | Field |

## Key Novelty
End-to-end ML pipeline: **raw vibration → full elastic & strength suite → 3D geomechanics**. The clearest patent-level statement of "vibration is a synthetic sonic + density + UCS log."

## Why This Matters for Lit Review
Modern flagship patent for the data-driven school. If you're building an ML model with the same target features, this is the prior art to read carefully.

## Verbatim Quotes from Source
> "A method for determining properties of rock formations using drill string vibration measurements includes entering into a processor signals corresponding to vibrations detected along a rotating part of a drill string while drilling a borehole. The vibration signals are transformed into transformed signals representing elastic response of the drill string, the rock formations and borehole fluid to a filtered impulse originating at a known location along the drill string. Properties of the rock formations are calculated using the transformed signals."
— *Abstract*

> "The rock property comprises at least one of compressional velocity, shear velocity, unconfined compressive strength, shear modulus and compressional modulus."
— *Summary*

> "The transforming and calculating is performed using an artificial neural network or convolutional neural network is trained to derive a relationship between the digital signals and rock properties obtained from other measurement methods of rock properties such as but not limited to measurement while drilling data (MWD), core measurements, or wireline log data."
— *Summary*

> "The detecting vibrations comprises measuring acceleration or velocity."
— *Summary*

> "The transformed signals may be used with machine learning methods, including but not limited to, an artificial neural networks, and GAMs (Generalized Additive Models) for non-linear modeling, with other rock formation properties derived from measurement while drilling data, core, or log data to train said neural network to train said machine learning systems and then derive rock properties directly from the neural network and the transformed data from the sensor."
— *Detailed Description*

> "The determined rock formation properties or indications may be entered into a 3D geological or geomechanics model."
— *Detailed Description*

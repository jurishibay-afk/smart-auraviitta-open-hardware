> **⚠️ Project Status: Concept / Open Specification**  
> *Älyviitta (MooseWarden) is an open-source road-safety hardware concept. No physical prototype or field tests have been completed yet. Sensor performance, energy autonomy in winter, warning signaling, and cost estimates require further engineering validation and field research.*
> *This repository currently contains an open concept and related documentation; it does not yet include a complete production-ready hardware design package or validated firmware.*
> ---
> 





# 🌲 Älyviitta (Smart Auraviitta) — Open Road-Safety Hardware Concept
![Älyviitta 2.0 conceptual exploded view](./alyviitta-2.0-concept-exploded-view-en.png)
*Concept visualization. Components, dimensions and performance are illustrative and require validation. No physical prototype or field tests have been completed yet.*


**Pohjoinen Aloite (Northern Initiative)**


Dedicated to Finland, Sweden, Norway, and all Nordic lands • 2026


 **[Download Älyviitta Technical Concept (PDF v2.0)](alyviitta-technical-concept-en.pdf)**  
 *Note: The PDF outlines a version 2.0 research concept, extended specifications, and a validation roadmap. Like this README, it describes an engineering design concept; no physical prototypes or field tests have been completed yet.*

 
**Concept author and creator:** Roman Kemov

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Licensing

Unless otherwise stated, the original written documentation, diagrams, images, PDF files and videos in this repository are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

You may share, copy, modify and use these materials commercially, provided that you give appropriate credit to the original author, link to the original repository, indicate whether changes were made, and do not imply endorsement by the author.

The names “Älyviitta” and “MooseWarden”, project logos and personal names are not automatically granted as trademarks by this license.

Any third-party materials, including music, fonts, external images or platform-generated assets, may be subject to separate terms and are not covered unless explicitly stated.


![Älyviitta - Moose Warning System](poster.png)
---
https://github.com/user-attachments/assets/ae06a8ff-81d0-4d36-9819-ce5cb965f7af
## Technical Specification — Version 1.1

Älyviitta is an open-source concept for a distributed wireless mesh network of intelligent roadside beacons acting as an "active fence." It is designed to provide drivers with early warning of wildlife — moose and reindeer — entering the roadway on regional and national highways, reducing collision risk.

> **Changelog v1.0 → v1.1:** This revision incorporates design clarifications and risk notes developed during an internal review of the v1.0 concept. The changes address mechanical fastening, sensor assumptions, power requirements, cold-weather battery behavior and mesh latency. Several items below are stated as **design targets pending field/lab validation**, not as confirmed performance — see the Risk Mitigation table in Section 6.

---



## 1. Proposed Installation Layout and Mesh Topology

One proposed configuration places roadside beacons approximately 20 meters apart on both sides of the road.

In this configuration, approximately every fifth beacon on each side would be a sensor-equipped master node. This corresponds to roughly 20% master nodes and 80% standard nodes, with approximately 100 meters between master nodes on the same side of the road.

Standard nodes would receive and relay alert messages and activate visual indicators. Master nodes would additionally use sensors to detect possible animal presence near the road.

The choice of sensors, their orientation, detection range and spacing remain open design questions. An assumed field of view and spacing alone do not establish 50% coverage overlap or eliminate blind spots. Coverage, redundancy, radio reliability and end-to-end alert latency require modelling and testing.

A motion sensor and an ambient light sensor may also be considered, depending on the final detection and power-management design.

---
https://github.com/user-attachments/assets/a9680daf-9bc8-4f93-8144-9c08eb91fc38
## 2. Six-Section Modular Architecture (Flush-Thread → Bayonet Revision)

Each beacon is a slim, smooth cylinder, 25 mm in diameter and 1.2–1.5 m long.

### 2.1 Mechanical Fastening — Bayonet Latch with Mechanical Detent Pin *(v1.1 revision)*

Section-to-section joints previously used flush internal threading. **This has been replaced with a bayonet-style latch incorporating a spring-loaded mechanical detent pin.** Sections are aligned, rotated a partial turn (~30–45°) to seat, and the detent pin snaps into a locking groove, preventing the joint from backing out under vibration (traffic-induced micro-vibration, plow strikes) or thermal cycling (-40 °C ↔ +25 °C). Assembly remains tool-free — push, twist, and the detent audibly/tactilely confirms lock. A visible witness mark on the collar indicates full engagement for installers.

Concentric copper contact rings and spring-loaded pogo pins remain the electrical interconnect between Sections 6, 5, 4, and 3, now seated against a positively-latched mechanical joint rather than relying on thread friction alone. Silicone O-rings are proposed for sealing at the bayonet collars. An IP-rated enclosure is a design target; the final protection level requires standardized testing.

*Caveat: the detent mechanism itself must be validated for repeated engage/disengage cycles at -40 °C, since detent springs and pin/socket tolerances are also subject to cold-embrittlement — this has not yet been bench-tested.*

- **Section 6 — Solar cap:** a proposed flexible solar element, potentially using CIGS technology. Solar geometry, mounting, available area and energy yield require evaluation. Additional sensor and cellular modules may be considered for master nodes, subject to system integration, power and environmental testing.
- **Section 5 — Optical housing:** clear polycarbonate tube housing bidirectional RGB LED arrays (red/green), directional per side.
- **Section 4 — Electronics module:** a proposed enclosure for the main MCU and a possible 868 MHz sub-GHz radio. Enclosure design, environmental protection, thermal management and regulatory compliance require evaluation.
- **Section 3 — Battery module:** a proposed battery compartment. LiFePO₄ is one possible chemistry. Cell selection, dimensions, usable capacity, low-temperature operation and charging require evaluation. The potential structural role of the battery module also requires mechanical design and testing.
- **Section 2 — Flex joint:** now specified as **Arctic-Grade TPU/Silicone Hybrid, glass transition temperature ≤ -55 °C** *(v1.1 revision, replacing generic polyurethane)*. This is a proposed material target intended to preserve flexibility below the preliminary -40 °C operating target. The actual deflection range, recovery behavior and fracture resistance under plow contact require material characterization and cyclic mechanical testing.
- **Section 1 — Anchor:** a proposed pointed composite or metal ground spike. Installation method, soil compatibility, pull-out resistance and behavior in frozen ground require mechanical and field testing.

*Caveat: TPU/silicone hybrid Tg of -55 °C is a materials datasheet target for the compound class; the specific formulation, wall thickness, and fatigue life under repeated plow-strike loading at -40 °C still require cyclic bend testing before this claim can be considered field-confirmed.*

### 2.2 Sensor Suite Clarification *(v1.1 revision)*

- **PIR motion sensor:** may be considered as a short-range local trigger. Its actual range and reliability depend on the selected sensor, optics, mounting geometry and environmental conditions, and require testing.
- **Grid-EYE 8×8 thermal array:** considered as one possible sensor for detecting temperature patterns and their changes over time. Its suitability for detecting animals, including the achievable range and field of view for a specific sensor model, has not been established. Detection performance, false alarms and missed detections require testing. Other sensor technologies or combinations may be considered.

- **Optional ToF/LiDAR module:** a ranging sensor may be considered as an additional input for detecting and assessing objects near the road. Its integration, effectiveness, limitations and ability to support object classification require engineering evaluation and testing.

*Caveat: animal detection and classification have not been validated, with or without an additional ranging sensor. Their performance must be evaluated through testing.*

### 2.3 Hardware Split — Master vs. Standard Beacon

**Standard beacon (approximately 80% of nodes):**
- MCU: low-power microcontroller (e.g., ESP32-C3 or STM32L series)
- Radio: 868 MHz sub-GHz transceiver for mesh routing
- Optics: bidirectional high-brightness RGB LED driver
- Power: proposed battery-management and charging system; chemistry, cold-temperature charging behavior and protection strategy require evaluation
- Role: passive actuator — receives mesh commands, activates accordingly, with no local heavy processing.

**Master beacon (approximately 20% of nodes):**
- Main processor: a higher-performance MCU for proposed thermal-data processing and lightweight on-device logic
- Detection: possible options include a thermal array, PIR sensor and optional ToF/LiDAR. Sensor selection, range, field of view and detection performance require evaluation and testing.
- Cellular telemetry: a possible future option for reporting device status to a compatible traffic-management platform; integration, coverage and authorization require evaluation.
- Radio: a proposed 868 MHz sub-GHz mesh node, subject to regulatory and engineering verification
- Firmware: proposed routing and self-diagnostic functions; no validated firmware implementation is currently available

---

## 3. Power Architecture and Cold-Weather Energy Strategy *(v1.1 revision)*

**Proposed adaptive duty-cycle strategy:** below a temperature threshold to be determined during testing, the system could reduce non-critical energy consumption by extending sleep intervals, reducing mesh-listen duty cycles and limiting routine telemetry. Any such strategy must preserve the required alarm-path responsiveness. The relationship between energy saving, radio availability and alert latency requires modelling and testing.

**Proposed pulse-current buffering:** a supercapacitor stage could be evaluated to supply short high-current pulses for the RGB warning lights and radio transmissions. Its required capacitance, charging time, cold-temperature performance and effect on battery voltage stability require electrical testing.

**Battery thermal management:** passive thermal coupling from electronics may be considered as one possible approach to reducing battery temperature loss. Its usefulness is uncertain because low-power electronics produce limited and intermittent heat, especially during periods without solar input. Active heating, insulation, battery chemistry and other approaches may also need to be evaluated.

The previously mentioned 45–60 day autonomy period is an unverified design target. A credible estimate requires a state-by-state power budget covering deep sleep, mesh listening, packet relay, telemetry, sensing and alarm operation, including battery performance at relevant temperatures. Cold-chamber testing and instrumented outdoor trials would be required before any autonomy figure could be treated as validated.

---

## 4. Radio, Snow/Ice Resilience, and Directional Alarm Logic *(v1.1 revision)*

**Antenna and snow exposure:** antenna placement, optical-module height, icing protection and snow-clearance requirements remain open design questions. The nominal beacon dimensions do not guarantee clearance above roadside snowbanks or plow windrows. These parameters must be evaluated against site-specific snow conditions, maintenance practices and the selected installation method.

Possible mitigation measures include antenna placement, hydrophobic or anti-icing coatings, protective geometry and adjustment of the optical module height. Their effectiveness and durability require laboratory and field testing.

**Mesh alert latency target — priority protocol:** alert packets (animal detection, sector red/green state changes) are routed on a dedicated high-priority channel/slot ahead of routine heartbeat and telemetry traffic, with a **design target of <20 ms per hop** for alert-class packets.

*Caveat: this is a protocol design target, not a measured/confirmed figure. Actual per-hop latency depends on the specific sub-GHz radio's air-time, channel contention, and the mesh stack's arbitration scheme under real multi-hop, multi-collision-domain conditions. This number needs to be validated with instrumented field or bench testing across a realistic hop count (a moose crossing a two-lane road happens in 2–4 seconds — end-to-end sector-formation latency across the worst-case number of hops, not just the best-case single hop, is the number that actually matters and should be published once measured.)*

**Proposed directional warning logic:** if a validated detection event is generated, the system could activate a localized warning pattern rather than illuminating the entire corridor uniformly. The exact colors, brightness, timing, affected beacon count and warning geometry would require human-factors research, road-authority review and field testing.

Possible concept scenarios include:

- **Local warning zone:** a group of nearby beacons could display a warning color on the side of the road associated with the detection event.
- **Adjacent corridor markers:** neighboring beacons could use a different visual state to indicate the approximate boundaries of the warning zone.
- **Dynamic updates:** if reliable tracking were demonstrated, the active warning zone could be updated as the detected object changes position.
- **Reset:** after the event ends, the system could return to its normal low-power state, subject to the final detection and control logic.

These scenarios are conceptual. The system has not been tested, and no claim is made that the proposed colors or patterns will reliably influence driver behavior.

---

## 5. Northern Survival Physics

Energy collection during the polar night (kaamos), cold-temperature battery behavior, and winter weather resilience (such as icing, snow accumulation and condensation) are key engineering challenges that require evaluation, modeling and testing under arctic conditions.

A proposed vertical solar configuration, potentially using CIGS technology, might collect some diffuse ambient light during twilight. Actual energy yield during extended periods of low solar elevation or polar night would depend on local light conditions, snow cover, shading, surface orientation and the selected technology. This requires measurement and modelling.

---

## 6. Project Economics (BOM)

The previously suggested component costs of €20 per standard beacon and €41 per master beacon are preliminary targets, not verified estimates.

For an illustrative configuration of 100 beacons per kilometer of road across both sides, including 80 standard nodes and 20 master nodes, the arithmetic total at these target costs is €2,420. The actual number of beacons depends on the installation layout.

This figure excludes installation, labor, communications, maintenance and other lifecycle costs. A detailed cost assessment is needed. Comparison with wildlife fencing requires reliable data and consideration of the different functions and effectiveness of the two measures.

### Risk Mitigation & Technical Caveats (v1.1)

| # | Identified Risk / Challenge | Proposed Concept Solution | Status & Next Steps |
|---|---|---|---|
| 1 | Mechanical joints loosening under vibration and thermal cycling | Bayonet latch with mechanical detent pin | Design concept; engagement and fatigue at -40 °C require bench testing |
| 2 | Polyurethane damper stiffening near -40 °C | Arctic-grade TPU/silicone hybrid (Tg ≤ -55 °C) | Material target selected; cold-temperature bend and fatigue testing pending |
| 3 | Animal detection range, false alarms and classification | Evaluate thermal, PIR and optional ranging sensors | Unverified; sensor performance requires modelling and field testing |
| 4 | Power autonomy during polar night and sub-zero temperatures | Adaptive duty cycle, supercapacitors, passive thermal coupling | Hypothesis; state-by-state power budget and cold-chamber testing required |
| 5 | Battery voltage sag under pulsed load at extreme cold | Supercapacitor buffering stage | Architecture proposed; electrical bench testing under -40 °C pending |
| 6 | Sub-GHz mesh latency across multiple hops | Priority alert channel design target (<20 ms/hop) | Design target; end-to-end multi-hop latency testing required |
| 7 | Antenna and optical housing icing in winter | Superhydrophobic coatings and geometry | Proposed measure; effectiveness under rime ice unverified |
| 8 | Snowpack and plow windrow clearance | Nominal 1.2–1.5 m height; variable placement | Partial; site-specific snow-load surveys required per corridor |
---

## 7. Deployment Plan and Target Applications

**Primary use case — autumn wildlife activity:** wildlife–vehicle collision risk may be elevated during dark autumn months, including the moose rutting season and the period before stable snow cover forms. Älyviitta is proposed as an active roadside-warning concept for this period; its effectiveness, reliability and suitability for road-maintenance conditions require validation.

**Proposed Phase 1 pilot — Arctic snowmobile trails:** official snowmobile routes in Lapland could serve as a controlled environment for initial winter testing of cold-temperature operation, mesh reliability, battery performance, thermal detection, and visibility — without heavy road-construction equipment involved.

**Proposed Phase 2 — public roads:** deployment on regional and national highways should follow successful field validation, including dedicated tests of the flex joint, housing, optical section, and full system under snow/ice loading from plowing equipment — and completion of the outstanding validations listed in the Risk Mitigation table above.
#### Benchmark Comparison: ADDWS (Sweden, Road 108) vs. Älyviitta
* **Trafikverket ADDWS Pilot:** An example of an animal detection and driver warning system in Sweden. Its reported performance and costs require verification against original sources.
* **Älyviitta Positioning:** A proposed complementary approach for roadside warning. Its feasibility, effectiveness and costs have not yet been validated.

Open for international engineering collaboration, university research, and municipal-level road-safety pilot projects.
















































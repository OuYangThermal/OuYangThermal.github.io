---
title: "Thermal Pad Thickness Selection Guide"
description: "Choose the thinnest pad that maintains contact across the tolerance stack without exceeding allowable force."
category: "Thermal Pad"
category_slug: "thermal-pad"
category_url: "/thermal-pad/"
author: "Ouyang Xiaohui"
date: 2026-09-10
updated: 2026-12-14
---

<div class="quick"><strong>Quick answer</strong><p>Thickness selection is a tolerance and mechanics problem before a catalog choice.</p></div>

## Key takeaways

<div class="takeaways">

- Define the installed geometry, heat path, and acceptance limit before selecting a material.
- Compare values only when test methods and conditions are aligned.
- Validate thermal, mechanical, electrical, process, and lifetime behavior in representative hardware.

</div>

## Technical explanation

Greater thickness usually adds bulk resistance but accommodates more variation. The optimum balances both.

Thermal conductivity describes heat transport through material. The installed interface also includes geometry and contact resistance. For a simplified uniform layer, bulk resistance follows R = t/(kA), where t is thickness, k conductivity, and A area. Real assemblies require additional terms and measured validation.

## Selection parameters


| Parameter | Engineering question | Evidence to request |
|---|---|---|
| Conductivity | Which method, direction, and temperature? | Standard and specimen conditions |
| Thermal impedance | At what BLT and pressure? | Data at application conditions |
| Thickness / gap | What is the tolerance range? | Installed measurement |
| Mechanical response | What load reaches the hardware? | Compression-deflection or modulus data |
| Electrical behavior | Is isolation required? | Method, thickness, and aging context |
| Process | How is placement or dispensing controlled? | Work instruction and acceptance criteria |


Also record temperature range, surface finish, vibration or power cycling, material compatibility, inspection, rework, storage, lot control, and any applicable regulatory requirement. A supplier typical value is not a universal guarantee.

## Worked example: sizing thickness from a gap range (illustrative)

Suppose measurement of representative assemblies gives a gap of **1.2 mm nominal, 1.0–1.4 mm across the tolerance stack**, over a 40 × 40 mm contact area, and a candidate pad rated 6 W/m·K. A **1.5 mm** nominal pad would install at:

| Assembly corner | Installed thickness | Compression of 1.5 mm pad | Bulk resistance R = t/(kA), k = 6 W/m·K, A = 40 × 40 mm² |
| --- | --- | --- | --- |
| Minimum gap | 1.0 mm | ≈33% | ≈0.104 K/W |
| Nominal gap | 1.2 mm | 20% | ≈0.125 K/W |
| Maximum gap | 1.4 mm | ≈7% | ≈0.146 K/W |

Read the corners, not the nominal: at maximum gap the pad is barely compressed (≈7%), so contact resistance — which this bulk-only calculation excludes — may dominate and contact itself must be verified; at minimum gap, ≈33% compression must be checked against the pad's force–deflection curve and the component's allowable load. If either corner fails, the fix is a different nominal thickness or hardness, not a higher headline W/m·K. Run your own numbers with the [Thermal Resistance Calculator]({{ '/engineering-resources/thermal-resistance-calculator/' | relative_url }}) and the [Thermal Pad Compression Calculator]({{ '/engineering-resources/thermal-pad-compression-calculator/' | relative_url }}); measured thickness-series behavior is published in [Case 002]({{ '/benchmark-evidence/ft-bn050-thermal-resistance-vs-thickness/' | relative_url }}).

**Model assumptions and limits:** steady-state, one-dimensional bulk conduction only; contact resistance, spreading, hardness, and temperature dependence are excluded, so these values screen candidates — they do not predict installed ΔT or qualify a part. This is an illustrative calculation, not measured product data.

## Application example

Measure representative housings and populated boards, then build tolerance-corner samples.

This is an engineering illustration, not a claimed customer case. Final limits depend on the design, material formulation, and stated test conditions.

## Common mistakes

Ranking only by W/m·K; mixing data from different methods; ignoring tolerance and pressure; treating a typical value as a guaranteed design limit; skipping application-level aging.

## FAQ

<details><summary>Is conductivity enough for selection?</summary><p>No. Installed thickness, contact, pressure, geometry, electrical needs, processing, and aging must be evaluated.</p></details>
<details><summary>Can two datasheets be compared directly?</summary><p>Only when methods, units, specimen conditions, and definitions align. Otherwise use controlled side-by-side testing.</p></details>
<details><summary>What belongs in final validation?</summary><p>Verify temperature, installed geometry, mechanical load, electrical requirements, process repeatability, and relevant environmental aging.</p></details>


## References and standards

- [ASTM D5470-17(2024)](https://store.astm.org/standards/d5470), Standard Test Method for Thermal Transmission Properties of Thermally Conductive Electrical Insulation Materials. ASTM states that its idealized heat flow does not directly reproduce most applications.
- [ISO 22007-2:2022](https://www.iso.org/standard/81836.html), Plastics — Determination of thermal conductivity and thermal diffusivity — Part 2: Transient plane heat source method.

Confirm the current revision, scope, specimen suitability, and licensing with the issuing organization. Verify supplier values against the original TDS and its stated method.

*Maintained by Ouyang Xiaohui (Owen Ouyang), Ouyang Thermal. Last reviewed 2026-12-14. The worked example is an illustrative bulk-resistance calculation with stated assumptions, not measured product data.*


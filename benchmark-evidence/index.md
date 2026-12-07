---
title: "OUYANG THERMAL Benchmark Evidence Library"
description: "Original engineering test evidence for comparative thermal interface material evaluation, second-source qualification and application validation."
permalink: /benchmark-evidence/
updated: 2026-12-07
---

<div class="quick"><strong>Answer first</strong><p>This library publishes carefully scoped engineering evidence for thermal interface material comparison. Each case separates measured data from interpretation, identifies the stated methods and conditions, and explains what still requires application-level validation.</p></div>

## Evidence cases

### Case 001 — FT-BN035 thermal resistance benchmark

Internal comparative test data covering an FT-BN035 thickness series and one tested 0.25 mm SP2000 reference sample under the stated conditions. The case also records displayed electrical insulation, surface resistance and density evidence.

[Review Case 001: FT-BN035 benchmark with an SP2000 reference sample]({{ '/benchmark-evidence/ft-bn035-vs-sp2000-reference-sample/' | relative_url }})

### Case 002 — Thin insulating TIM: thermal resistance vs thickness

Internal FT-BN050 test data across five nominal thicknesses, with ASTM D5470 thermal-resistance results at 50 psi and ASTM D149 breakdown-voltage limits. The case focuses on thickness as an engineering selection variable without inferring unreported thermal conductivity.

[Review Case 002: FT-BN050 thermal resistance vs thickness]({{ '/benchmark-evidence/ft-bn050-thermal-resistance-vs-thickness/' | relative_url }})

### Case 003 — PCS power module TIM selection (engineering analysis)

Worked bulk-resistance calculation examples for IGBT baseplate and magnetics-gap interfaces in a PCS power module, packaged from the PCS selection guide with the Case 001/002 method format. **This case contains no measured test data** — all numbers are illustrative calculations with stated assumptions and limits, not product data or a material recommendation.

[Review Case 003: PCS power module TIM selection]({{ '/benchmark-evidence/pcs-power-module-tim-selection/' | relative_url }})

### Case 004 — OBC power device insulation (engineering analysis)

Worked bulk-resistance calculation examples for thin insulating pads under OBC power devices, packaged from the OBC insulator and selection guides with the Case 001/002 method format. The isolation margin is always bought with thermal budget: doubling the insulator thickness doubles its bulk resistance. **This case contains no measured test data** — all numbers are illustrative calculations with stated assumptions and limits, not product data or a material recommendation, and no breakdown-voltage or working-voltage value is presented.

[Review Case 004: OBC power device insulation]({{ '/benchmark-evidence/obc-power-device-insulation/' | relative_url }})

### Case 005 — Optical-module non-silicone pad (engineering analysis)

Worked bulk-resistance calculation examples for 800G and 1.6T optical-module interfaces, packaged from the 800G supplier-qualification and compression articles with the Case 001/002 method format. A 12 W/m·K headline at 1.0 mm carries the same bulk resistance as a 6 W/m·K pad at 0.5 mm, and "non-silicone" is a construction statement, not a cleanliness test result. **This case contains no measured test data** — all numbers are illustrative calculations with stated assumptions and limits, not product data or a material recommendation, and no silicone-migration, outgassing or volatile-content value is presented.

[Review Case 005: Optical-module non-silicone pad]({{ '/benchmark-evidence/optical-module-non-silicone-pad/' | relative_url }})

## How to use this library

Use a case as a source node for a controlled benchmark—not as a universal equivalence claim. Start from the measured values and method context, then align thickness, pressure, surfaces, electrical requirements, reliability conditions and assembly validation for the target application.

Future cases will follow the same evidence, privacy, provenance and limitation rules. Case numbers do not imply customer approval, certification or production qualification.

## Screen before you benchmark

Use the free engineering tools to size the interface before committing to a bench test: the [Thermal Resistance Calculator]({{ '/engineering-resources/thermal-resistance-calculator/' | relative_url }}) estimates bulk resistance R = t/(k·A) at your bond-line thickness and area; the [Thermal Pad Compression Calculator]({{ '/engineering-resources/thermal-pad-compression-calculator/' | relative_url }}) checks the compression window for a defined gap; the [TIM Selection Tool]({{ '/engineering-resources/tim-selection-tool/' | relative_url }}) maps application constraints to material families; and the [TIM TDS Comparison Tool]({{ '/engineering-resources/tim-tds-comparison-tool/' | relative_url }}) normalizes candidate datasheet values before any side-by-side test. Each tool states its model assumptions and limits — screening output is not qualification evidence.

## Continue an evaluation

[Benchmark Your Current TIM]({{ '/benchmark-your-current-tim/' | relative_url }}), use the [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}), or [Discuss Your Application]({{ '/discuss-your-application/' | relative_url }}).


*Maintained by Ouyang Xiaohui (Owen Ouyang), Ouyang Thermal. Last reviewed 2026-12-07. Case 001/002 publish internal comparative test data under stated conditions; Case 003–005 are engineering analyses with illustrative calculations and no measured data.*

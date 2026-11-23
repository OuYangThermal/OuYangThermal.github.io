---
layout: article
title: "Case 004 — OBC Power Device Insulation (Engineering Analysis)"
description: "Engineering analysis for electrical insulation at OBC power-device interfaces: worked bulk-resistance calculation examples for thin insulating pads, with stated assumptions and limits. No measured test data in this case."
permalink: /benchmark-evidence/obc-power-device-insulation/
category: Benchmark Evidence
category_url: /benchmark-evidence/
date: 2026-11-23
updated: 2026-11-23
author: Owen Ouyang
contact_message: "Hi Owen, I reviewed Case 004 and would like to benchmark my current TIM for an OBC power-device interface under controlled application conditions."
email_subject: "TIM Benchmark Evidence Case 004 — OBC Power Device Insulation"
commercial_url: /obc-thermal-material-supplier/
commercial_label: "OBC thermal material supplier evaluation"
cta_title: "Need to benchmark your current TIM?"
cta_text: "Send the current TDS, target thickness, pressure or assembly gap, electrical requirement and application conditions for a controlled comparison plan."
cta_label: "Benchmark Your Current TIM"
cta_url: /benchmark-your-current-tim/
cta_type: benchmark
cta_application: obc-power-device-insulation
---

<aside class="notice"><strong>Engineering analysis — no measured data in this case.</strong><p>This case contains no measured test results. All numbers below are worked calculation examples using the steady-state one-dimensional bulk-resistance model R = t/(k·A), with illustrative inputs stated next to each result. They show how geometry and conductivity interact with the electrical-isolation requirement; they are not product data, not a material recommendation, and not a substitute for application testing. No breakdown-voltage or working-voltage value is presented in this case.</p></aside>

## Answer first

An OBC power-device interface must do two jobs at once: conduct heat away from a SiC or IGBT device and electrically isolate it from the heatsink or housing. The worked examples below show the governing trade-off — doubling the insulator thickness doubles its bulk resistance, and halving its conductivity doubles it again — so the isolation margin is always bought with thermal budget. A candidate can only be judged as a pair (isolation requirement plus installed thermal resistance), never from a conductivity headline or a breakdown-voltage headline alone. Breakdown voltage is not the same as a qualified continuous working voltage.

## Case scope

| Scope item | Recorded context |
|---|---|
| Application | OBC power devices (SiC / IGBT) on a clamped heatsink or housing interface |
| Method | Steady-state one-dimensional bulk resistance, R = t/(k·A) |
| Measured data | None in this case — worked calculation examples only |
| Inputs | Illustrative conductivity, thickness and area values stated per example |
| Electrical context | Insulation requirements are listed as a selection parameter; no breakdown-voltage, working-voltage, creepage or clearance data is presented in this case |
| Source articles | [Thermal Insulator for OBC Power Devices]({{ '/thermal-insulator/thermal-insulator-for-obc-power-devices/' | relative_url }}), [Complete OBC TIM Selection Guide]({{ '/obc/thermal-interface-materials-for-obc-complete-selection-guide/' | relative_url }}), [OBC Thermal Gel Second-Source Qualification]({{ '/obc/obc-thermal-gel-second-source-qualification/' | relative_url }}) |

## Worked example A — thin insulating pad under a power device

A clamped power device with a thin insulating interface: conductivity 3 W/m·K, installed thickness 0.5 mm, contact area 50 × 50 mm².

- Bulk resistance: R = t/(k·A) = 0.0005 / (3 × 0.0025) ≈ **0.067 K/W**.
- At 20% compression the same pad installs at 0.4 mm: R = 0.0004 / (3 × 0.0025) ≈ **0.053 K/W**.

The arithmetic is verifiable: a thinner installed bond line lowers the bulk contribution proportionally. In a real assembly, contact resistance, surface flatness and pressure distribution add terms this model excludes — see the assumptions below. Compression also changes the installed thickness that the isolation margin depends on, so the compressed state, not the nominal thickness, is the state to qualify.

## Worked example B — buying isolation margin with thickness

The same device interface with a thicker insulator for a larger isolation margin: conductivity 3 W/m·K, installed thickness 1.0 mm, contact area 50 × 50 mm².

- Bulk resistance: R = t/(k·A) = 0.001 / (3 × 0.0025) ≈ **0.133 K/W** — twice Example A.
- With a lower-conductivity insulator at the same thickness (1.5 W/m·K, 1.0 mm): R = 0.001 / (1.5 × 0.0025) ≈ **0.267 K/W** — four times Example A.

Compare with Example A: doubling the thickness doubles the bulk resistance, and halving the conductivity doubles it again. This is why ranking OBC insulators by W/m·K alone misleads in both directions — a thin, higher-conductivity insulator can carry a small thermal penalty, while a thick, lower-conductivity one can dominate the device temperature budget even though it offers the larger isolation margin. The selection question is always the pair: what isolation does the design require, and what installed thermal resistance does that thickness leave?

## Model assumptions and limits

- Steady-state, one-dimensional bulk conduction only; contact resistance, spreading resistance, interface voids and aging are excluded.
- Inputs are illustrative, not measured material data and not a product recommendation.
- Results apply only to the stated geometry; changing area, thickness or pressure changes the result.
- Electrical insulation is not modeled here: breakdown voltage, continuous working voltage, creepage, clearance, partial discharge and aging still require application-level validation with the candidate's verified TDS and the responsible engineering team's defined requirements.
- Verify any supplier value against the original TDS and its stated method before using it in a design decision.

## Selection parameters

| Parameter | Engineering question | Evidence to request |
|---|---|---|
| Conductivity | Which method, direction, and temperature? | Standard and specimen conditions |
| Thermal impedance | At what BLT and pressure? | Data at application conditions |
| Thickness / gap | What is the tolerance range, installed and compressed? | Installed measurement |
| Mechanical response | What load reaches the hardware? | Compression-deflection or modulus data |
| Electrical behavior | Is isolation required, and at what working voltage? | Method, thickness, and aging context |
| Process | How is placement or dispensing controlled? | Work instruction and acceptance criteria |

Also record temperature range, surface finish, vibration or power cycling, material compatibility, inspection, rework, storage, lot control, and any applicable regulatory requirement. A supplier typical value is not a universal guarantee.

## What this case does not prove

- It does not report any measured test result.
- It does not prove one material is better than another.
- It does not establish a guaranteed or drop-in replacement.
- It does not replace customer qualification or application-specific testing.
- It does not predict actual device temperature by itself.
- It does not establish independent, official or third-party certification.
- It does not establish production approval, customer use or supplier authorization.
- It does not state any breakdown voltage, working voltage, creepage or clearance value for any material.

## Frequently asked questions

### Did Case 004 measure anything?

No. Case 004 is an engineering analysis built from worked calculation examples. No specimens were tested and no measured thermal resistance, conductivity or electrical values are reported. Measured-data cases in this library are Case 001 and Case 002.

### Why does the insulator thickness dominate the thermal budget?

Because bulk resistance scales with thickness divided by area. Example B (1.0 mm, 50 × 50 mm², 3 W/m·K) gives ≈ 0.133 K/W, twice Example A (0.5 mm, same area and conductivity) at ≈ 0.067 K/W. At 1.5 W/m·K the same 1.0 mm interface gives ≈ 0.267 K/W, four times Example A. Thickness and conductivity matter as much as each other.

### Can this analysis select an insulator for my OBC?

No — it can only frame the comparison. Selection requires the candidate's verified TDS at the application's thickness, pressure and temperature, plus the isolation requirement defined by the responsible engineering team, and validation in representative hardware. Use the [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}) to turn the requirements into a project checklist.

### Can my current TIM be benchmarked the same way Case 001 was?

Yes. Send the current material and TDS, target thickness, pressure or assembly gap, electrical requirement and application conditions, and a controlled same-condition comparison can be structured: [Benchmark Your Current TIM]({{ '/benchmark-your-current-tim/' | relative_url }}).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "@id": "https://ouyangthermal.github.io/benchmark-evidence/obc-power-device-insulation/#faq",
  "mainEntity": [
    {"@type":"Question","name":"Did Case 004 measure anything?","acceptedAnswer":{"@type":"Answer","text":"No. Case 004 is an engineering analysis built from worked calculation examples. No specimens were tested and no measured thermal resistance, conductivity or electrical values are reported. Measured-data cases in this library are Case 001 and Case 002."}},
    {"@type":"Question","name":"Why does the insulator thickness dominate the thermal budget?","acceptedAnswer":{"@type":"Answer","text":"Because bulk resistance scales with thickness divided by area. Example B (1.0 mm, 50 x 50 mm2, 3 W/m-K) gives approximately 0.133 K/W, twice Example A (0.5 mm, same area and conductivity) at approximately 0.067 K/W. At 1.5 W/m-K the same 1.0 mm interface gives approximately 0.267 K/W, four times Example A. Thickness and conductivity matter as much as each other."}},
    {"@type":"Question","name":"Can this analysis select an insulator for my OBC?","acceptedAnswer":{"@type":"Answer","text":"No, it can only frame the comparison. Selection requires the candidate's verified TDS at the application's thickness, pressure and temperature, plus the isolation requirement defined by the responsible engineering team, and validation in representative hardware."}},
    {"@type":"Question","name":"Can my current TIM be benchmarked the same way Case 001 was?","acceptedAnswer":{"@type":"Answer","text":"Yes. Provide the current material and TDS, target thickness, pressure or assembly gap, electrical requirement and application conditions, and a controlled same-condition comparison can be structured."}}
  ]
}
</script>

## Second-source qualification

Use this case as a framing input within a gated process. Freeze the incumbent reference and requirements; align thickness, pressure, substrates and methods; test multiple specimens and lots; confirm compression, electrical insulation and reliability; and complete a representative pilot build before RFQ approval.

Continue with the [Thermal Insulator for OBC Power Devices]({{ '/thermal-insulator/thermal-insulator-for-obc-power-devices/' | relative_url }}), [Complete OBC TIM Selection Guide]({{ '/obc/thermal-interface-materials-for-obc-complete-selection-guide/' | relative_url }}), [OBC Thermal Material Supplier Evaluation]({{ '/obc-thermal-material-supplier/' | relative_url }}) and [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}).

## Related engineering tools

- [Thermal Pad Compression Calculator]({{ '/engineering-resources/thermal-pad-compression-calculator/' | relative_url }})
- [TIM TDS Comparison and Second-Source Check]({{ '/engineering-resources/tim-tds-comparison-tool/' | relative_url }})
- [Thermal Resistance Calculator]({{ '/engineering-resources/thermal-resistance-calculator/' | relative_url }})
- [Thermal Conductivity vs Thermal Resistance]({{ '/comparison/thermal-conductivity-vs-thermal-resistance/' | relative_url }})

## Next step

[Discuss Your Application]({{ '/discuss-your-application/' | relative_url }}), [Benchmark Your Current TIM]({{ '/benchmark-your-current-tim/' | relative_url }}) or [Request a Sample]({{ '/request-sample/' | relative_url }}). Send the current material, target thickness, gap or pressure, electrical requirement and validation conditions.

<p>Maintained by Ouyang Xiaohui (Owen Ouyang), Ouyang Thermal. Last reviewed 2026-11-23.</p>

## Disclosure

Engineering analysis with worked calculation examples only. No measured test data in this case. Not an independent third-party certification.

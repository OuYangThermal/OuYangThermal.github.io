---
layout: article
title: "Case 005 — Optical-Module Non-Silicone Pad (Engineering Analysis)"
description: "Engineering analysis for non-silicone thermal pads in 800G and 1.6T optical modules: worked bulk-resistance calculation examples showing why a 12 W/m·K headline does not settle selection, with stated assumptions and limits. No measured test data in this case."
permalink: /benchmark-evidence/optical-module-non-silicone-pad/
category: Benchmark Evidence
category_url: /benchmark-evidence/
date: 2026-11-30
updated: 2026-11-30
author: Owen Ouyang
contact_message: "Hi Owen, I reviewed Case 005 and would like to benchmark my current TIM for an optical-module interface under controlled application conditions."
email_subject: "TIM Benchmark Evidence Case 005 — Optical-Module Non-Silicone Pad"
commercial_url: /optical-transceiver-tim-supplier/
commercial_label: "Optical transceiver TIM supplier evaluation"
cta_title: "Need to benchmark your current TIM?"
cta_text: "Send the current TDS, target thickness, pressure or assembly gap, cleanliness requirement and application conditions for a controlled comparison plan."
cta_label: "Benchmark Your Current TIM"
cta_url: /benchmark-your-current-tim/
cta_type: benchmark
cta_application: optical-module-non-silicone-pad
---

<aside class="notice"><strong>Engineering analysis — no measured data in this case.</strong><p>This case contains no measured test results. All numbers below are worked calculation examples using the steady-state one-dimensional bulk-resistance model R = t/(k·A), with illustrative inputs stated next to each result. They show how geometry and conductivity interact with the non-silicone and cleanliness requirement; they are not product data, not a material recommendation, and not a substitute for application testing. No silicone-migration, outgassing or volatile-content value is presented in this case.</p></aside>

## Answer first

A non-silicone pad for an 800G or 1.6T optical module is requested for cleanliness, not for conductivity: volatile or extractable material near the optical zone is the risk, and a "non-silicone" label by itself is not a cleanliness test result. The worked examples below show the second half of the decision — a 12 W/m·K headline does not settle selection either, because bulk resistance scales with installed thickness divided by area. A 12 W/m·K pad at 1.0 mm has the same bulk resistance as a 6 W/m·K pad at 0.5 mm. Judge a candidate as a triple: installed thermal resistance at the compressed thickness, a compression window the module hardware tolerates, and cleanliness evidence defined by a stated test and acceptance criterion.

## Case scope

| Scope item | Recorded context |
|---|---|
| Application | 800G and 1.6T optical-module interfaces (OSFP / QSFP-DD class housings, DSP and driver heat sources) |
| Method | Steady-state one-dimensional bulk resistance, R = t/(k·A) |
| Measured data | None in this case — worked calculation examples only |
| Inputs | Illustrative conductivity, thickness and area values stated per example |
| Cleanliness context | Silicone / non-silicone construction and volatile or extractable limits are listed as selection parameters; no migration, outgassing or volatile-content value is presented in this case |
| Public context | Dow's May 28, 2026 public launch of DOWSIL™ TC-3120 Thermal Gel describes a one-part gel at approximately 12 W/m·K for 800G and 1.6T optical modules, designed to minimize oil bleeding and condensed outgassing for optical-grade cleanliness — cited as the public context for why the 12 W/m·K plus cleanliness question is live, not as an equivalence claim or a product recommendation |
| Source articles | [Thermal Pad Supplier for 800G Optical Modules]({{ '/optical-module/thermal-pad-supplier-for-800g-optical-modules/' | relative_url }}), [Thermal Pad Compression Ratio for 800G and 1.6T Optical Modules]({{ '/optical-module/thermal-pad-compression-for-800g-1-6t-modules/' | relative_url }}), [Thermal Pad Selection for Optical Modules]({{ '/optical-module/thermal-pad-selection-for-optical-modules/' | relative_url }}) |

## Worked example A — 800G DSP interface at 6 W/m·K

An optical-module heat source with a small contact area: conductivity 6 W/m·K, installed thickness 1.0 mm, contact area 20 × 20 mm².

- Bulk resistance: R = t/(k·A) = 0.001 / (6 × 0.0004) ≈ **0.417 K/W**.
- At 20% compression the same pad installs at 0.8 mm: R = 0.0008 / (6 × 0.0004) ≈ **0.333 K/W**.

The arithmetic is verifiable: a thinner installed bond line lowers the bulk contribution proportionally. In a real module, contact resistance, surface flatness and pressure distribution add terms this model excludes — see the assumptions below. The compression window matters twice here: it sets the installed thickness and it sets the mechanical load on the module, PCB, package and housing at minimum gap.

## Worked example B — what a 12 W/m·K headline actually buys

The same 20 × 20 mm² interface with a higher-conductivity headline value:

- At 12 W/m·K and 1.0 mm: R = 0.001 / (12 × 0.0004) ≈ **0.208 K/W** — half of Example A at the same thickness.
- At 12 W/m·K and 0.5 mm: R = 0.0005 / (12 × 0.0004) ≈ **0.104 K/W**.
- A 6 W/m·K pad at 0.5 mm gives R = 0.0005 / (6 × 0.0004) ≈ **0.208 K/W** — exactly the same as the 12 W/m·K pad at 1.0 mm.

Compare with Example A: doubling the conductivity halves the bulk resistance only at the same thickness, and halving the thickness halves it again. A 12 W/m·K headline at 1.0 mm is thermally identical, in bulk terms, to a 6 W/m·K pad at 0.5 mm. This is why ranking optical-module pads by W/m·K alone misleads: the gap the module actually presents, and the thickness that gap forces, matter as much as the headline. The selection question is always the pair — what installed thickness does the module allow, and what bulk resistance does that thickness leave at the candidate's conductivity?

## Worked example C — the thick-gap penalty

A larger module gap filled by a thicker, lower-conductivity pad: conductivity 3 W/m·K, installed thickness 2.0 mm, contact area 20 × 20 mm².

- Bulk resistance: R = t/(k·A) = 0.002 / (3 × 0.0004) ≈ **1.667 K/W**.
- At 20% compression the same pad installs at 1.6 mm: R = 0.0016 / (3 × 0.0004) ≈ **1.333 K/W**.

Compare with Example B: the thick low-conductivity interface carries roughly eight times the bulk resistance of the 12 W/m·K pad at 1.0 mm, and thirteen times the 12 W/m·K pad at 0.5 mm. Gap fillers exist because some gaps cannot be closed by a thin pad — but a thick interface is a thermal budget decision, not a free choice, and it must be weighed against the module's temperature limit before any conductivity headline is compared.

## Model assumptions and limits

- Steady-state, one-dimensional bulk conduction only; contact resistance, spreading resistance, interface voids and aging are excluded.
- Inputs are illustrative, not measured material data and not a product recommendation.
- Results apply only to the stated geometry; changing area, thickness or pressure changes the result.
- Cleanliness is not modeled here: silicone migration, oil bleed, outgassing, volatile content and particle behavior still require application-level validation with the candidate's verified TDS and the responsible engineering team's defined test and acceptance criterion. A "non-silicone" label is a construction statement, not a cleanliness result.
- Verify any supplier value against the original TDS and its stated method before using it in a design decision.

## Selection parameters

| Parameter | Engineering question | Evidence to request |
|---|---|---|
| Conductivity | Which method, direction, and temperature? | Standard and specimen conditions |
| Thermal impedance | At what BLT and pressure? | Data at application conditions |
| Thickness / gap | What is the tolerance range, installed and compressed? | Installed measurement |
| Compression window | Enough deflection at maximum gap, low enough force at minimum gap? | Force-deflection data and gap model |
| Cleanliness | Silicone or non-silicone construction, and what volatile or extractable limits? | Stated test, method and acceptance criterion — not a generic low-outgassing statement |
| Process | How are die cutting, liner handling, placement and rework controlled? | Work instruction and acceptance criteria |

Also record temperature range, surface finish, insertion and mating cycles, material compatibility, inspection, storage, lot control, and any applicable regulatory requirement. A supplier typical value is not a universal guarantee.

## What this case does not prove

- It does not report any measured test result.
- It does not prove one material is better than another.
- It does not establish a guaranteed or drop-in replacement.
- It does not replace customer qualification or application-specific testing.
- It does not predict actual device temperature by itself.
- It does not establish independent, official or third-party certification.
- It does not establish production approval, customer use or supplier authorization.
- It does not state any silicone-migration, oil-bleed, outgassing or volatile-content value for any material.
- It does not state any 12 W/m·K product data of our own; the 12 W/m·K figures in the worked examples are illustrative inputs, and the Dow TC-3120 reference is Dow's own public launch statement.

## Frequently asked questions

### Did Case 005 measure anything?

No. Case 005 is an engineering analysis built from worked calculation examples. No specimens were tested and no measured thermal resistance, conductivity, cleanliness or outgassing values are reported. Measured-data cases in this library are Case 001 and Case 002.

### Why doesn't a 12 W/m·K headline settle the selection?

Because bulk resistance scales with thickness divided by area. Example B shows a 12 W/m·K pad at 1.0 mm gives ≈ 0.208 K/W — exactly the same as a 6 W/m·K pad at 0.5 mm. At 0.5 mm the 12 W/m·K pad gives ≈ 0.104 K/W. Thickness and conductivity matter as much as each other, and the module's gap decides which thickness is even available.

### Does "non-silicone" guarantee optical cleanliness?

No. Non-silicone describes construction, not a test result. Cleanliness needs a defined test — volatile or extractable limits, liner behavior, surface tack, compatibility with nearby materials — and an acceptance criterion set by the product requirement. Do not infer optical cleanliness from a generic low-outgassing statement.

### Can this analysis select a pad for my optical module?

No — it can only frame the comparison. Selection requires the candidate's verified TDS at the application's thickness, pressure and temperature, plus the cleanliness evidence defined by the responsible engineering team, and validation in representative hardware. Use the [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}) to turn the requirements into a project checklist.

### Can my current TIM be benchmarked the same way Case 001 was?

Yes. Send the current material and TDS, target thickness, pressure or assembly gap, cleanliness requirement and application conditions, and a controlled same-condition comparison can be structured: [Benchmark Your Current TIM]({{ '/benchmark-your-current-tim/' | relative_url }}).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "@id": "https://ouyangthermal.github.io/benchmark-evidence/optical-module-non-silicone-pad/#faq",
  "mainEntity": [
    {"@type":"Question","name":"Did Case 005 measure anything?","acceptedAnswer":{"@type":"Answer","text":"No. Case 005 is an engineering analysis built from worked calculation examples. No specimens were tested and no measured thermal resistance, conductivity, cleanliness or outgassing values are reported. Measured-data cases in this library are Case 001 and Case 002."}},
    {"@type":"Question","name":"Why doesn't a 12 W/m·K headline settle the selection?","acceptedAnswer":{"@type":"Answer","text":"Because bulk resistance scales with thickness divided by area. A 12 W/m-K pad at 1.0 mm gives approximately 0.208 K/W, exactly the same as a 6 W/m-K pad at 0.5 mm. At 0.5 mm the 12 W/m-K pad gives approximately 0.104 K/W. Thickness and conductivity matter as much as each other."}},
    {"@type":"Question","name":"Does \"non-silicone\" guarantee optical cleanliness?","acceptedAnswer":{"@type":"Answer","text":"No. Non-silicone describes construction, not a test result. Cleanliness needs a defined test, volatile or extractable limits, liner behavior, surface tack, compatibility with nearby materials, and an acceptance criterion set by the product requirement."}},
    {"@type":"Question","name":"Can this analysis select a pad for my optical module?","acceptedAnswer":{"@type":"Answer","text":"No, it can only frame the comparison. Selection requires the candidate's verified TDS at the application's thickness, pressure and temperature, plus the cleanliness evidence defined by the responsible engineering team, and validation in representative hardware."}},
    {"@type":"Question","name":"Can my current TIM be benchmarked the same way Case 001 was?","acceptedAnswer":{"@type":"Answer","text":"Yes. Provide the current material and TDS, target thickness, pressure or assembly gap, cleanliness requirement and application conditions, and a controlled same-condition comparison can be structured."}}
  ]
}
</script>

## Second-source qualification

Use this case as a framing input within a gated process. Freeze the incumbent reference and requirements; align thickness, pressure, substrates and methods; test multiple specimens and lots; confirm compression, cleanliness and reliability; and complete a representative pilot build before RFQ approval.

Continue with the [Thermal Pad Supplier for 800G Optical Modules]({{ '/optical-module/thermal-pad-supplier-for-800g-optical-modules/' | relative_url }}), [Thermal Pad Compression Ratio for 800G and 1.6T Optical Modules]({{ '/optical-module/thermal-pad-compression-for-800g-1-6t-modules/' | relative_url }}), [Optical Transceiver TIM Supplier Evaluation]({{ '/optical-transceiver-tim-supplier/' | relative_url }}) and [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}).

## Related engineering tools

- [Thermal Pad Compression Calculator]({{ '/engineering-resources/thermal-pad-compression-calculator/' | relative_url }})
- [TIM TDS Comparison and Second-Source Check]({{ '/engineering-resources/tim-tds-comparison-tool/' | relative_url }})
- [Thermal Resistance Calculator]({{ '/engineering-resources/thermal-resistance-calculator/' | relative_url }})
- [TIM Selection Tool]({{ '/engineering-resources/tim-selection-tool/' | relative_url }})
- [Thermal Conductivity vs Thermal Resistance]({{ '/comparison/thermal-conductivity-vs-thermal-resistance/' | relative_url }})

## Next step

[Discuss Your Application]({{ '/discuss-your-application/' | relative_url }}), [Benchmark Your Current TIM]({{ '/benchmark-your-current-tim/' | relative_url }}) or [Request a Sample]({{ '/request-sample/' | relative_url }}). Send the current material, target thickness, gap or pressure, cleanliness requirement and validation conditions.

<p>Maintained by Ouyang Xiaohui (Owen Ouyang), Ouyang Thermal. Last reviewed 2026-11-30.</p>

## Disclosure

Engineering analysis with worked calculation examples only. No measured test data in this case. Not an independent third-party certification.

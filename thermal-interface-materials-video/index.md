---
title: "Thermal Interface Materials Video: AI Servers, Energy Storage and EVs"
description: "Watch a 60-second overview of thermal gap pads, thermal gap fillers and thermally conductive potting compounds for AI servers, energy storage PCS and EV power electronics — plus seventeen 10-second explainers on compression, pad thickness, second-source benchmarking, PCS module gaps, optical-module TIM checks, maintenance-free TIM selection, OBC power-device insulation, Dow 5121C second-source benchmarking, a measured FT-BN035 vs SP2000 comparison, a measured FT-BN050 thickness series, why a non-silicone label is not a cleanliness test, why a 20 kV breakdown claim needs a thickness, why separated TIM should not simply be pressed back together, why a vertical-mount gel needs a slump test, not just a W/m·K number, what pump-out cycling data to ask for before trusting an anti-pump-out claim, why a busbar pad should be specified for the terminal hot spot and die-cut to footprint, and why cold-plate flatness should be checked before comparing W/m·K."
permalink: /thermal-interface-materials-video/
author: Ouyang Xiaohui
updated: 2026-12-19
commercial_contact: true
contact_message: "Hi Ouyang, I watched the thermal interface materials video. Could you help me evaluate a material for my application? Source: Thermal Interface Materials Video"
email_subject: "Thermal Material Inquiry – Video"
---

## Answer first

This 60-second video shows where thermal interface materials work: [thermal gap pads]({{ '/thermal-pad/' | relative_url }}), [thermal gap fillers]({{ '/thermal-gel/' | relative_url }}) and [thermally conductive potting compounds]({{ '/potting-compound/' | relative_url }}) in AI servers, energy storage PCS and EV power electronics. The narration is in English with bilingual English/Chinese subtitles. The video states no material performance data; material selection should be based on the applicable technical data sheet and application testing.

<video controls preload="metadata" poster="{{ '/assets/videos/thermal-interface-materials-video-cover.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/thermal-interface-materials-video-60s.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/thermal-interface-materials-video-60s.mp4' | relative_url }}">Download the 60-second video (MP4, 60 s)</a>.
</video>

### 17. Cold-plate flatness picks your TIM

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-cold-plate-flatness.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-cold-plate-flatness.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-cold-plate-flatness.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Before comparing W/m·K, check how flat the mounting face is. A cold-plate vendor's engineering guide (December 2026) puts the target grease bond line under a power module at about 20–50 µm, and notes that a pad out of flat by 50 µm makes the grease two to three times thicker in places, with local thermal resistance rising in proportion; its typical flatness values run about 0.02–0.05 mm over a large IGBT module footprint and 0.02–0.03 mm for SiC/IGBT modules without a baseplate. Those are the guide's typical values, not our measurement and not a value claimed for our materials — always check the specific module datasheet. The selection rule: flatness decides whether a thin grease or phase-change layer can work at all, or whether the gap stack needs a pad or gel with real thickness to absorb it. Background: [Thermal Pad Thickness Selection Guide]({{ '/thermal-pad/thermal-pad-thickness-selection-guide/' | relative_url }}) and [How to Select a Thermal Pad]({{ '/thermal-pad/how-to-select-a-thermal-pad/' | relative_url }}).

<script type="application/ld+json">{"@context":"https://schema.org","@type":"VideoObject","name":"Thermal Interface Materials for AI Servers, Energy Storage & EVs | HONGJING","description":"A 60-second overview of thermal gap pads, thermal gap fillers and thermally conductive potting compounds for AI servers, energy storage PCS and EV power electronics.","thumbnailUrl":"https://ouyangthermal.github.io/assets/videos/thermal-interface-materials-video-cover.jpg","uploadDate":"2026-10-28","duration":"PT60S","contentUrl":"https://ouyangthermal.github.io/assets/videos/thermal-interface-materials-video-60s.mp4","embedUrl":"https://ouyangthermal.github.io/thermal-interface-materials-video/","inLanguage":"en"}</script>

## Engineering Shorts — 10-second explainers

Seventeen 10-second clips, each answering one engineering question with a visual. Subtitles are in English. The footage is AI-generated concept illustration, like the 60-second video above: no clip is a recording of a laboratory test. Numbers shown come from the linked case, tool or guide; worked examples are labelled as examples, and the measured comparisons in clips 9 and 10 are labelled with their test conditions and sample scope.

### 1. How compression changes thermal resistance

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-compression-thermal-resistance.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-compression-thermal-resistance.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-compression-thermal-resistance.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

A 2.0 mm pad installed in a 1.6 mm gap is compressed 0.4 mm (20%). The clip shows the theoretical bulk resistance for that installed state; the installed interface measures higher once contact resistance is included, so model your own gap with the [Thermal Pad Compression Calculator]({{ '/engineering-resources/thermal-pad-compression-calculator/' | relative_url }}).

### 2. Pick a pad thicker than the gap

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-pad-thicker-than-gap.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-pad-thicker-than-gap.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-pad-thicker-than-gap.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

An engineering-forum question asked how to move heat from a PCB across a ~6 mm gap to an aluminum enclosure. The rule is simple — the pad must be thicker than the gap it fills — illustrated with the worked example of a 2.0 mm pad in a 1.6 mm gap. See [How to Select a Thermal Pad]({{ '/thermal-pad/how-to-select-a-thermal-pad/' | relative_url }}) for the selection steps.

### 3. Same W/m·K, different installed resistance

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-same-wmk-different-resistance.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-same-wmk-different-resistance.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-same-wmk-different-resistance.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Two materials can share the same datasheet conductivity and still behave differently once installed — thickness, compression, contact resistance, hardness and surface condition all contribute. Compare thermal resistance under matched conditions instead. The method is on the [Dow 5121C Alternative Evaluation]({{ '/dow-5121c-alternative-evaluation/' | relative_url }}) page.

### 4. PCS module: two gaps, one thermal budget

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-pcs-two-gaps.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-pcs-two-gaps.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-pcs-two-gaps.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

A PCS power module usually needs more than one thermal interface: a thin, clamped interface under the IGBT module and a compliant gap filler for magnetics with large tolerances. The worked examples from [Case 003 — PCS Power Module TIM Selection]({{ '/benchmark-evidence/pcs-power-module-tim-selection/' | relative_url }}) show the thick magnetics gap carrying roughly thirteen times the bulk resistance of the thin IGBT interface — 0.625 K/W against 0.046 K/W — so thickness and installed geometry dominate the selection, not the conductivity headline alone. These are worked calculation examples, not measured data.

### 5. Optical modules: 12 W/m·K is not enough

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-optical-12w-not-enough.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-optical-12w-not-enough.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-optical-12w-not-enough.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

In 800G/1.6T optical modules, a 12 W/m·K gel such as Dow's DOWSIL TC-3120 is only the start: oil bleed can contaminate lenses and fibers, and a gel that slumps in a vertically mounted transceiver leaves a voided interface. Dow reports no cracking or slumping for TC-3120 after 1,000-hour vertical aging at 150 °C — ask for that test, not just the conductivity headline. See [Thermal Interface Materials for Optical Transceivers]({{ '/optical-module/thermal-interface-materials-for-optical-transceivers/' | relative_url }}) for the selection criteria.

### 6. What lasts without maintenance?

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-maintenance-free-tim.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-maintenance-free-tim.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-maintenance-free-tim.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Noctua's NT-CP1, launched 2026-11-12, is a carbon-nanotube thermal pad sold as a maintenance-free alternative to paste for AMD AM4/AM5 CPUs: paste degrades through pump-out, delamination and dry-out over thermal cycles, while this pad is built to improve with use. Igor'sLAB measured about 4 W/m·K effective conductivity at 65 °C — well below the ~12 W/m·K bulk figure, so judge installed performance, not the headline. And check electrical isolation: the nanotube layer is conductive, and the phase-change polymer coating is non-conductive only if it is not penetrated. The footage shows our standard gap pad as illustration — the NT-CP1 is a 33 × 33 mm, 90 µm CPU pad. See [Thermal Pad vs Thermal Grease vs Thermal Gel]({{ '/comparison/thermal-pad-vs-thermal-grease-vs-thermal-gel/' | relative_url }}) for the maintenance trade-offs.

### 7. OBC power device: two jobs at once

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-obc-power-device-insulation.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-obc-power-device-insulation.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-obc-power-device-insulation.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

An OBC power-device interface must do two jobs at once: conduct heat away from a SiC or IGBT device and electrically isolate it from the heatsink. The worked examples from [Case 004 — OBC Power Device Insulation]({{ '/benchmark-evidence/obc-power-device-insulation/' | relative_url }}) show the trade-off — a 0.5 mm insulator at 3 W/m·K over 50 × 50 mm² gives about 0.067 K/W, doubling the thickness to 1.0 mm doubles it to about 0.133 K/W, and halving the conductivity doubles it again. These are worked calculation examples, not measured data: the isolation margin is always bought with thermal budget, so judge a candidate as a pair — isolation requirement plus installed thermal resistance — never from a conductivity headline alone.

### 8. Second-sourcing a Dow 5121C pad?

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-dow-5121c-second-source.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-dow-5121c-second-source.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-dow-5121c-second-source.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

A Dow 5121C alternative cannot be established from a conductivity number alone. A candidate stays a benchmark candidate until it is tested against the incumbent in the same fixture, at the same bond-line thickness, pressure, temperature and method — then gated through electrical, aging and pilot-build validation. No drop-in replacement claim is made here. The method is on the [Dow 5121C Alternative Evaluation]({{ '/dow-5121c-alternative-evaluation/' | relative_url }}) page.

### 9. Same 0.25 mm, same 50 psi — 0.211 vs 0.267 °C·in²/W

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-ft-bn035-vs-sp2000.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-ft-bn035-vs-sp2000.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-ft-bn035-vs-sp2000.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Internal ASTM D5470 testing at about 50 psi measured the 0.25 mm FT-BN035 sample at 0.211 °C·in²/W, against 0.267 °C·in²/W for the specific tested 0.25 mm SP2000 reference sample — about 21% lower in this comparison. The result applies to the tested samples, pressure, thickness and conditions only; it does not establish universal product superiority or a drop-in replacement. The full thickness series and the electrical results are in [Case 001 — FT-BN035 vs SP2000 Reference Sample]({{ '/benchmark-evidence/ft-bn035-vs-sp2000-reference-sample/' | relative_url }}).

### 10. FT-BN050: five thicknesses, one test

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-ft-bn050-thickness-series.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-ft-bn050-thickness-series.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-ft-bn050-thickness-series.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Internal ASTM D5470 testing at 50 psi measured FT-BN050 thermal resistance rising from 0.179 °C·in²/W at 0.21 mm to 0.292 °C·in²/W at 0.52 mm across five tested thicknesses. The thinnest sample still cleared 5 kV breakdown voltage (ASTM D149), and the thicker samples cleared 6 kV — so the lesson is not "thinner is always better" but "choose the thinnest validated interface that still meets gap, tolerance, insulation, mechanical and reliability requirements." The values apply to the tested samples and conditions only. The footage shows a representative gap pad as illustration — the tested FT-BN050 sample is white. The full series is in [Case 002 — FT-BN050 Thermal Resistance vs Thickness]({{ '/benchmark-evidence/ft-bn050-thermal-resistance-vs-thickness/' | relative_url }}).

### 11. Non-silicone is not a cleanliness test

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-non-silicone-not-cleanliness.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-non-silicone-not-cleanliness.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-non-silicone-not-cleanliness.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

For 800G/1.6T optical modules, "non-silicone" describes construction, not a test result: cleanliness near the optical zone needs a defined test, a stated volatile or extractable limit and an acceptance criterion set by the product requirement. Ask which test and what limit — a label is not evidence. No cleanliness or outgassing value is claimed in this clip. The full analysis is in [Case 005 — Optical-Module Non-Silicone Pad]({{ '/benchmark-evidence/optical-module-non-silicone-pad/' | relative_url }}).

### 12. 20 kV breakdown — at what thickness?

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-hv-breakdown-thickness.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-hv-breakdown-thickness.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-hv-breakdown-thickness.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

High-voltage insulation pads are now marketed with breakdown voltages of up to 20 kV under DC load (Parker Chomerics CHO-THERM HV announcement, 17 March 2026, with thermal conductivity of 1.1–3.3 W/m·K). That headline number is only comparable with its specimen thickness and test method, and a breakdown voltage is not a qualified continuous working voltage. When you evaluate any kV-class insulator — incumbent or second source — ask for the four together: kV, mm, method and design margin. No breakdown or working-voltage value for our own materials is claimed in this clip. Background: [Thermal Insulator for OBC Power Devices]({{ '/thermal-insulator/thermal-insulator-for-obc-power-devices/' | relative_url }}) and [Case 004 — OBC Power-Device Insulation]({{ '/benchmark-evidence/obc-power-device-insulation/' | relative_url }}).

### 13. Your TIM separated. Press it back?

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-tim-separated-rework.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-tim-separated-rework.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-tim-separated-rework.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

When a heatsink separates from a module in storage or rework, pressing the old interface back together is not a repair: reattaching with previously used TIM can trap air between the contact surfaces, increasing thermal resistance and risking overheating — the same answer NVIDIA staff gave on their developer forum in December 2026 when asked about reusing the material in a separated Jetson Orin AGX dev kit. Proper rework removes the old material from both surfaces, fits fresh material sized to the measured gap, and verifies temperatures under load. Start with the [Thermal Pad Thickness Selection Guide]({{ '/thermal-pad/thermal-pad-thickness-selection-guide/' | relative_url }}) and [Thermal Pad Compression Ratio Explained]({{ '/thermal-pad/thermal-pad-compression-ratio-explained/' | relative_url }}).


### 14. 7.5 W/m·K gel — will it stay put?

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-vertical-slump-stays-put.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-vertical-slump-stays-put.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-vertical-slump-stays-put.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Parker Chomerics' THERM-A-GAP GEL 75VT is a 7.5 W/m·K one-component dispensable gel whose "VT" stands for Vertical Tackiness — form-stable and formulated to retain its position on vertical, vibration-exposed automotive mounts such as ADAS electronics. That is the right question to ask of any vertical-mount gel: not only the conductivity, but the slump or migration result at the stated bond-line thickness after vibration and thermal cycling. The footage shows a representative gap pad as illustration, not the gel. See [Why Does Thermal Gel Pump Out?]({{ '/thermal-gel/why-does-thermal-gel-pump-out/' | relative_url }}) and [Common Thermal Gel Dispensing Problems]({{ '/thermal-gel/common-thermal-gel-dispensing-problems/' | relative_url }}).

### 15. Pump-out: ask for cycling data

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-pcm-pumpout-cycles.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-pcm-pumpout-cycles.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-pcm-pumpout-cycles.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

"Anti-pump-out" is a claim; cycling data is the evidence. Solstice's PTM6880 phase-change material is a current example: in manufacturer data published by distributor Krayden, thermal resistance rose 30–42% after 750 thickness cycles (gap alternating 70–120 µm, TIMA 5 per ASTM D5470), versus 85–119% for the commercially available PTM7950 in the same test, with the spread depending on test gap. That is manufacturer data, not independent measurement — which is exactly the point of this clip: before accepting any pump-out claim, ask whose test it was, at what gap, and by what method. No pump-out or cycling value for our own materials is claimed here, and the footage shows a representative pad sheet as illustration, not the phase-change material. Background: [Why Does Thermal Gel Pump Out?]({{ '/thermal-gel/why-does-thermal-gel-pump-out/' | relative_url }}).

### 16. Busbar pad: specify the terminal

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-busbar-pad-footprint.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-busbar-pad-footprint.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-busbar-pad-footprint.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

On a busbar, the interface earns its keep at the terminal island, not across the bar face. In one busbar vendor's published case — an unnamed European PCS integrator's 800 A laminated bar returned with the output terminal at 96 °C while the bar face 40 mm away measured 78 °C — teardown found the pad had been die-cut 2 mm oversize, so a corner folded and left a 0.3 mm air pocket across roughly a fifth of the terminal area; a 0.5 mm, 3.0 W/m·K pad die-cut to the footprint took the terminal to 81 °C while the bar face moved by 1 K. Those are the vendor's own case numbers, not our measurement and not a value claimed for our materials. The transferable rule: specify the pad for the hot spot's heat flux, die-cut it to the footprint so it cannot fold, and verify the terminal temperature — not just the bar face. Background: [TIM Selection for PCS]({{ '/pcs/tim-selection-for-pcs/' | relative_url }}) and [Case 003 — PCS Power-Module TIM Selection]({{ '/benchmark-evidence/pcs-power-module-tim-selection/' | relative_url }}).

### 17. Cold-plate flatness picks your TIM

<video controls preload="metadata" poster="{{ '/assets/videos/engineering-short-cold-plate-flatness.jpg' | relative_url }}" width="1280" height="720" style="width:100%;height:auto;">
  <source src="{{ '/assets/videos/engineering-short-cold-plate-flatness.mp4' | relative_url }}" type="video/mp4">
  Your browser cannot play this video inline. <a href="{{ '/assets/videos/engineering-short-cold-plate-flatness.mp4' | relative_url }}">Download the 10-second video (MP4, 10 s)</a>.
</video>

Before comparing W/m·K, check how flat the mounting face is. A cold-plate vendor's engineering guide (December 2026) puts the target grease bond line under a power module at about 20–50 µm, and notes that a pad out of flat by 50 µm makes the grease two to three times thicker in places, with local thermal resistance rising in proportion; its typical flatness values run about 0.02–0.05 mm over a large IGBT module footprint and 0.02–0.03 mm for SiC/IGBT modules without a baseplate. Those are the guide's typical values, not our measurement and not a value claimed for our materials — always check the specific module datasheet. The selection rule: flatness decides whether a thin grease or phase-change layer can work at all, or whether the gap stack needs a pad or gel with real thickness to absorb it. Background: [Thermal Pad Thickness Selection Guide]({{ '/thermal-pad/thermal-pad-thickness-selection-guide/' | relative_url }}) and [How to Select a Thermal Pad]({{ '/thermal-pad/how-to-select-a-thermal-pad/' | relative_url }}).

<script type="application/ld+json">[{"@context": "https://schema.org", "@type": "VideoObject", "name": "How compression changes thermal resistance", "description": "A 2.0 mm thermal gap pad installed in a 1.6 mm gap is compressed 0.4 mm (20%); the clip shows the theoretical bulk resistance for that installed state.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-compression-thermal-resistance.jpg", "uploadDate": "2026-11-10", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-compression-thermal-resistance.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Pick a pad thicker than the gap", "description": "A 10-second explainer: the pad must be thicker than the gap it fills, illustrated with a 2.0 mm pad in a 1.6 mm gap.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pad-thicker-than-gap.jpg", "uploadDate": "2026-11-12", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pad-thicker-than-gap.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Same W/m·K, different installed resistance", "description": "Two materials can share the same datasheet conductivity and still behave differently once installed; compare thermal resistance under matched conditions.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-same-wmk-different-resistance.jpg", "uploadDate": "2026-11-14", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-same-wmk-different-resistance.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "PCS module: two gaps, one thermal budget", "description": "Worked calculation examples from Case 003: a thin IGBT interface at 1 mm gives about 0.046 K/W while a thick magnetics gap at 3 mm gives about 0.625 K/W — roughly thirteen times more.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pcs-two-gaps.jpg", "uploadDate": "2026-11-17", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pcs-two-gaps.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Optical modules: 12 W/m·K is not enough", "description": "In 800G/1.6T optical modules, conductivity alone is not enough: oil bleed can contaminate optics, and Dow reports no cracking or slumping for DOWSIL TC-3120 after 1,000-hour vertical aging at 150 °C.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-optical-12w-not-enough.jpg", "uploadDate": "2026-11-19", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-optical-12w-not-enough.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "What lasts without maintenance?", "description": "Noctua's NT-CP1 carbon-nanotube pad, launched 2026-11-12, is sold as a maintenance-free alternative to paste: Igor'sLAB measured about 4 W/m·K effective at 65 °C, and the conductive nanotube layer means electrical isolation must be checked.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-maintenance-free-tim.jpg", "uploadDate": "2026-11-21", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-maintenance-free-tim.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "OBC power device: two jobs at once", "description": "Worked calculation examples from Case 004: a 0.5 mm insulator at 3 W/m·K over 50 × 50 mm² gives about 0.067 K/W; doubling the thickness doubles the bulk resistance, and halving the conductivity doubles it again.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-obc-power-device-insulation.jpg", "uploadDate": "2026-11-26", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-obc-power-device-insulation.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Second-sourcing a Dow 5121C pad?", "description": "A Dow 5121C alternative cannot be established from a W/m·K number alone: benchmark the candidate against the incumbent in the same fixture, at the same bond-line thickness, pressure, temperature and method.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-dow-5121c-second-source.jpg", "uploadDate": "2026-11-28", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-dow-5121c-second-source.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Same 0.25 mm, same 50 psi — 0.211 vs 0.267 °C·in²/W", "description": "Internal ASTM D5470 testing at about 50 psi measured the 0.25 mm FT-BN035 sample at 0.211 °C·in²/W against 0.267 °C·in²/W for the tested SP2000 reference sample — about 21% lower in this specific comparison.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-ft-bn035-vs-sp2000.jpg", "uploadDate": "2026-12-01", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-ft-bn035-vs-sp2000.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "FT-BN050: five thicknesses, one test", "description": "Internal ASTM D5470 testing at 50 psi measured FT-BN050 thermal resistance from 0.179 °C·in²/W at 0.21 mm to 0.292 °C·in²/W at 0.52 mm; the thinnest sample still cleared 5 kV breakdown voltage (ASTM D149).", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-ft-bn050-thickness-series.jpg", "uploadDate": "2026-12-03", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-ft-bn050-thickness-series.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Non-silicone is not a cleanliness test", "description": "For 800G/1.6T optical modules, non-silicone describes construction, not a test result: cleanliness needs a defined test, a stated volatile or extractable limit and an acceptance criterion.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-non-silicone-not-cleanliness.jpg", "uploadDate": "2026-12-05", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-non-silicone-not-cleanliness.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "20 kV breakdown — at what thickness?", "description": "High-voltage insulation pads are marketed with breakdown voltages of up to 20 kV under DC load (Parker Chomerics CHO-THERM HV announcement, 17 March 2026); that number is only comparable with its specimen thickness and test method, and breakdown voltage is not a qualified continuous working voltage.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-hv-breakdown-thickness.jpg", "uploadDate": "2026-12-08", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-hv-breakdown-thickness.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Your TIM separated. Press it back?", "description": "Reattaching a heatsink with previously used TIM can trap air between the contact surfaces, increasing thermal resistance; proper rework removes the old material from both surfaces and fits fresh material sized to the measured gap.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-tim-separated-rework.jpg", "uploadDate": "2026-12-10", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-tim-separated-rework.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "7.5 W/m·K gel — will it stay put?", "description": "Parker Chomerics THERM-A-GAP GEL 75VT is a 7.5 W/m·K one-component dispensable gel designed for vertical, vibration-exposed automotive mounts; for any vertical-mount gel, ask for the slump or migration result at the stated bond-line thickness after vibration and thermal cycling, not only the conductivity.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-vertical-slump-stays-put.jpg", "uploadDate": "2026-12-12", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-vertical-slump-stays-put.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Pump-out: ask for cycling data", "description": "Anti-pump-out is a claim; cycling data is the evidence. In manufacturer data published by distributor Krayden, Solstice PTM6880 thermal resistance rose 30-42% after 750 thickness cycles (70-120 µm gap, TIMA 5 per ASTM D5470) versus 85-119% for PTM7950 in the same test; ask whose test, at what gap, and by what method.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pcm-pumpout-cycles.jpg", "uploadDate": "2026-12-15", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-pcm-pumpout-cycles.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Busbar pad: specify the terminal", "description": "On a busbar the interface matters at the terminal island, not the bar face: in a busbar vendor's published case, an oversize die-cut pad folded into a 0.3 mm air pocket and the terminal ran at 96 °C; a 0.5 mm, 3.0 W/m·K pad die-cut to the footprint took it to 81 °C. Vendor case numbers, not our measurement.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-busbar-pad-footprint.jpg", "uploadDate": "2026-12-17", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-busbar-pad-footprint.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}, {"@context": "https://schema.org", "@type": "VideoObject", "name": "Cold-plate flatness picks your TIM", "description": "A cold-plate vendor's guide puts the target grease bond line under a power module at about 20–50 µm; 50 µm out of flat makes the grease two to three times thicker in places. Typical flatness values are about 0.02–0.05 mm over a large IGBT footprint. Guide typicals, not our measurement.", "thumbnailUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-cold-plate-flatness.jpg", "uploadDate": "2026-12-19", "duration": "PT10S", "contentUrl": "https://ouyangthermal.github.io/assets/videos/engineering-short-cold-plate-flatness.mp4", "embedUrl": "https://ouyangthermal.github.io/thermal-interface-materials-video/", "inLanguage": "en"}]</script>

## What the video shows

- **0:00–0:10 — The thermal challenge.** Inside an AI data center, GPUs and power electronics run hot; the contact interface between a heat-generating device and its cooling structure decides how well heat leaves the device.
- **0:10–0:20 — Thermal gap filler.** A dispensed gap filler conforms to uneven surfaces and fills the microscopic air gaps at the contact interface, giving heat a path into the heat sink.
- **0:20–0:30 — Thermal gap pad.** A compliant gap pad is placed at the power-stage interface inside an energy storage PCS and compressed under assembly, improving contact and heat transfer.
- **0:30–0:40 — Thermally conductive potting.** A two-part potting compound fills an EV power electronics module around coils, PCBs and components, supporting protection and heat transfer.
- **0:40–0:50 — Three applications.** AI infrastructure, energy storage stations and electric mobility — the same interface problem at different scales.
- **0:50–1:00 — Materials and contact.** Gap pads, gap fillers and potting compounds from HONGJING New Materials, with sample, technical evaluation and RFQ routes via Ouyang Thermal.

## Transcript

> As computing power rises, thermal challenges become more demanding.
>
> Thermal gap fillers conform to uneven surfaces, helping transfer heat.
>
> Thermal gap pads provide compliant interfaces for power electronics.
>
> Thermally conductive potting compounds support protection and heat transfer.
>
> From AI infrastructure to energy storage and electric mobility.
>
> HONGJING New Materials. Your partner for thermal interface solutions.

## Start from the application

| Need | Start here |
| --- | --- |
| Compressible sheet gap filler | [China thermal pad supplier evaluation]({{ '/thermal-pad-supplier-china/' | relative_url }}) |
| Dispensed gap filler | [China thermal gel supplier evaluation]({{ '/thermal-gel-supplier-china/' | relative_url }}) |
| AI-server power conversion | [AI server and 800V DC TIM map]({{ '/server/thermal-interface-materials-for-ai-server-power-supplies-and-800v-dc/' | relative_url }}) |
| PCS and energy storage | [PCS TIM selection]({{ '/pcs/tim-selection-for-pcs/' | relative_url }}) |
| OBC and EV power electronics | [OBC complete selection guide]({{ '/obc/thermal-interface-materials-for-obc-complete-selection-guide/' | relative_url }}) |
| Second-source qualification | [Second Source Qualification Generator]({{ '/engineering-resources/second-source-qualification-generator/' | relative_url }}) |

<aside class="cta contextual-cta"><strong>Benchmark Your Current TIM</strong><p>Send the existing material model or TDS, the application and the first result to verify — thermal, compression, dispensing or reliability. Owen can help structure a same-condition benchmark on representative hardware.</p><p><a data-conversion="tim_benchmark_click" data-source="Thermal Interface Materials Video" data-cta-type="tim_benchmark" href="{{ '/benchmark-your-current-tim/' | relative_url }}">Benchmark Your Current TIM →</a></p><p><a data-conversion="sample_request_click" data-source="Thermal Interface Materials Video" href="{{ '/request-sample/' | relative_url }}">Request a Sample</a> · <a data-conversion="whatsapp_click" data-source="Thermal Interface Materials Video" href="https://wa.me/8613367909790">WhatsApp Owen</a> · <a data-conversion="email_click" data-source="Thermal Interface Materials Video" href="mailto:5672306@gmail.com">Email Owen</a></p></aside>

## About the footage

The footage is AI-generated concept illustration. It does not depict HONGJING production facilities, production lines or any customer's hardware, and no frame should be read as a customer case, a tested result or a performance claim. OUYANG THERMAL provides engineering knowledge, application analysis, TIM selection and benchmark guidance. Hongjing New Materials Technology (Shenzhen) Co., Ltd. handles commercial inquiries, sample coordination, RFQs and supply-chain coordination.

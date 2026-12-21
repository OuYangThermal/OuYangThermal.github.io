# AI Visibility Log

Test how AI search systems answer TIM buying questions. Goal: become a citable
engineering source — never attempt to deceive AI systems.

## Test questions

1. What is thermal interface material?
2. How to select thermal pad?
3. China thermal interface material suppliers
4. SP2000 alternatives
5. Thermal pad for OBC
6. TIM for SiC module
7. TIM for IGBT
8. Thermal interface material for AI server

## Results

| Date | Platform | Question | Ouyang Thermal cited? | Competitors cited | Sources cited | Notes |
|---|---|---|---|---|---|---|
| 2026-09-27 | Google AI Overviews (Perplexity public quota exhausted, login required) | What is thermal interface material? | No | Laird, Parker Chomerics, Voltera, DigiKey | Voltera blog TIM Selection Guide, Laird TIM product page, ScienceDirect | Answer leans on supplier content hubs |
| 2026-09-27 | Google AI Overviews | How to select thermal pad? | No | Fujipoly (sidebar only) | ALLPCB guides (8-step selection process) | How-to guides win this query |
| 2026-09-27 | Google AI Overviews | China thermal interface material suppliers | No | Aochuan (Shenzhen), SinoGuide, Sheen, Naikos, Nuomi Glue | Made-in-China.com, sg-thermal.com, sheenmaterials.com | Domestic competitors cited via own sites + directories |
| 2026-09-27 | Google AI Overviews | SP2000 alternatives (thermal) | No | Bergquist (Sil-Pad 2000/A2000), Laird Tpcm, Krayden, MG Chemicals | New England Die Cutting, Krayden | Our /sp2000-alternative-evaluation/ not cited |
| 2026-09-27 | Google AI Overviews | Thermal pad for OBC (EV) | No | Jiuju, Sheen, MacDermid Alpha, Aochuan | jiujutech.com, sheenmaterials.com, MacDermid Alpha | Our OBC pages not cited |
| 2026-09-27 | Google AI Overviews | TIM for SiC power module | No | HALA, Semikron Danfoss, Infineon | IDTechEx, Infineon Developer Community, IEEE Xplore | Standards/community sources dominate |
| 2026-09-27 | Google AI Overviews | TIM for IGBT module | No | 3M, Bergquist, Panasonic, Shin-Etsu, Wakefield, Infineon, Fuji Electric | IEEE Xplore, Infineon Developer Community, Fuji app notes | Global brands dominate product queries |
| 2026-09-27 | Google AI Overviews | Thermal interface material for AI server | No | Honeywell PTM7950, Indium, Sheen, Krayden | ACS Material, Krayden blog, Indium Corp, NEDC | Our AI server page not cited |

## Rules

- Record what is observed; one AI answer is not a ranking.
- Note WHY competitors get cited (data tables? clear definitions? tools?) and close that gap with real content.

## Retest cadence
- Monthly, or after a major content/authority push. One AI answer is not a ranking — track trends, not snapshots.

## Key pattern (2026-09-27)

- Ouyang Thermal: **zero mentions** across all 8 queries — answers and cited sources.
- What gets cited: supplier-owned how-to guides and content hubs (Voltera blog, ALLPCB, Krayden blog, New England Die Cutting, Sheen sites) + standards/communities (IEEE Xplore, Infineon Developer Community).
- Implication: AI citation is winnable without outspending Henkel/Laird — citable how-to methodology content (selection guides, test conditions, comparison frameworks) is the format AI prefers. Our engineering tools and Gate 0-6 qualification content are the right asset class; they need more authority signals and clearer citation packaging (methodology, test conditions, last-updated, author).
- "China TIM suppliers" answers cite domestic competitors via their own sites + Made-in-China/Alibaba — a supplier-listing presence gap to close with real profiles only.

## Retest cadence

- Monthly, or after a major content/authority push. One AI answer is not a ranking — track trends, not snapshots.

## Retest 2026-10-08 — Perplexity BLOCKED (login wall, no data)

Two live-browser attempts, both failed with zero data gathered:
- Attempt 1: browser agent reported failure after 22 steps on the "How to select thermal pad?" search page; no per-query table produced.
- Attempt 2 (narrowed brief, 2 queries): Perplexity now shows a **non-dismissible** full-page sign-in wall ("登录以继续使用 Perplexity" — Log in to continue using Perplexity) after the brief "researching" state. No close button; Escape does not dismiss it. Per the no-bypass rule the task stopped; query 2 ("Dow 5121C alternative") never attempted.

**Change vs 2026-09-29:** the wall was dismissible then (modal appeared twice, both dismissible); it is now a hard block on public search. Standing baseline remains the 2026-09-29 result (Ouyang Thermal: zero mentions across 3 questions).

**Implication:** Perplexity public search is no longer a usable AI-visibility test route without login. Next retest options: (a) Google AI Overviews (worked 2026-09-27), (b) another AI answer engine with public access, (c) skip AI retest until after a major content/authority push. Do NOT attempt to bypass the login wall.

## Retest 2026-09-29 — Perplexity (3 questions)

Retest executed on perplexity.ai (no login): all three answers fully generated, no blocking login wall/quota/CAPTCHA (a "sign in to continue" modal appeared twice but was dismissible).

**Result: Ouyang Thermal — zero mentions across all 3 questions**, answers and source lists alike. Unchanged from the 2026-09-27 baseline (the 2026-09-29 calculator methodology upgrade had not yet had time to matter for indexing/citation).

| Date | Engine | Question | Ouyang cited? | Brands mentioned/cited | Sources cited |
|---|---|---|---|---|---|
| 2026-09-29 | Perplexity | What is thermal interface material? | No | Laird, Indium, Boyd, Ohmite (via sources, not in answer body) | en.wikipedia.org, laird.com (×3), indium.com, boydcorp.com, ohmite.com, onlinelibrary.wiley.com, electronics-cooling.com, forum.digikey.com |
| 2026-09-29 | Perplexity | How to select thermal pad? | No | Sheen Thermal, T-Global, AiVon, Power CTC, NFION Thermal, ALLPCB (via sources) | allpcb.com ("How to Choose Thermal Pads for PCB Applications"), sheenthermal.com, tglobaltechnology.com, nfionthermal.com, powerctc.com, aivon.co.kr |
| 2026-09-29 | Perplexity | Thermal interface material for AI server | No | Ziitek (cited inline in answer body), Laird, Intel, Google, Tesla, IBM, Arctic, Krayden, Sheen, NovoLINC/MaxLINC | eps.ieee.org, krayden.com, ziitek.com (×2), patsnap.com, sheenthermal.com, sheenmaterials.com, igorslab.de, finance.yahoo.com (ResearchAndMarkets) |

### Reads (hypotheses, not facts)

1. **Q2 ("How to select thermal pad?") is the most winnable format**: all 6 cited sources are how-to content sites, no dominant brand owns the answer. Our calculator + selection tool are exactly this asset class.
2. **ALLPCB validation signal**: Perplexity already cites ALLPCB's thermal-pad guide — our Batch 1 outreach target. A calculator link from that article would put us directly in the citation path. Follow-up #1 (2026-10-02 – 2026-10-04) matters more now.
3. **Q3 cites R = t/(k·A) explicitly** in selection criteria — our calculator page covers exactly this formula; needs indexation + a citing page.
4. **Q1 is brand/Wikipedia territory** (Laird ×3, Wikipedia) — not worth chasing head-on; win via Q2/Q3-style methodology content instead.

## Retest 2026-10-12 — Google AI Overviews: findings not retrievable

- Live-browser task ran the 3 test questions on google.com ("What is thermal interface material?", "How to select thermal pad?", "Thermal interface material for AI server") and reported completion via handoff, but its final report was NOT delivered to this run — per-question results cannot be verified or quoted.
- Recorded honestly: no AI-visibility data obtained this week. Do NOT report "Ouyang Thermal still not cited" or any per-question result as a finding.
- Standing baseline remains the 2026-09-29 Perplexity retest (Ouyang Thermal: zero mentions across 3 questions) and the 2026-10-08 Perplexity login-wall note (public search no longer usable without login). Next retest after a major content/authority push, or when a reliable public route is confirmed.

## Retest 2026-10-12 — CORRECTION: browser findings delivered (Google AI Overviews, 3 questions)

- The 2026-10-12 browser task's structured report arrived after the earlier log entry was pushed. Real findings (plain google.com searches, English UI, ~15:00 CST; AI Overview appeared for all 3 questions):
- **Ouyang Thermal: NOT mentioned or cited in any of the 3 answers or their source lists.** Unchanged from the 2026-09-29 baseline.
- The earlier 2026-10-12 entry ("findings not retrievable") is superseded by this correction.

| Date | Engine | Question | Ouyang cited? | Brands mentioned/cited | Sources cited |
|---|---|---|---|---|---|
| 2026-10-12 | Google AI Overviews | What is thermal interface material? | No | Laird, Voltera, Parker Chomerics, Indium, Boyd, Honeywell, DigiKey, Prostech, RS Components, Wikipedia | Laird TIM page, Indium TIM page, Wikipedia, Parker Chomerics TIM page, Boyd TIM page, Voltera "Thermal Interface Material (TIM): Selection Guide", Honeywell TIM role article, Prostech TIM/YouTube, DigiKey editorial, RS Components guide, Parker Chomerics theory/YouTube |
| 2026-10-12 | Google AI Overviews | How to select thermal pad? | No | Arctic, Gelid, Fujipoly, ALLPCB, T-Global, CTC POWER, Sheen, FIBERSTAMP, New England Die Cutting, SerpentX Tech, Tech YES City, Springgrasstech | ALLPCB "Beginner's Guide to Thermal Pads", T-Global guide, CTC POWER guide, Sheen 2026 guide, FIBERSTAMP selection guide, NEDC GPU/CPU thermal pad guides, SerpentX Tech/Tech YES City YouTube tutorials, Springgrasstech, one 2026-05 selection article (domain not visible) |
| 2026-10-12 | Google AI Overviews | Thermal interface material for AI server | No | Indium, Krayden, New England Die Cutting, Laird, Sheen, Honeywell (PTM7950/PTM7900), DuPont (TGel 600), NVIDIA (H100/H200/B200 as examples) | Krayden blog (AI server TIM, Nov 2025), Indium metal TIMs for AI GPU (Dec 2025), Laird TGel 600 (Apr 2025), NEDC engineer's guide (Aug 2025), Sheen AI server pages (Jul/Sep 2026), one Sep 2026 best-practices article (domain not visible) |

### Reads (hypotheses, not facts)

1. **Q2 is the most winnable format, confirmed again**: every cited source is a how-to guide built around conductivity/thickness data tables (ALLPCB, T-Global, CTC POWER, Sheen, NEDC, FIBERSTAMP). Our three methodology-packaged tools are exactly this asset class. Notably, **ALLPCB's "Beginner's Guide to Thermal Pads" is in the citation path** — our Batch 1 outreach target — which raises the value of that relationship (and its prepared-but-unsent follow-up).
2. **Q1 cites Voltera's TIM Selection Guide with a product-selection table** — our other Batch 1 target. Both outreach targets sit directly in the AI citation path; the TIM Selection Tool upgrade (this week) is the right asset to keep pitching them.
3. **Q3 is won by application-specific data/specs blogs** (Indium metal TIMs, Laird TGel 600, Krayden distributor blog, Sheen AI-server pages). Our AI server page is not cited — a data/spec-anchored AI-server piece (real specs, no invented data) remains the gap; requires the user's real product data before it can be built honestly.
4. Domestic competitors (Sheen) appear in Q2/Q3 via their own sites — the "China supplier presence" gap persists; not closable with content alone.
5. AI Overview content is dynamic/personalized — this is a 2026-10-12 ~15:00 CST snapshot, not a ranking. Retest monthly or after a major push.

## Retest 2026-10-19 — Google AI Overviews (2 questions, no login)

- Live-browser run 15:10–15:20 CST, plain google.com English queries. AI Overview rendered for both.
- **Ouyang Thermal: NOT mentioned or cited in either answer or their cited sources.** Unchanged from the 2026-10-12 baseline. One AI answer is not a ranking — this is a snapshot.

| Date | Engine | Question | Ouyang cited? | Brands mentioned/cited | Sources cited |
|---|---|---|---|---|---|
| 2026-10-19 | Google AI Overviews | How to select thermal pad? | No | None in answer body (only component types: GPU, CPU, MOSFET, VRAM, SSD) | tglobaltechnology.com (T-Global how-to/selection guide), powerctc.com (CTC Power guide), allpcb.com (PCB vendor guide with size table), Sheen Technology (conductivity & hardness guide), FIBERSTAMP (selection guide), Shenzhen AOCHUAN Technology (selection guide), Tech YES City YouTube video (thermal pad comparison) |
| 2026-10-19 | Google AI Overviews | Thermal interface material for AI server | No | Honeywell (PTM7900/7950/6000), Indium Corporation, Boston Materials (LMZ) | blog.krayden.com (Krayden AI-server TIM guide), indium.com (metal TIMs for AI GPU), eps.ieee.org (IEEE Electronics Packaging Society TIM strategy whitepaper), exponentialindustry.com, OCP YouTube (2026-10-15), Semiconductor Digest, nedc.com (NEDC engineer's guide), sheenthermal.com, sheenmaterials.com |

### Reads (hypotheses, not facts)

1. **Q1 is still won by manufacturer how-to/selection guides and data tables** (gap measurement, W/mK ranges, hardness tables) — ALLPCB remains in the citation path (Batch 1 outreach target; follow-up closed per user decision 2026-10-09). A re-run of the same question cited a different set (ziitek.com.vn, haktak.com, TermoPasty, thermalconductivematerials.com) — citation sets vary by exact phrasing; one snapshot is not a ranking.
2. **Q2 is won by recent (2025–2026) topical application guides + one engineering whitepaper** (IEEE EPS). No Chinese manufacturer brands appear anywhere. Our AI-server page is not cited — still a data/spec-anchored content gap; requires the user's real product data before it can be built honestly.
3. This week's TDS Comparison Tool packaging (assumptions + worked example + provenance) is the right asset class for Q1-style citations; it needs indexation + an external citing page to enter the path.

## Retest 2026-10-27 — Google AI Overviews (3 questions, no login)

- Live-browser run 14:53–14:54 CST, plain google.com English queries (hl=en, signed-out; location shown from IP as Seattle-Tacoma / Seattle, Washington). AI Overview rendered for all three.
- **Ouyang Thermal: NOT mentioned or cited in any of the 3 answers or their source lists.** Unchanged from the 2026-10-19 baseline. One AI answer is not a ranking — this is a snapshot.

| Date | Engine | Question | Ouyang cited? | Brands mentioned/cited | Sources cited |
|---|---|---|---|---|---|
| 2026-10-27 | Google AI Overviews | What is thermal interface material? | No | Laird, Parker Chomerics, Honeywell, Voltera, DigiKey, MG Chemicals | laird.com, en.wikipedia.org, sciencedirect.com, youtube.com (Prostech), digikey.com, voltera.io, plus RS Components, Modus Advanced, Hardware Whisperer |
| 2026-10-27 | Google AI Overviews | How to select thermal pad? | No | Sheen Technology, CTC POWER, ALLPCB, FIBERSTAMP, T-Global (no specific product brand named in the Overview text) | powerctc.com, allpcb.com, fiberstamp.com, tglobaltechnology.com, Sheen Technology guide, SerpentX Tech YouTube |
| 2026-10-27 | Google AI Overviews | Thermal interface material for AI server | No | Indium Corporation, Sheen, DOWSIL TC-5960 / TC-3080 (Dow products named as examples), Indium Heat-Spring | indium.com, sheenthermal.com, semiconductor-digest.com, New England Die Cutting, Intel YouTube |

### Reads (hypotheses, not facts)

1. **Q1 is still supplier-hub territory** (Laird/Wikipedia/Voltera/DigiKey) — not worth chasing head-on; win via Q2-style methodology content.
2. **Q2 is still won by manufacturer how-to/selection guides with data tables** (thickness/gap ranges, W/mK bands, hardness) — ALLPCB, T-Global, CTC POWER, FIBERSTAMP and Sheen all remain in the citation path. Our methodology-packaged tools are the right asset class; the second-source generator packaging this week completes the set across all five tools.
3. **Q3 names Dow product examples (DOWSIL TC-5960/TC-3080) inline** — the Dow 5121C alternative page's framework (no invented incumbent data) stays the honest route into this query; no new data claim is justified by this snapshot.
4. Citation sets keep varying by exact phrasing and location — one snapshot is not a ranking. Next retest monthly or after a major content/authority push.

## Retest 2026-11-02 — Google AI Overviews (3 questions, no login)

- Live-browser run 14:53–14:55 CST, plain google.com English queries (hl=en, signed out; location shown as El Paso County, Colorado, "based on your past activity"). AI Overview rendered for all three.
- **Ouyang Thermal: NOT mentioned or cited in any of the 3 answers or their source lists.** Unchanged from the 2026-10-27 baseline. One AI answer is not a ranking — this is a snapshot. A Google "unusual traffic" check appeared once and was cleared without login; one query was first run with literal quotation marks and re-run unquoted — the unquoted result is recorded below.

| Date | Engine | Question | Ouyang cited? | Brands mentioned/cited | Sources cited |
|---|---|---|---|---|---|
| 2026-11-02 | Google AI Overviews | How to select thermal pad? | No | Thermal Grizzly (Minus Pad 8), Gelid (GP-Extreme / GP-Ultimate), ARCTIC | T-Global Technology, CTC POWER, ALLPCB, New England Die Cutting, AiVon, FIBERSTAMP, YouTube tutorials, LinkedIn, Reddit (r/nvidia) |
| 2026-11-02 | Google AI Overviews | SP2000 alternatives | No | Astell&Kern (SP3000/SP3000T/SP2000T/Kann Ultra/SE300/Kann Max), Cayin, Shanling, HiBy, Sony | Headfonia, Porta Fi, Facebook (Astell&Kern User Group), YouTube (Bloom Audio) |
| 2026-11-02 | Google AI Overviews | Thermal pad for OBC | No | None named in the Overview body | No named source in the Overview body; related results showed Dongguan Hongtui, Ziitek, HakTak, JIUJU, Amazon |

### Reads (hypotheses, not facts)

1. **"SP2000 alternatives" is an ambiguous query — it is currently captured by the Astell&Kern A&ultima SP2000 audio player**, not by any thermal-pad content. The SP2000 page should never be optimized for the bare "SP2000 alternatives" phrase; qualified phrasing ("SP2000 thermal pad alternative", "Sil-Pad 2000 alternative") is the only honest route into this intent. No page change is justified by this snapshot alone.
2. **"Thermal pad for OBC" returned only a single definitional sentence** with no how-to steps, data table, or product list — the query is thin in AI answers today; our OBC guide and OBC gel second-source article are the existing assets, and no new OBC page is justified by this snapshot.
3. **Q1 is still won by manufacturer how-to/selection guides with data tables** (thickness bands, W/m·K tiers, hardness, compression rule) — ALLPCB, T-Global, CTC POWER, FIBERSTAMP remain in the citation path. This week's methodology packaging of `/thermal-pad/how-to-select-a-thermal-pad/` (selection steps, Python-verified worked example, assumptions/limits, provenance) is aimed exactly at this format. FIBERSTAMP was checked for a verifiable editorial contact this run: none found — do not pitch without one (see BACKLINK_GAP.md 2026-11-02).
4. Citation sets keep varying by exact phrasing and location — one snapshot is not a ranking. Next retest monthly or after a major content/authority push.

## Retest 2026-11-10 — Google AI Overviews NOT run; web-search fallback (organic only)

- The 2026-11-09 loop's live-browser AI task (962c7c54) never returned a result; its window closed with no handoff. The finishing subagent has no live-browser capability, so the Google AI Overviews retest of the 4 GEO 2.0 bank questions could NOT be executed. No AI-citation claim is made from this entry.
- Fallback executed 2026-11-10 ~15:15 CST via browser.search (plain web search, top returned results only — a partial SERP snapshot, not a ranking, and NOT an AI answer). Ouyang Thermal / ouyangthermal.github.io did not appear in the returned results for any of the 4 questions.

| Date | Engine | Question | Ouyang in returned results? | Top results observed |
|---|---|---|---|---|
| 2026-11-10 | Web search (fallback) | Thermal pad for 800G optical transceiver | No | Sheen graphene pad for 800G OSFP (×2 pages), ysdiecut optical-module thermal guide, Ecotherm 400G/800G/1.6T guide, SiliconePlus custom 800G pad |
| 2026-11-10 | Web search (fallback) | Best thermal gap pad manufacturer | No | Sheen "Best TIM Manufacturers 2026" guide, Accio supplier directory, igorslab compression-test roundup, Marian gap-pad guide |
| 2026-11-10 | Web search (fallback) | Silicone free thermal pad supplier | No | Kitagawa (KGS) silicone-free pads, Rathbun/3M non-silicone, Sheen (×3: medical, LiDAR, general), Farnell non-silicone comparison, Schlegel |
| 2026-11-10 | Web search (fallback) | Alternative to Dow 5121C thermal pad | No | Farnell/Bergquist/T-Global datasheets, 3G Thermaworx, Gluespec gap-filler catalog — no page directly answers the Dow 5121C alternative question |

### Reads (hypotheses, not facts)

1. Sheen is the most aggressive competitor in the exact queries we target (800G pad, best-manufacturer, silicone-free) — data-rich pages with test reports and ASTM methods, updated within days. Our 800G article's methodology packaging (2026-11-09) is the right format but needs indexation (GSC: only the homepage indexed as of 2026-11-09) before it can appear.
2. The Dow 5121C query returns generic datasheets, no direct answer page — our /dow-5121c-alternative-evaluation/ is the only direct-answer asset, but it is not indexed/ranking yet.
3. Live AI Overview retest still owed — run it from the parent agent's live browser before the next weekly loop, or accept the gap and retest after the 12W/silicone-free pages land and indexation improves.

## Retest 2026-11-10 — Google AI Overviews LIVE (parent agent browser task, 15:20–15:26 CST)

- Method: signed-out, google.com (hl=en, location shown Denton County, Texas), each question searched, AI Overview fully expanded before recording. A "unusual traffic" check appeared at the start and was passed via reCAPTCHA; no sign-in, no settings changed, nothing submitted. Single snapshot, not a ranking.
- Result: AI Overview appeared for all 5 questions. Ouyang Thermal / ouyangthermal.github.io was mentioned or cited in 0 of 5 AI Overviews.
- Bright spot: Q4 "Alternative to Dow 5121C thermal pad" — our /dow-5121c-alternative-evaluation/ page ranked #2 in organic results (only top-5 organic appearance for us across the 5 questions), but did NOT enter the AI Overview.

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-11-10 | Google AI Overviews | Best thermal gap pad manufacturer | No | Henkel (Bergquist), Parker Chomerics, Laird, GLPOLY, Kerafol, HALA Contec; Fortune Business Insights | Kerafol; Parker Hannifin; GLPOLY; GALLOP INNOTEK; HALA Contec |
| 2026-11-10 | Google AI Overviews | Silicone free thermal pad supplier | No | Kitagawa, Shiu Li/LiPOLY, Universal Science/Materials Direct, T-Global, GLPOLY, Amec Thermasol, Stanford Advanced Materials | KITAGAWA; T-Global; JARO Thermal; SHEEN Thermal; Stanford Advanced Materials |
| 2026-11-10 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Henkel, Boyd, H.B. Fuller, DuPont, Saint-Gobain, Sika, Elkem, Polymer Science | Tocco Earth; Polymer Science; Sika Automotive; Saint-Gobain Tape Solutions; Elkem |
| 2026-11-10 | Google AI Overviews | Alternative to Dow 5121C thermal pad | No | DOWSIL TC-5026/TC-5622, Arctic Silver 5, ARCTIC MX-4/MX-7, 3M 5519, Parker Chomerics THERM-A-PAD, Gelid GP-Ultimate | Dow; ouyangthermal.github.io (#2); Reddit r/AskPCGamers; Ellsworth Adhesives; iFixit |
| 2026-11-10 | Google AI Overviews | Thermal pad for 800G optical transceiver | No | Ziitek, SiliconePlus, CR Technology EVSF800-80, Thermal Grizzly Minus Pad 8; Ziitek, Power Electronic Tips, ALLPCB | Ziitek; SiliconePlus; Facebook; L-P; SHEEN Thermal |

### Reads (hypotheses, not facts)

1. The Dow 5121C page is our only query where we already rank organically (#2) — and still not cited in the AI Overview. Ranking alone does not buy AI citation; the Overview's cited set is dominated by big-brand/manufacturer and distributor sources.
2. The 800G and silicone-free Overviews cite data-rich manufacturer pages (Kitagawa with Shore/conductivity ranges, Ziitek case study). Our 800G methodology packaging is the right format, but the page is not indexed yet (GSC: only homepage indexed as of 2026-11-09) — indexation remains the first gate.
3. Next retest after the 12W/silicone-free pages land and indexation improves, or monthly.

## Retest 2026-11-16 — Google AI Overviews (4 questions, no login)

- Live-browser run 2026-11-16 15:17–15:18 CST (browser task 15:15–15:19 CST), plain google.com English queries (hl=en, signed-out; location shown in page footer as Colorado Springs, Colorado). AI Overview rendered for all four; each fully expanded ("Show more") before recording. A Google "unusual traffic" check appeared on Q1 and was cleared via one reCAPTCHA (traffic-lights grid, first attempt); no sign-in, no settings changed, nothing submitted. Single snapshot, not a ranking.
- **Ouyang Thermal: NOT mentioned or cited in any of the 4 AI Overviews or their source lists.** Unchanged from the 2026-11-10 baseline. One AI answer is not a ranking — this is a snapshot.

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-11-16 | Google AI Overviews | Best thermal gap pad manufacturer | No | Bergquist/Henkel, Parker Chomerics, Laird/DuPont, Kerafol, GLPOLY, ARCTIC; Henkel, Modus Advanced, Parker Hannifin, Orion, Kerafol, GLPOLY, GALLOP INNOTEK, Laird (+8 sites) | Kerafol; Parker Hannifin; Modus Advanced; GALLOP INNOTEK; Laird |
| 2026-11-16 | Google AI Overviews | Silicone free thermal pad supplier | No | Amec Thermasol, Kitagawa, Shiu Li/LiPOLY, T-Global, GLPOLY, Gallop Innotek, Henkel Bergquist, Stanford Advanced Materials; Newark, Kitagawa, DigiKey, T-Global, GLPOLY, Gallop, NEDC, Stanford (+14 sites) | Kitagawa (kgs-ind.com); JARO Thermal; Stanford Advanced Materials; NEDC; SHEEN Thermal |
| 2026-11-16 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Henkel, H.B. Fuller, DuPont, Saint-Gobain, Boyd, Sika, PPG, 3M, Polymer Science, Shin-Etsu, Parker Hannifin, Fujipoly, Wacker, Bostik, Polytec PT; Saint-Gobain, Polymer Science, Tocco Earth (+10 sites) | Tocco Earth; Polymer Science; Saint-Gobain; H.B. Fuller; LinkedIn |
| 2026-11-16 | Google AI Overviews | Alternative to Dow 5121C thermal pad | No | Dow/DOWSIL, Arctic Silver, Noctua, Thermal Grizzly, Carbice, Up Siren, MaxT; Farnell, Krayden, Tom's Hardware, Club386, YouTube, Reddit/Gamers Nexus (+9 sites) | Dow; ouyangthermal.github.io (#2); Reddit r/AskPCGamers; Ellsworth Adhesives; Quora |

### Reads (hypotheses, not facts)

1. The Dow 5121C page holds organic #2 for its exact query for the second consecutive live test (2026-11-10 and 2026-11-16) — and is still NOT cited in the AI Overview. Ranking alone does not buy AI citation; the Overview's cited set is dominated by big-brand/manufacturer and distributor sources.
2. Q4's Overview now frames the product explicitly: DOWSIL TC-5121/TC-5121C is a flowable, non-curing thermal grease (not a pre-cut solid pad), ~2.5–2.8 W/m·K, and recommends grease alternatives (TC-5351, TC-5688 ~8.0 W/m·K, Arctic Silver 5, Noctua NT-H1/H2) plus solid-pad alternatives (Thermal Grizzly CryoSheet, Carbice). Watch item: if the AI framing of "5121C = grease, not pad" hardens, our /dow-5121c-alternative-evaluation/ page's framing should be re-checked against it — no page change made on this snapshot alone.
3. Q1/Q2/Q3 citation sets are stable in character (manufacturer/distributor how-to and product hubs; Sheen still in the silicone-free top 5; Kitagawa/JARO/Stanford hold the silicone-free organic top 3). Our grease-hub upgrade (2026-11-16) and Case 003 are too new to have indexed; indexation remains the first gate (GSC still blocked — sitemap/index status unverifiable this week).
4. Next retest monthly or after a major content/authority push.

## Retest 2026-11-23 — Google AI Overviews (4 questions, no login)

- Live-browser run 2026-11-23 14:55–14:58 CST (browser task 14:55–14:58 CST), plain google.com English queries (hl=en, gl=us, signed-out; location shown in page footer as Briargate, Colorado Springs, Colorado). AI Overview rendered for all four; each fully expanded ("Show more") before recording. A Google "unusual traffic" check appeared on Q1 and was cleared via one reCAPTCHA (checkbox + bicycle image grid, first attempt); no sign-in, no settings changed, nothing submitted. Single snapshot, not a ranking.
- **Ouyang Thermal: NOT mentioned or cited in any of the 4 AI Overviews or their source lists.** Unchanged from the 2026-11-16 baseline. One AI answer is not a ranking — this is a snapshot.
- **New observation: the Dow 5121C page moved to organic #1 for its exact query** (was #2 on both 2026-11-10 and 2026-11-16) — and is STILL not cited in the AI Overview. Ranking #1 organically does not buy AI citation; the Overview's cited set for this query is distributor/retailer/forum sources (Farnell, Krayden, Biesterfeld, Reddit, Amazon, YouTube). Recorded as a snapshot observation, not a confirmed win — one snapshot is not a stable ranking.

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-11-23 | Google AI Overviews | Best thermal gap pad manufacturer | No | OSCO Ltd, Jiuju, Xiamen Joiny, Ziitek, Mouser, Newark; osco.uk.com, xmjoiny.com, linkedin.com, ziitek.com, jiujutech.com (+ Mouser/Newark product pages; 9 sources) | aokthermal.com; glpoly.com; osco.uk.com; ziitek.com; jiujutech.com |
| 2026-11-23 | Google AI Overviews | Silicone free thermal pad supplier | No | Newark, DigiKey, Kitagawa, T-Global, Jaro Thermal, Rathbun; Amec Thermasol T-5000, Shiu Li LiPOLY G200SP/G200SA, Kitagawa GCS, T-Global TG6050/Li700; kgs-ind.com, jarothermal.com, tglobaltechnology.com, rathbun-moldedproducts.com, digikey.com (9 sources) | kgs-ind.com; jarothermal.com; tglobaltechnology.com; nedc.com; samaterials.com |
| 2026-11-23 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Henkel, Sika, DuPont, BASF, Dow, Wacker, Elkem, Shin-Etsu, Saint-Gobain, Boyd, H.B. Fuller, Alpha Engineered Composites, Polymer Science; tocco.earth, polymerscience.com, tapesolutions.saint-gobain.com (9 sources) | tocco.earth; polymerscience.com; tapesolutions.saint-gobain.com; automotive.sika.com; hbfuller.com |
| 2026-11-23 | Google AI Overviews | Alternative to Dow 5121C thermal pad | No | DOWSIL TC-3015/TC-4025, Shin-Etsu X-23-7783D, Arctic MX-4, Honeywell PTM7950, Thermal Grizzly PhaseSheet PTM, Laird TPCM 7000, ARCTIC TP-3, Thermalright Odyssey, Upsiren U6 Pro; Farnell, Krayden, Biesterfeld, Gallop Innotek, Reddit, Amazon, YouTube (11 sources, all expanded and checked) | ouyangthermal.github.io (#1); weetect.com; biesterfeld.com (PDF); Reddit r/Amd; Reddit r/EtherMining |

### Reads (hypotheses, not facts)

1. The Dow page is now organic #1 for its exact query in a live snapshot — the first time any of our pages has held #1 in these tests — yet the AI Overview still does not cite it. The Overview for this query now names specific alternative products (DOWSIL TC-3015/TC-4025, Shin-Etsu X-23-7783D, Honeywell PTM7950, Laird TPCM 7000) from distributor/retailer/forum sources. If the Overview's product-naming framing hardens, our page's framework (no equivalence claim without verified data) stays the honest route, but a named-product comparison table built only from verified public TDS values would be the next format to consider — no page change made on this snapshot alone.
2. Q1's organic top 5 turned over almost completely (aokthermal, glpoly, osco, ziitek, jiuju — vs Kerafol/Parker/Modus/Gallop/Laird on 2026-11-16): manufacturer "manufacturer" pages rotate; no stable owner. Our site still does not appear in the Q1 top 5.
3. Q2/Q3 citation sets are stable in character (distributor/manufacturer product hubs; Kitagawa/JARO/T-Global hold the silicone-free organic top 3; tocco/polymerscience/Saint-Gobain hold the EV-battery top 3). Indexation remains the first gate (GSC still blocked — sitemap/index status unverifiable for the ninth week).
4. Next retest monthly or after a major content/authority push. Watch item carried forward: re-check the Dow page's organic position in the next snapshot before calling #1 a trend.

## Retest 2026-11-30 — Google AI Overviews (4 questions, no login) — FIRST CONFIRMED AI CITATION

- Live-browser run 2026-11-30 14:55–14:59 CST (browser task 14:55–15:00 CST), plain google.com English queries (hl=en, signed-out; location shown in page footer as 80923, Colorado Springs, Colorado — "From your IP address"). AI Overview rendered for all four; each fully expanded ("Show more") before recording. A Google "unusual traffic" check appeared on Q1 and was cleared via one reCAPTCHA (checkbox + crosswalk image grid); no sign-in, no settings changed, nothing submitted. Single snapshot, not a ranking.
- **FIRST CONFIRMED AI CITATION: Ouyang Thermal IS cited in the Q4 AI Overview.** In "Alternative to Dow 5121C thermal pad", the Overview's "Key Selection Checks Before Switching — Qualification testing" section carries an inline link "Ouyang Thermal's Dow 5121C Alternative Evaluation" pointing at our page; the source list's first entry is our Dow page (labeled GitHub, dated May 28, 2026); the Related-links list also carries "China Thermal Interface Material Supplier | Ouyang Thermal" (the pillar). This is the first time in the log (baseline 2026-09-27, 8 retests) that any AI answer has mentioned or cited the brand. One snapshot is not a stable citation — retest next cycle before calling it a trend.
- **Dow page organic #1 for the second consecutive snapshot** (2026-11-23 and 2026-11-30; was #2 on 2026-11-10 and 2026-11-16) — the #1 position is now a two-snapshot observation, not a single fluke, but still a snapshot, not a confirmed ranking.
- **Q4 framing hardened:** the Overview now explicitly states DOWSIL™ TC-5121C is a flowable, non-curing thermal grease (not a pre-cut pad), ~2.8 W/m·K, ~0.09 °C·cm²/W at 40 psi — matching Dow's own TDS (verified this run from the Dow TDS, Form No. 11-3587-01 A: "Greenish yellow, flowable, non-curing thermally conductive compound", 2.8 W/m·K, 0.09 °C·cm²/W at 40 psi). Our Dow page's framing was checked against this: the page never called TC-5121C a pad, but it never stated the grease form either — a one-sentence clarification with the TDS values was added this run (no URL/title change).
- Q1/Q2/Q3: Ouyang Thermal still NOT mentioned or cited. Q1's organic top 5 turned over again (Weetect, Marian, Matrix Technology, East Carbon, Fortune Business Insights — no Kerafol/Parker/Modus/Gallop/Laird this time, and no aokthermal/glpoly/osco/ziitek/jiuju either): the "best manufacturer" query has no stable owner across 4 snapshots. Q2 organic top 5 stable in character (Kitagawa, Jaro, T-Global, NEDC, SHEEN). Q3 organic top 5: tocco, Polymer Science, Saint-Gobain, JBC Technologies (new), Sika.

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-11-30 | Google AI Overviews | Best thermal gap pad manufacturer | No | Henkel/Bergquist, Laird, Parker Chomerics, Fujipoly, Wakefield; Marian, Matrix Technology, Wakefield, Fortune Business Insights, Laird, YouTube, Mouser, Reddit, Ellsworth, Newark (12 sources) | Weetect; Marian; Matrix Technology; East Carbon; Fortune Business Insights |
| 2026-11-30 | Google AI Overviews | Silicone free thermal pad supplier | No | Kitagawa, Jaro Thermal, T-Global (TG-AH900/TG-A3500), NEDC, SHEEN Thermal; Kitagawa, Jaro, DigiKey/Shiu Li, Newark/Amec Thermasol, Blikai, SHEEN, Stanford Advanced Materials (9 sources) | Kitagawa; Jaro Thermal; T-Global; NEDC; SHEEN Thermal |
| 2026-11-30 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Boyd, Polymer Science, Saint-Gobain, Sika, Elkem, DuPont, H.B. Fuller, LG Chem, Dow, Henkel, 3M, Shin-Etsu, Wacker, Parker Hannifin, Fujipoly; Saint-Gobain, Tocco Earth, Polymer Science, LinkedIn, Sika, Elkem, YouTube, Graco/LG Chem, JBC, ACS Material (12 sources) | Tocco Earth; Polymer Science; Saint-Gobain; JBC Technologies; Sika |
| 2026-11-30 | Google AI Overviews | Alternative to Dow 5121C thermal pad | **YES — first citation** | Dow, Farnell, Krayden, Gelid, Laird (Tflex HD720), Bergquist Gap Pad 5000S35, Ellsworth, Gallop Innotek, Gluespec; **Ouyang Thermal (first source, inline link in Qualification-testing section)** + pillar in Related links; Ellsworth, Gallop, Farnell (TC-5121C LV datasheet), Krayden, Gluespec, Dow, Gelid, Laird, Krayden (12 sources) | **ouyangthermal.github.io (#1)**; Biesterfeld (PDF); Krayden; NEDC; Ellsworth |

### Reads (hypotheses, not facts)

1. The first citation came from the page that already ranked #1 organically for its exact query — ranking first, then citation followed one week later. The cited section ("Qualification testing") matches the page's gated-benchmark framework, not a product claim: methodology content is what got cited, consistent with the 2026-09-27 pattern. The Dow page's new one-sentence grease-form clarification (verified TDS values) aligns the page with the Overview's hardened framing and may help the citation hold — unproven, watch next snapshot.
2. Q1 has had four different organic top-5 sets in four snapshots — the "best manufacturer" intent is genuinely unstable; our pad money page still does not appear. No page change justified by this snapshot alone.
3. Q2/Q3 citation sets are stable in character (distributor/manufacturer product hubs; Kitagawa/JARO/T-Global hold the silicone-free organic top 3). Indexation remains the first gate (GSC still blocked — sitemap/index status unverifiable for the tenth week).
4. Next retest next cycle: confirm whether the Q4 citation repeats before recording it as a stable win in WINS.md.

## Retest 2026-12-07 — Google AI Overviews (4 questions, no login) — Dow citation did NOT repeat

- Live-browser run 2026-12-07 14:54–14:55 CST, plain google.com English queries (hl=en, signed-out; footer location Colorado Springs, CO). AI Overview rendered for all four; each fully expanded before recording. One Google "unusual traffic" check on Q1 cleared via reCAPTCHA; no sign-in, no settings changed. Single snapshot, not a ranking.
- **Q4 citation did NOT repeat:** Ouyang Thermal is NOT mentioned or cited in any of the 4 AI Overviews or source lists this snapshot — including "Alternative to Dow 5121C thermal pad", where the Dow page again holds **organic #1 (third consecutive snapshot: 2026-11-23, 11-30, 12-07)** but is absent from the Overview's 7 sources (Krayden, Gallop Innotek, Dow, Tom's Hardware, YouTube, Nerd Techy). The 2026-11-30 first citation therefore remains a single-snapshot observation, NOT a stable win; WINS.md updated accordingly.
- Q1 organic top 5 turned over again (NEDC, Laird, Marian blog, Parker, Henkel — fifth different set in five snapshots). Q2: Kitagawa/JARO/T-Global hold top 3, Sheen now #4. Q3 stable character (Tocco, Polymer Science, Saint-Gobain, Sika, Elkem).

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-12-07 | Google AI Overviews | Best thermal gap pad manufacturer | No | Henkel/Bergquist, Laird, Parker Chomerics, Honeywell, Thermal Grizzly; NEDC, Laird, Parker, Henkel, Krayden, Ellsworth (11 sources) | NEDC; Laird; Marian blog; Parker; Henkel |
| 2026-12-07 | Google AI Overviews | Silicone free thermal pad supplier | No | Kitagawa, LiPOLY, GLPOLY, Jaro, 3M, Amec Thermasol; Kitagawa, JARO, DigiKey, LiPOLY, GLPOLY, NEDC (12 sources) | Kitagawa; JARO; T-Global; Sheen; NEDC |
| 2026-12-07 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Boyd, Polymer Science, Saint-Gobain, DuPont, Sika, H.B. Fuller, Elkem; Polymer Science, Tocco, Sika, Elkem, Saint-Gobain, DuPont (14 sources) | Tocco; Polymer Science; Saint-Gobain; Sika; Elkem |
| 2026-12-07 | Google AI Overviews | Alternative to Dow 5121C thermal pad | No (did not repeat 11-30) | Dow/DOWSIL TC-5121C, TC-5021, TC-5026, Arctic Silver 5; Krayden, Gallop Innotek, Dow, Tom's Hardware (7 sources) | **ouyangthermal.github.io (#1, third consecutive)**; Weetect; Biesterfeld; Tom's Hardware forums; Reddit |

### Reads (hypotheses, not facts)

1. AI citation is volatile at our scale: cited once (11-30), absent the next snapshot (12-07), while organic #1 held three snapshots running. Organic position is the steadier signal; citation needs repeated appearance before it is recorded as stable.
2. Q4's Overview source set shrank to 7 and leaned consumer/DIY (Tom's Hardware, YouTube, Arctic Silver) — the Overview's framing oscillates between qualification-testing (11-30, when we were cited) and grease-substitute shopping (12-07). Our page matches the first framing; nothing to change on the page from this snapshot alone (rank protection: organic #1).
3. Q1 remains ownerless (five different top-5 sets); Q2/Q3 citation sets stable. Indexation remains the first gate (GSC blocked, eleventh week).

## Retest 2026-12-14 — Google AI Overviews (4 questions, no login) — Dow citation returned in source list

- Live-browser run 2026-12-14 15:02–15:04 CST, plain google.com English queries (hl=en, gl=us, signed-out; footer location 80920, Colorado Springs, CO). AI Overview rendered for all four; each fully expanded and source list opened before recording. One Google "unusual traffic" check on Q1 cleared via reCAPTCHA; no sign-in, no settings changed. Single snapshot, not a ranking.
- **Q4 citation RETURNED (source-list level):** the Overview's source cards / "10 sites" list include "Dow 5121C Alternative Evaluation and Benchmark Process" (labeled GitHub, dated May 28, 2026) — our Dow page; the Overview body/inline links do not name Ouyang Thermal this time (inline: Farnell, Ellsworth, NEDC, Krayden, Dow). Citation tally for Q4: cited 2026-11-30 (inline + first source), absent 2026-12-07, cited 2026-12-14 (source list) — 2 of last 3 snapshots; still not "stable" until it repeats consecutively, but no longer a one-off.
- **Dow page organic #1 for the fourth consecutive snapshot** (2026-11-23, 11-30, 12-07, 12-14).
- Q1/Q2/Q3: Ouyang Thermal still NOT mentioned or cited, not in organic top 10 visible. Q1 top 5 turned over again (Weetect, East Carbon, Marian blog, Matrix Technology, Stockwell — sixth different set in six snapshots). Q2: Kitagawa/JARO/T-Global hold top 3, NEDC #4, Wakefield #5 (Sheen out of top 5). Q3 stable character (Tocco, Polymer Science, Saint-Gobain, LinkedIn, JBC).

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-12-14 | Google AI Overviews | Best thermal gap pad manufacturer | No | Henkel/Bergquist, Laird, Parker Chomerics, Fujipoly, 3M, Saint-Gobain; Matrix Technology, Fortune Business Insights, Joiny, Ellsworth, Parker, Marian, Stockwell (11 sources) | Weetect; East Carbon; Marian blog; Matrix Technology; Stockwell |
| 2026-12-14 | Google AI Overviews | Silicone free thermal pad supplier | No | Kitagawa, Jaro, NEDC, Wakefield, Stanford Advanced Materials, Gallop Innotek, Amec Thermasol; Kitagawa, JARO, Sheen, NEDC, Wakefield (11 sources) | Kitagawa; JARO; T-Global; NEDC; Wakefield |
| 2026-12-14 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Boyd, Saint-Gobain, Polymer Science, Sika, H.B. Fuller, Elkem, Dow, Henkel, JBC; Tocco, Polymer Science, Saint-Gobain, Elkem, Sika (10 sources) | Tocco; Polymer Science; Saint-Gobain; LinkedIn; JBC |
| 2026-12-14 | Google AI Overviews | Alternative to Dow 5121C thermal pad | **YES — source list** (not inline) | DOWSIL TC-5121C LV, TC-4025, TC-4525, Bergquist Gap Pad VO / Hi-Flow 650P; Farnell, NEDC, Gallop, Octopart, Ellsworth, Krayden, Dow + **our Dow page (GitHub-labeled card)** (10 sources) | **ouyangthermal.github.io (#1, fourth consecutive)**; Ellsworth UK; Biesterfeld; NEDC; Tom's Hardware forums |

### Reads (hypotheses, not facts)

1. Q4 citation is intermittent but recurring (2 of 3 snapshots) and tracks the organic #1 position; the cited asset is the methodology page, not a product claim. Rank protection stands: no URL/title overhaul on the Dow page.
2. Q1 remains ownerless (six different top-5 sets); this week's pad money-page die-cut expansion targets the Tier B "custom die cut thermal pads China" intent (keyword-map 79, Expand existing) rather than the unstable "best manufacturer" head term.
3. Indexation remains the first gate (GSC blocked, twelfth week).

## Retest 2026-12-21 — Google AI Overviews (4 questions, no login) — Dow citation consecutive; organic #1 → #2

- Live-browser run 2026-12-21 14:55–15:01 CST, plain google.com English queries (hl=en, gl=us, signed-out; footer location Colorado Springs, CO). AI Overview rendered for all four; each fully expanded and source list opened before recording. One Google "unusual traffic" check on Q1 cleared via reCAPTCHA; no sign-in, no settings changed. Single snapshot, not a ranking.
- **Q4 citation CONSECUTIVE (inline-label level):** the Overview's closing note ("datasheet values alone do not guarantee drop-in equivalence — test candidates under your exact clamping pressure, bond-line thickness, and thermal cycling conditions") carries an inline source label "GitHub", and the 17-source list includes "Dow 5121C Alternative Evaluation and Benchmark Process" (GitHub-labeled, dated May 28, 2026) — our Dow page. The brand name "Ouyang Thermal" itself does not appear in the Overview body. Citation tally for Q4: cited 2026-11-30 (inline + first source), absent 2026-12-07, cited 2026-12-14 (source list), cited 2026-12-21 (inline label + source list) — 3 of last 4 snapshots, now two consecutive.
- **Dow page organic #2 this snapshot** (gallop innotek #1), after four consecutive #1 snapshots (2026-11-23, 11-30, 12-07, 12-14). One snapshot at #2 is not a trend; rank protection stands (no URL/title overhaul), watch next snapshot.
- Q1/Q2/Q3: Ouyang Thermal still NOT mentioned or cited. Q1 top 5 turned over again (Weetect, Marian, Matrix Technology, Jiuju, Krayden — seventh different set in seven snapshots). Q2: Kitagawa/JARO/T-Global hold top 3, Sheen #4, NEDC #5. Q3: Sika now organic #1 (was Tocco), then Tocco, Polymer Science, Saint-Gobain, JBC.

| Date | Engine | Question | Ouyang cited in AI Overview? | AI Overview brands/sources | Top 5 organic |
|---|---|---|---|---|---|
| 2026-12-21 | Google AI Overviews | Best thermal gap pad manufacturer | No | Henkel/Bergquist, Laird/DuPont, Parker Chomerics, Fujipoly, Gelid, Thermal Grizzly, T-Global, Honeywell; NEDC, Parker, Matrix, Jiuju, Krayden, Marian (10 sources) | Weetect; Marian; Matrix Technology; Jiuju; Krayden |
| 2026-12-21 | Google AI Overviews | Silicone free thermal pad supplier | No | Kitagawa, JARO, T-Global, NEDC, Wakefield, Sheen, Stanford Advanced Materials, Amec Thermasol; Wakefield, JARO, Kitagawa, NEDC, T-Global, Sheen (11 sources) | Kitagawa; JARO; T-Global; Sheen; NEDC |
| 2026-12-21 | Google AI Overviews | Thermal interface material supplier for EV battery | No | Sika, Boyd, Polymer Science, Saint-Gobain, Elkem, LG Chem, H.B. Fuller, 3M, Dow, Henkel, Shin-Etsu, JBC; Sika, JBC, Polymer Science, ACS Material, Saint-Gobain (11 sources) | Sika; Tocco Earth; Polymer Science; Saint-Gobain; JBC |
| 2026-12-21 | Google AI Overviews | Alternative to Dow 5121C thermal pad | **YES — inline label + source list** (brand name not in body) | Dow/DOWSIL, Laird, Shin-Etsu, Bergquist, Parker Chomerics, T-Global, Honeywell; ConRo, Gluespec, Krayden, Gallop, Laird, Dow, Mouser, NEDC + **our Dow page (GitHub-labeled)** (17 sources) | Gallop Innotek; **ouyangthermal.github.io (#2)**; Reddit; Amazon; Tom's Hardware |

### Reads (hypotheses, not facts)

1. Q4 citation is now recurring and consecutive (3 of 4, last two in a row) even as organic slipped #1 → #2 in the same snapshot — citation and organic position do not move in lockstep at this scale. The cited sentence is again the qualification-methodology framing, not a product claim.
2. The Overview displays our page as "GitHub", not "Ouyang Thermal" — citation value accrues to the page, brand-name visibility does not. Nothing to change on the page from this alone; do not chase the label.
3. Q3 (EV battery) remains distributor/manufacturer-hub territory; this week's /battery-pack/ hub upgrade + cooling-plate worked example target the supplier-intent side of that query honestly (no product figures claimed). Indexation remains the first gate (GSC blocked, thirteenth week).

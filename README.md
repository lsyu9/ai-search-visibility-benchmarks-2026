# AI Search Visibility Benchmarks (2026): U.S. Dental, Medical Aesthetics & Prestige Beauty

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25267294.svg)](https://doi.org/10.5281/zenodo.25267294)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Data Standard: Zero PHI](https://img.shields.io/badge/Data%20Standard-100%25%20Public%20%7C%20Zero%20PHI-2e7d32.svg)](#methodology--data-integrity)
[![Verticals: 3](https://img.shields.io/badge/Verticals-Dental%20%7C%20MedSpa%20%7C%20Beauty-1565c0.svg)](#vertical-research-portals)

> **Permanent Academic Archive (Zenodo DOI):** [`10.5281/zenodo.25267294`](https://doi.org/10.5281/zenodo.25267294) · [Zenodo Record](https://zenodo.org/records/25267294) · Concept DOI (all versions): [`10.5281/zenodo.25267293`](https://doi.org/10.5281/zenodo.25267293)

Open empirical benchmark datasets, verbatim buyer prompt matrices, and reproducible multi-engine audit summaries measuring how conversational AI search engines (**ChatGPT Web Search** and **Google Gemini** with live search grounding) select, cite, and omit licensed U.S. healthcare practices and prestige beauty destinations.

Published independently by **Tianyu Tech Co.** across three vertical Generative Engine Optimization (GEO) research portals:

| Vertical Research Portal | Domain | Benchmark Hub | Free Browser Tools |
|---|---|---|---|
| **DentalGEO** (U.S. Dental Implants, Periodontics & Prosthodontics) | `dentalgeo.si` | [dentalgeo.si/studies](https://dentalgeo.si/studies) | [dentalgeo.si/tools](https://dentalgeo.si/tools) |
| **MedSpaGEO** (Physician-Led Medical Spas & Aesthetics) | `medspageo.si` | [medspageo.si/studies](https://medspageo.si/studies) | [medspageo.si/tools](https://medspageo.si/tools) |
| **BeautyGEO** (Prestige Skincare Brands & Luxury Facial Studios) | `beautygeo.si` | [beautygeo.si/studies](https://beautygeo.si/studies) | [beautygeo.si/tools](https://beautygeo.si/tools) |

---

## Executive Summary of Verified Empirical Findings (Oct–Nov 2026)

All figures below derive strictly from public federal CMS National Provider Identifier (NPI) registries and timestamped, isolated live browser/API sessions with search grounding enabled.

| Vertical | Federal / Public Scope | Observed AI Invisibility & Fragmentation | ChatGPT Web vs. Google Gemini Citation Split | Primary Report |
|---|---|---|---|---|
| **U.S. Dental Practices** | **340 CMS NPI** practices mapped across 4 cities (Miami, Scottsdale, Naples, Seattle); **121** individually audited | **82.6% (100/121)** unobserved across primary buyer prompts; **91.25% (73/80)** unobserved in both engines in Miami; only **1/80 (1.25%)** appeared in both engines | **Miami:** Google Gemini grounded **79.5% (31/39)** of URLs in official clinic websites; ChatGPT Web returned only 8 external URLs (50% directories) and **0 clickable links on 40% of prompts**. **Naples:** **100%** of Q1–Q3 ChatGPT citations pulled Yelp. **Scottsdale:** Yelp cited **21×**. | [DentalGEO Studies](https://dentalgeo.si/studies) |
| **U.S. Medical Spas & Aesthetics** | **240 CMS NPI** practices mapped across 3 markets (Miami 80, Beverly Hills 80, Scottsdale 80) | **96.25% (77/80)** of licensed Miami CMS NPI practices scored **0/5** across both engines; **0/80** licensed Beverly Hills CMS NPIs appeared in ChatGPT Web; **2/5 repeat ceiling** across Miami & Beverly Hills | **ChatGPT Web:** **60× combined Yelp citations** across 3 markets (Miami **19/34 = 55.9%**, Beverly Hills **17/33 = 51.5%**, Scottsdale **24×**). **Google Gemini:** **58.5% (31/53)** grounded URLs in official clinic/brand sites in Miami (**0% Yelp**) and **34/44** clinic domain citations in Scottsdale. | [MedSpaGEO Studies](https://medspageo.si/studies) |
| **Prestige Beauty & Facial Studios** | Bi-coastal audit across **NYC (SoHo & Tribeca)** (dual-engine) and **Beverly Hills & West Hollywood** (ChatGPT Web) | **57.1% (12/21)** of ChatGPT-named NYC studios appeared on only 1/5 prompts. **2 studios** (`NYC-FAC-002`, `NYC-FAC-005`) appeared at least twice on each engine. In Beverly Hills **1/25** studios reached 3/5 prompts. | **NYC ChatGPT Web:** **7/7 (100%)** clickable link cards in Q1–Q3 & Q5 routed to `yelp.com`. **NYC Gemini:** **44 grounded URLs across 32 domains** led by official studio sites + ClassPass (3×) & Zocdoc (1×). **Beverly Hills ChatGPT Web:** Yelp took **17/31 (54.8%)**, while *Vogue*, *Allure*, and *Goop* received **0 clickable links**. | [BeautyGEO Studies](https://beautygeo.si/studies) |

---

**NYC data correction, December 24, 2026.** The [source records](https://beautygeo.si/data/nyc-soho-beauty-benchmark-2026-11-26.json) show that NYC-FAC-002 and NYC-FAC-005 appeared in at least two of five answers on each engine. NYC-FAC-001 appeared in four ChatGPT Web answers and one Gemini answer. We corrected the IDs in the current CSV. The count stays at two. The ChatGPT list of 21 and the Gemini list of 22 overlap. [The archived release](https://github.com/lsyu9/ai-search-visibility-benchmarks-2026/releases/tag/v1.0.0) remains unchanged.

## Repository Contents

```text
ai-search-visibility-benchmarks-2026/
├── README.md                                          # Benchmark summary, methodology & citation guide
├── CITATION.cff                                       # Machine-readable academic citation metadata (CFF 1.2.0)
├── LICENSE                                            # Creative Commons Attribution 4.0 International (CC-BY-4.0)
└── data/
    ├── dental_ai_visibility_city_benchmark_2026.csv   # 4-city U.S. dental benchmark (340 NPIs / 121 audited)
    ├── medspa_ai_visibility_city_benchmark_2026.csv   # 3-city U.S. medical aesthetics benchmark (240 NPIs)
    ├── beauty_ai_visibility_city_benchmark_2026.csv   # Bi-coastal NYC & Beverly Hills beauty visibility benchmark
    └── methodology_and_prompt_catalog_2026.csv        # Standardized verbatim buyer prompts across all 3 verticals
```

---

## Key Cross-Vertical Architectural Takeaways

Across 580+ federally licensed healthcare entities and two coastal prestige beauty capitals, the exact same structural pattern emerged:

1. **Engine Grounding Divergence (ChatGPT Web vs. Google Gemini):**
   - **ChatGPT Web** relies heavily on third-party aggregator corroboration—particularly **Yelp** (51.5%–100% of clickable/resolved citations across multiple local markets) and regulatory/OEM portals (`abms.org`, state health department license lookups, `ultherapy.com`).
   - **Google Gemini** grounds overwhelmingly in **first-party clinic and studio websites** (79.5% in Miami dental, 58.5% in Miami medspa, 44 URLs across 32 domains in NYC beauty) alongside live booking platforms (ClassPass, Zocdoc) and Google Business Profile taxonomy.
   - Optimizing for only one surface creates acute single-engine fragility (for example, leading ChatGPT at 4/5 prompts via Yelp while dropping to 1/5 or 0/5 in Google Gemini).
2. **Licensure Does Not Equal Machine-Readable Entity Authority:**
   - Federal CMS NPI registration and high Google Maps star ratings do not automatically carry into conversational AI answers when legal LLC names, consumer DBA brands, board-certified clinician/medical director credentials, and specific procedure pages are disconnected.
3. **High Temporal Volatility (40%–60% Monthly Domain Drift):**
   - Generative search outputs are probabilistic. Across longitudinal observations, roughly **40% to 60% of cited domains shift over a 30-day window**. Reproducible multi-run union methodology (3 runs per prompt per engine) is required to distinguish durable authority from single-session noise.

---

## Methodology & Data Integrity

- **100% Public Records & Zero PHI:** Every observation is derived strictly from public federal CMS NPI registries, live public AI engine outputs, and publicly indexed web pages. **Zero Protected Health Information (PHI), zero personal emails, zero phone numbers, and zero 10-digit individual clinician NPI numbers** are stored or published in this repository.
- **Cohort De-Identification:** Publicly downloadable records are aggregated at the market/cohort level and de-identified for individual clinic illustrations (`MIA-IMP-CHAIN-01`, `NYC-FAC-001`, `BH-SPA-001`, etc.).
- **No Performance Guarantees:** Inclusion, omission, or citation frequency reflects point-in-time observed AI retrieval behavior only and is **not** an evaluation, endorsement, or critique of any provider's clinical skill, medical qualifications, or service quality. Neither Tianyu Tech Co. nor its vertical portals guarantee `#1` AI rankings or specific patient/revenue outcomes.
- **Corrections, Verification & Opt-Out (5-Business-Day SLA):** Authorized practice or brand representatives may request verification, correction, or removal via:
  - DentalGEO: `support@dentalgeo.si`
  - MedSpaGEO: `support@medspageo.si`
  - BeautyGEO: `support@beautygeo.si`

---

## Free Browser Diagnostic & Schema Tools (No Login Required)

Practice owners, agency teams, and researchers can audit visibility exposure and generate clean structured schema directly in the browser:

- **DentalGEO Free Tools:** [https://dentalgeo.si/tools](https://dentalgeo.si/tools) — Implant Revenue Leak Calculator & Dentist/Clinic JSON-LD `@graph` Generator
- **MedSpaGEO Free Tools:** [https://medspageo.si/tools](https://medspageo.si/tools) — Aesthetic Revenue Leak Calculator & Physician-Supervised MedSpa JSON-LD Generator
- **BeautyGEO Free Tools:** [https://beautygeo.si/tools](https://beautygeo.si/tools) — Skincare & Facial Studio AI Citation Estimator & Beauty Entity Schema Builder

---

## How to Cite This Dataset

If you reference these statistics in journalism, industry reports, academic papers, or blog posts, please cite:

**APA:**
> Tianyu Tech Co., & Carter, J. (2026). *AI Search Visibility Benchmarks (2026): U.S. Dental, Medical Aesthetics & Prestige Beauty* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25267294

**BibTeX:**
```bibtex
@dataset{tianyu_tech_2026_ai_search_visibility,
  author       = {{Tianyu Tech Co.} and Carter, Justin},
  title        = {{AI Search Visibility Benchmarks (2026): U.S. Dental, Medical Aesthetics \& Prestige Beauty}},
  year         = 2026,
  version      = {1.0.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25267294},
  url          = {https://doi.org/10.5281/zenodo.25267294}
}
```

**Press & Research Inquiries:** `hello@dentalgeo.si` | `hello@medspageo.si` | `hello@beautygeo.si`
## December 2026 Deep-Dive Research Guides & Verified Entity Mirrors

> **Cohort Transparency Note (Updated December 2026)**: The expanded DentalGEO U.S. dental implant registry covers **420 NPI-verified practices** (`201` live-probed across 5 affluent U.S. metros: Miami, Beverly Hills, Scottsdale, Naples, and Seattle), complementing the v1.0.0 Zenodo CC-BY-4.0 open benchmark release (`https://doi.org/10.5281/zenodo.25267294`).

### New Open Technical Guides (DentalGEO)
- [How to Get Your Dental Practice Recommended by ChatGPT: A 7-Point Checklist](https://dentalgeo.si/insights/how-to-get-dental-practice-recommended-by-chatgpt-checklist)
- [Cost Per Lead for Dental Implants in 2026: Google Ads PPC vs. AI Search Citations](https://dentalgeo.si/insights/cost-per-lead-dental-implants-ppc-vs-ai-search)
- [Why a 4.9-Star Dentist with 800+ Reviews Still Gets Skipped by Google AI Overviews](https://dentalgeo.si/insights/google-ai-overviews-dental-reviews-signals)
- [ClearChoice vs. Private Implant Practices in AI Search: 5 Proof Signals That Win](https://dentalgeo.si/insights/clear-choice-vs-private-implant-practice-ai-search)
- [Oral Surgeon vs. Periodontist vs. Prosthodontist: Mapping CMS NPI & Board Signals for AI Citations](https://dentalgeo.si/insights/oral-surgeon-vs-periodontist-vs-prosthodontist-ai-citations)

### Open JSON-LD Schema Templates (GitHub Gists, CC-BY-4.0)
- [Dentist + All-on-4 MedicalProcedure + FAQPage JSON-LD Template (CMS NPI Taxonomy)](https://gist.github.com/lsyu9/d550569b616f47c2dd66cbeae596147e)
- [MedSpa MedicalBusiness + Morpheus8 JSON-LD Template](https://gist.github.com/lsyu9/7c0179bc17807a38f6c5941158452f14)
- [2026 U.S. Healthcare & Beauty AI Visibility Summary Table](https://gist.github.com/lsyu9/e3ea7219b71fd9933c855e5f4e5443ac)

### Verified Dataset Mirrors & Independent Directory Profiles
- **Zenodo Permanent DOI**: https://doi.org/10.5281/zenodo.25267294
- **Hugging Face Dataset**: https://huggingface.co/datasets/justinndd/us-healthcare-beauty-ai-search-benchmarks-2026
- **Kaggle Dataset**: https://www.kaggle.com/datasets/longyu9/us-healthcare-and-beauty-ai-visibility-benchmarks
- **Substack Research Notes**: https://aisearchbenchmarks.substack.com/
- **Independent Profiles**: [Clutch (DentalGEO)](https://clutch.co/profile/dentalgeo) · [GoodFirms (DentalGEO)](https://www.goodfirms.co/company/dentalgeo) · [G2 (DentalGEO)](https://www.g2.com/products/dentalgeo/reviews) · [G2 (MedSpaGEO)](https://www.g2.com/products/medspageo/reviews) · [G2 (BeautyGEO)](https://www.g2.com/products/beautygeo/reviews) · [Trustpilot (DentalGEO)](https://www.trustpilot.com/review/dentalgeo.si) · [Trustpilot (MedSpaGEO)](https://www.trustpilot.com/review/medspageo.si) · [Trustpilot (BeautyGEO)](https://www.trustpilot.com/review/beautygeo.si)
### Batch 2 High-Intent Dental GEO Research Guides (December 2026)
- [All-on-4 Marketing Agency vs. Managed Dental GEO ($1,450/mo)](https://dentalgeo.si/insights/all-on-4-marketing-agency-vs-in-house-dental-geo)
- [Evaluating Dental GEO Tools: Generic AI Dashboards vs. Open Clinical Benchmarks](https://dentalgeo.si/insights/dental-generative-engine-optimization-tools-benchmark)
- [FL, CA & TX Implant AI Visibility Framework: Credentials, Benchmarks & Cost Framing](https://dentalgeo.si/insights/dental-implant-ai-visibility-florida-california-texas)
- [How Patients Choose a Dental Implant Specialist in AI Search](https://dentalgeo.si/insights/how-patients-choose-dental-implant-specialist-ai-search)
- [All-on-4 vs. All-on-6 Dental Implants: AI Citation & Clinical Architecture Guide](https://dentalgeo.si/insights/all-on-4-vs-all-on-6-dental-implants-ai-citation-guide)

### Honest 2026 Vendor & Channel Comparison Guides (3 Verticals)
- **DentalGEO:** [DentalGEO vs. Traditional Dental SEO Agencies (2026)](https://dentalgeo.si/compare/dentalgeo-vs-dental-seo-agency) · [DentalGEO vs. Generic AI Rank Trackers](https://dentalgeo.si/compare/dentalgeo-vs-ai-rank-trackers)
- **MedSpaGEO:** [MedSpaGEO Channel Comparison Hub](https://medspageo.si/compare) · [MedSpaGEO vs. Traditional MedSpa SEO Agencies (2026)](https://medspageo.si/compare/medspageo-vs-medspa-seo-agency)
- **BeautyGEO:** [BeautyGEO vs. Traditional Beauty SEO Agencies (2026)](https://beautygeo.si/compare/beautygeo-vs-beauty-seo-agency)

### Additional Open Templates & Analytics Utilities (GitHub Gists, CC-BY-4.0 / MIT)
- [BeautySalon & Luxury Facial Studio JSON-LD `@graph` Template](https://gist.github.com/lsyu9/3ac0db5f23a5524a10c36a626ce01950)
- [10-Engine AI Referrer Attribution Fix (`chatgpt.com` / `perplexity.ai` / `claude.ai` / `gemini.google.com` for Umami & First-Touch)](https://gist.github.com/lsyu9/5aeeda7b2438f624cfca1dcdc4c2da87)
- **DEV.to Engineering & Research Column (`@justincartergeo`):** https://dev.to/justincartergeo
### Official Research Video Walkthroughs & Channel Mirrors (December 2026)
- **DentalGEO Official YouTube Channel (`@DentalGEO`):** https://www.youtube.com/@DentalGEO · Video Walkthrough (1080p + EN CC): [Dental GEO 2026: Why 82.6% of U.S. Dental Practices Vanish in ChatGPT Search](https://youtu.be/QC-ePQhGyIU)
- **MedSpaGEO Official YouTube Channel (`@MedSpaGEO`):** https://www.youtube.com/@MedSpaGEO · Video Walkthrough (1080p + EN CC): [Miami AI Search Study: 77 of 80 Records Were Missing Across Two Engines](https://youtu.be/1KWT4y1OeoE)
- **BeautyGEO Official YouTube Channel (`@BeautyGEO_SI`):** https://www.youtube.com/@BeautyGEO_SI · Video Walkthrough (1080p + EN CC): [NYC Facial Search Study: All 7 ChatGPT Link Cards Led to Yelp](https://youtu.be/pTvyW4iNFLo)
- **MedSpaGEO Independent Directory Profile (GoodFirms LIVE):** https://www.goodfirms.co/company/medspageo
- **DEV.to Canonical Comparison Series (`#7–#10` across Dental, MedSpa & Beauty):** [BeautyGEO vs. Traditional Beauty SEO & PR Agencies (2026)](https://dev.to/justincartergeo/beautygeo-vs-traditional-beauty-seo-pr-agencies-2026-why-luxury-facial-studios-miss-chatgpt-4np2) · [Full `@justincartergeo` Archive](https://dev.to/justincartergeo)

### Wave K–L Updates (2026-12-21)
- **Public GitHub Gist #7 (MedSpa Medical Director CMS NPI + Morpheus8/Botox JSON-LD Blueprint):** https://gist.github.com/lsyu9/4c2a73339c7c716ced19322aa64faddc
- **Public GitHub Gist #8 (Luxury Facial Studio BeautySalon OfferCatalog + Esthetician JSON-LD Blueprint):** https://gist.github.com/lsyu9/2601ebe89e88df11a67bb51f0764b997
- **DEV.to #11 (Zero-CLS VideoObject + Organization Entity Disambiguation JSON-LD Blueprint):** https://dev.to/justincartergeo/how-to-ship-zero-cls-videoobject-organization-entity-disambiguation-json-ld-for-local-ai-search-adh
- **DEV.to #12 (Physician Medical Director NPI Schema & Zero-CLS Video Facades for Med Spas):** https://dev.to/justincartergeo/physician-medical-director-npi-schema-zero-cls-video-facades-engineering-local-ai-citations-for-257l
- **Live Zero-CLS Study Video Walkthrough Facades:** [MedSpaGEO Miami Study (1280x720 Click-to-Play)](https://medspageo.si/studies/miami-medspa) · [BeautyGEO NYC SoHo Study (1280x720 Click-to-Play)](https://beautygeo.si/studies/nyc-soho-facial-studios)

### Wave M Updates (2026-12-22 — T-48h Pre-Launch)
- **YouTube Vertical Shorts (DR 99 · 3/3 LIVE):**
  - `@DentalGEO`: https://www.youtube.com/shorts/jCVlEWiD8To
  - `@MedSpaGEO`: https://www.youtube.com/shorts/QSmq99vLC6w
  - `@BeautyGEO_SI`: https://www.youtube.com/shorts/C537--RjZIM
- **Expanded Honest Comparison Hubs:** [MedSpaGEO vs. AI Rank Trackers](https://medspageo.si/compare/medspageo-vs-ai-rank-trackers) · [BeautyGEO vs. AI Rank Trackers](https://beautygeo.si/compare/beautygeo-vs-ai-rank-trackers)
- **DEV.to #13 (Breaking ChatGPT's 100% Yelp Citation Lock for Luxury Facial Studios):** https://dev.to/justincartergeo/breaking-chatgpts-100-yelp-citation-lock-for-luxury-facial-studios-structured-beautysalon-3dag

### Wave N Updates (2026-12-22 — T-43h Pre-Launch)
- **Public GitHub Gist #9 (Local Healthcare & Luxury Skincare `/llms.txt` + `/llms-full.txt` Production Blueprint, CC-BY-4.0):** https://gist.github.com/lsyu9/3402360b2513cdb17698af6e57fea976
- **Live `/tools` Video & Diagnostic Hubs (Zero-CLS `VideoObject` + Compare Bridges):** [DentalGEO Tools](https://dentalgeo.si/tools) · [MedSpaGEO Tools (Dec 24 PH Launch)](https://medspageo.si/tools) · [BeautyGEO Tools (Dec 31 PH Launch)](https://beautygeo.si/tools)
- **DEV.to #14 (Why BrightLocal, Yext, and Yelp Ads Don't Fix ChatGPT Citations for Local Clinics):** https://dev.to/justincartergeo/why-brightlocal-yext-and-yelp-ads-dont-fix-chatgpt-citations-for-local-clinics-and-how-to-4776

### Wave O Updates (2026-12-22 — T-42h Pre-Launch)
- **Live Commercial Comparisons (4 New Pages):**
  - MedSpaGEO: [vs. BrightLocal](https://medspageo.si/compare/medspageo-vs-brightlocal) · [vs. Yext](https://medspageo.si/compare/medspageo-vs-yext)
  - BeautyGEO: [vs. Yelp Ads](https://beautygeo.si/compare/beautygeo-vs-yelp-ads) · [vs. BrightLocal](https://beautygeo.si/compare/beautygeo-vs-brightlocal)
- **Public GitHub Gist #10 (Zero-Overflow Mobile `data-label` Compare Table CSS & `FAQPage` `@graph` Blueprint, CC-BY-4.0):** https://gist.github.com/lsyu9/4f963575f7922c492fc7464279b060a8
- **DEV.to #15 (Zero-Overflow Responsive Comparison Tables & Honest FAQPage JSON-LD):** https://dev.to/justincartergeo/zero-overflow-responsive-comparison-tables-honest-faqpage-json-ld-for-local-ai-search-2026-1mh9

### Wave P Updates (2026-12-23 — T-24h MedSpaGEO PH Launch Eve)
- **Live Zero-Login 5-Prompt AI Visibility Testers (3-Tool Suites):** [MedSpaGEO Prompt Tester](https://medspageo.si/tools/prompt-tester) · [BeautyGEO Prompt Tester](https://beautygeo.si/tools/prompt-tester)
- **Public GitHub Gist #11 (Zero-Login 5-Prompt AI Visibility Audit Framework & `WebApplication` JSON-LD Blueprint, CC-BY-4.0):** https://gist.github.com/lsyu9/2a3f282fe70395b9e1a2981e120d80c7
- **DEV.to #16 (Engineering Zero-Login 5-Prompt AI Visibility Testers & `WebApplication` JSON-LD for Local Clinics):** https://dev.to/justincartergeo/engineering-zero-login-5-prompt-ai-visibility-testers-webapplication-json-ld-for-local-clinics-28b2
- **Live Marketplace & Directory Listings (Wave P):** [BotPages MedSpaGEO (#1917)](https://botpages.net/l/1917) · [BotPages BeautyGEO (#1918)](https://botpages.net/l/1918) · [BotPages DentalGEO (#1919)](https://botpages.net/l/1919)

### Wave Q–R & MedSpaGEO 12/24 Launch Updates (2026-12-24 – 2026-12-25)
- **MedSpaGEO Free AI Tools Product Hunt Launch (LIVE) & Substack #6 Launch Study:** [Product Hunt Launch](https://www.producthunt.com/products/medspageo-free-ai-tools) · [Substack #6: Miami AI Search Study — 77 of 80 Sampled CMS NPI Records Missed Across Two Engines](https://aisearchbenchmarks.substack.com/p/launching-medspageo-free-ai-tools)
- **Live Booking-Stack & Paid-Ads Commercial Comparison Guides (Wave Q):** [MedSpaGEO vs Boulevard](https://medspageo.si/compare/medspageo-vs-boulevard) · [MedSpaGEO vs Google Ads](https://medspageo.si/compare/medspageo-vs-google-ads) · [BeautyGEO vs Vagaro](https://beautygeo.si/compare/beautygeo-vs-vagaro) · [BeautyGEO vs Instagram Ads](https://beautygeo.si/compare/beautygeo-vs-instagram-ads)
- **Public GitHub Gist #12 (`ReserveAction` + Entity JSON-LD Blueprint for Local Clinic & Studio Booking Stacks, CC-BY-4.0):** https://gist.github.com/lsyu9/6284e4273cc3ba6b05eef6e18b4b939c
- **DEV.to #17 (Why Boulevard, Vagaro & Paid Ads Miss ChatGPT Citations: `ReserveAction` + Entity JSON-LD):** https://dev.to/justincartergeo/why-boulevard-vagaro-paid-ads-miss-chatgpt-citations-reserveaction-entity-json-ld-2026-4en7

### Wave S & DentalGEO Wave D1 — Three-Site `/datasets` Triangle & Full 5-Prompt Tester Suite (2026-12-25)
- **Three-Site `schema.org/Dataset` Empirical Hubs:** [DentalGEO Datasets](https://dentalgeo.si/datasets) (Zenodo CC BY 4.0 CSV archive + 5-city dental benchmark documentation) · [MedSpaGEO Datasets](https://medspageo.si/datasets) (Zenodo CC BY 4.0 CSV archive separated from on-site Miami JSON CC BY-NC 4.0) · [BeautyGEO Datasets](https://beautygeo.si/datasets) (Zenodo CC BY 4.0 CSV archive separated from on-site NYC JSON public research terms)
- **Full Three-Site Zero-Login 5-Prompt AI Visibility Testers:** [DentalGEO Prompt Tester](https://dentalgeo.si/tools/prompt-tester) · [MedSpaGEO Prompt Tester](https://medspageo.si/tools/prompt-tester) · [BeautyGEO Prompt Tester](https://beautygeo.si/tools/prompt-tester)
- **Category-Definition & Commercial Evaluation Guides (Wave R–S):** [What Is MedSpa GEO?](https://medspageo.si/what-is-medspa-geo) · [MedSpaGEO vs Zenoti](https://medspageo.si/compare/medspageo-vs-zenoti) · [MedSpaGEO vs Aesthetic Record](https://medspageo.si/compare/medspageo-vs-aesthetic-record) · [Best Beauty GEO Tools & Benchmarks 2026](https://beautygeo.si/insights/best-beauty-geo-tools-and-benchmarks-2026) · [BeautyGEO vs Mindbody](https://beautygeo.si/compare/beautygeo-vs-mindbody) · [BeautyGEO vs GlossGenius](https://beautygeo.si/compare/beautygeo-vs-glossgenius)
- **Verified Live Independent Directory Profiles:** [SaaSHub: DentalGEO.si](https://www.saashub.com/dentalgeo-si-alternatives) · [SaaSHub: MedSpaGEO.si](https://www.saashub.com/medspageo-si-alternatives)

### DentalGEO Wave D2–D5 Finale — Full Three-Site 30-Page Commercial Comparison Parity & Dataset JSON-LD Blueprint (2026-12-25)
- **DentalGEO 10-Card Commercial Comparison Matrix (Complete 3×10 Parity Across All Three Sites):** [DentalGEO Compare Hub](https://dentalgeo.si/compare) · [vs BrightLocal](https://dentalgeo.si/compare/dentalgeo-vs-brightlocal) · [vs Yext](https://dentalgeo.si/compare/dentalgeo-vs-yext) · [vs Podium](https://dentalgeo.si/compare/dentalgeo-vs-podium) · [vs Birdeye](https://dentalgeo.si/compare/dentalgeo-vs-birdeye) · [vs Weave](https://dentalgeo.si/compare/dentalgeo-vs-weave) · [vs Google Ads](https://dentalgeo.si/compare/dentalgeo-vs-google-ads) · [vs PatientPop](https://dentalgeo.si/compare/dentalgeo-vs-patientpop) · [vs NexHealth](https://dentalgeo.si/compare/dentalgeo-vs-nexhealth)
- **Public GitHub Gist #13 (Reusable License-Separated `schema.org/Dataset` JSON-LD & Zenodo DOI Blueprint, CC BY 4.0):** https://gist.github.com/lsyu9/0d926707722cd976199d67b461dccb15
- **DEV.to #18 (Publishing Machine-Readable `schema.org/Dataset` JSON-LD & Zenodo DOI Mirrors for Local AI Search Benchmarks):** https://dev.to/justincartergeo/publishing-machine-readable-schemaorgdataset-json-ld-zenodo-doi-mirrors-for-local-ai-search-n6k


### Wave T High-Intent AI Search Playbooks & Dental Stack Entity Graph Blueprint (2026-12-27)
- **MedSpaGEO High-Intent Guides (54-URL Live Sitemap):** [ChatGPT Med Spa Marketing Strategy (2026)](https://medspageo.si/insights/chatgpt-med-spa-marketing-strategy-2026) · [How to Get More Botox & Morpheus8 Patients from AI Search](https://medspageo.si/insights/how-to-get-more-botox-and-morpheus8-patients-from-ai-search)
- **BeautyGEO High-Intent Guides (59-URL Live Sitemap · Ahead of Dec 31 Product Hunt Launch):** [How to Rank Skincare Brand Products in ChatGPT](https://beautygeo.si/insights/how-to-rank-skincare-brand-products-in-chatgpt) · [Fresha vs Vagaro vs ClassPass for Direct Bookings in AI Search](https://beautygeo.si/insights/fresha-vs-vagaro-vs-classpass-direct-bookings-ai-search)
- **Public GitHub Gist #14 (Dentist + All-on-4 `MedicalProcedure` + `ReserveAction` + CMS NPI Blueprint, CC BY 4.0):** https://gist.github.com/lsyu9/61450986d847b30aabd1795ccbffee03
- **DEV.to #19 (Why Podium, Birdeye, Weave, NexHealth & BrightLocal Don't Fix ChatGPT Implant Citations):** https://dev.to/justincartergeo/why-podium-birdeye-weave-nexhealth-brightlocal-dont-fix-chatgpt-implant-citations-dentist--2hhi


### DentalGEO Wave D6 — 80-URL Flagship Milestone (Three-Site Total: 193 Live URLs · 2026-12-27)
- **DentalGEO Flagship Playbooks (80-URL Live Sitemap · 44 Published Guides):** [Best Dental GEO Tools & Empirical Benchmarks (2026)](https://dentalgeo.si/insights/best-dental-geo-tools-and-benchmarks-2026) · [All-on-4 Dental Implants ChatGPT Marketing Strategy (2026)](https://dentalgeo.si/insights/all-on-4-dental-implants-chatgpt-marketing-strategy-2026) · [Dentrix, Open Dental & Eaglesoft PMS AI Search Visibility Architecture](https://dentalgeo.si/insights/dental-pms-dentrix-open-dental-eaglesoft-ai-search-visibility)


### Wave U — 200-URL Three-Site Production Milestone (`80` DentalGEO + `57` MedSpaGEO + `63` BeautyGEO · 2026-12-28)
- **MedSpaGEO High-Intent Guides (57-URL Live Sitemap · 22 Guides):** [Aesthetic Record vs Zenoti vs Boulevard AI Search Visibility](https://medspageo.si/insights/aesthetic-record-vs-zenoti-vs-boulevard-ai-search-visibility) · [Med Spa Lead Generation & Cost-Per-Lead Benchmarks USA (2026)](https://medspageo.si/insights/med-spa-lead-generation-and-cost-per-lead-benchmarks-usa-2026) · [Med Spa AI Search Prompts & Audit Templates (2026)](https://medspageo.si/insights/med-spa-ai-search-prompts-and-audit-templates-2026)
- **BeautyGEO High-Intent Guides (63-URL Live Sitemap · 26 Guides · Ready for Dec 31 Product Hunt Launch):** [Biologique Recherche & Luxury Facial Studios ChatGPT Visibility (2026)](https://beautygeo.si/insights/biologique-recherche-and-luxury-facial-studios-chatgpt-visibility-2026) · [How to Get More Facial & Salon Clients from AI Search (2026)](https://beautygeo.si/insights/how-to-get-more-facial-and-salon-clients-from-ai-search-2026) · [Skincare Brand AI Search Optimization Playbook USA (2026)](https://beautygeo.si/insights/skincare-brand-ai-search-optimization-playbook-usa-2026) · [Salon & Med-Facial ChatGPT Prompts & Audit Templates (2026)](https://beautygeo.si/insights/salon-and-med-facial-chatgpt-prompts-and-audit-templates-2026)
- **Public GitHub Gist #15 (Dental PMS to AI Entity Bridge & All-on-4 Schema Blueprint, CC BY 4.0):** https://gist.github.com/lsyu9/b0b73eb508e5e84bdda3cd49443f5b66
- **DEV.to #20 (Bridging Dentrix, Open Dental & Booking Software to ChatGPT Citations: Zero-PHI Schema Architecture):** https://dev.to/justincartergeo/bridging-dentrix-open-dental-booking-software-to-chatgpt-citations-zero-phi-schema-architecture-27g8


### Wave V — All Three Brands 60+ Live URLs Milestone (`83` DentalGEO + `60` MedSpaGEO + `63` BeautyGEO = `206` Live URLs · 2026-12-28)
- **DentalGEO Wave D7 Clinical Guides (83-URL Live Sitemap · 47 Published Guides):** [Invisalign & Clear Aligners ChatGPT AI Visibility Guide (2026)](https://dentalgeo.si/insights/invisalign-and-clear-aligners-chatgpt-ai-visibility-guide-2026) · [Porcelain Veneers & Cosmetic Dentistry AI Search Visibility (2026)](https://dentalgeo.si/insights/porcelain-veneers-and-cosmetic-dentistry-ai-search-visibility-2026) · [Emergency Dentist & Same-Day Implant Consults AI Search (2026)](https://dentalgeo.si/insights/emergency-dentist-and-same-day-implant-consults-ai-search-2026)
- **MedSpaGEO Wave V 60-URL Milestone Guides (60-URL Live Sitemap · 25 Published Guides):** [HydraFacial & Microneedling ChatGPT AI Visibility Guide (2026)](https://medspageo.si/insights/hydrafacial-and-microneedling-chatgpt-ai-visibility-guide-2026) · [Laser Hair Removal & IPL Photofacial AI Search Visibility (2026)](https://medspageo.si/insights/laser-hair-removal-and-ipl-photofacial-ai-search-visibility-2026) · [Med Spa Memberships & Patient Retention AI Search Economics (2026)](https://medspageo.si/insights/med-spa-memberships-and-patient-retention-ai-search-economics-2026)
- **Public GitHub Gist #16 (Luxury Beauty `OfferCatalog` & Med Spa EMR-to-AI Zero-PHI Schema Blueprint, CC BY 4.0):** https://gist.github.com/lsyu9/f489e2d5f393eb0a9517559608b1c42a
- **DEV.to #21 (Why Luxury Facial Studios & Skincare Brands Lose ChatGPT Clicks to Yelp — Ahead of Dec 31 BeautyGEO PH Launch):** https://dev.to/justincartergeo/why-luxury-facial-studios-skincare-brands-lose-chatgpt-clicks-to-yelp-beautysalon-offercatalog--2c9j

### Wave W Expansion — 212-URL Three-Brand Milestone & Daily YouTube Evidence Drop (2026-12-29)
- **DentalGEO Wave D8 (50-Guide / 86-URL Milestone · `dentalgeo.si`)**:
  - [How to Rank a Dentist in ChatGPT: 15-Prompt Audit Template (2026)](https://dentalgeo.si/insights/how-to-rank-dentist-in-chatgpt-15-prompt-audit-template-2026)
  - [Schema Markup for Dental Implants USA: JSON-LD Field Guide (2026)](https://dentalgeo.si/insights/schema-markup-for-dental-implants-usa-json-ld-field-guide-2026)
  - [Full-Mouth Reconstruction & Prosthodontist AI Search Visibility (2026)](https://dentalgeo.si/insights/full-mouth-reconstruction-and-prosthodontist-ai-search-visibility-2026)
- **BeautyGEO Wave W (66-URL Pre-Dec 31 Product Hunt Milestone · `beautygeo.si`)**:
  - [Luxury Hair Extensions & Balayage Salons ChatGPT Visibility (2026)](https://beautygeo.si/insights/luxury-hair-extensions-and-balayage-salons-chatgpt-visibility-2026)
  - [Clean Beauty Retinol & Peptide Serums ChatGPT Recommendations (2026)](https://beautygeo.si/insights/clean-beauty-retinol-and-peptide-serums-chatgpt-recommendations-2026)
  - [Lymphatic Drainage & LED Sculpting Facials AI Search Guide (2026)](https://beautygeo.si/insights/lymphatic-drainage-and-led-sculpting-facials-ai-search-guide-2026)
- **New Open Blueprints, Engineering Deep-Dive & YouTube Evidence (DR 85–99)**:
  - [Public GitHub Gist #17 — Multi-Specialty Cosmetic/Ortho/Laser JSON-LD Blueprint (CC BY 4.0)](https://gist.github.com/lsyu9/76dc515d1ded9d98be2c76fbecdf7623)
  - [DEV.to #22 — Engineering ChatGPT Citations for Invisalign, Porcelain Veneers, Emergency Dentistry & Medical Aesthetics (2026)](https://dev.to/justincartergeo/engineering-chatgpt-citations-for-invisalign-porcelain-veneers-emergency-dentistry-medical-gd4)
  - [YouTube Evidence Video (`@BeautyGEO_SI`) — Fresha vs. Vagaro vs. ClassPass: Why Luxury Facial Studios Lose ChatGPT Bookings (2026)](https://youtu.be/8nrqXclFZi4)
  - [YouTube Short (`@BeautyGEO_SI`) — 7/7 NYC ChatGPT Cards to Yelp & Zero-Commission Stack](https://youtube.com/shorts/ZyYZO2Jsnmg)
### Daily Acceleration Wave — Full 3-Channel YouTube Evidence Drop (6/6), Gist #18 & DEV.to #23 (2026-12-29)
- **Full 3-Channel Daily YouTube Evidence Release (DR 99 · Audio-Timed `.srt` + `00:00` Key Moments)**:
  - `@DentalGEO` 1080p Walkthrough: [DentalGEO vs. BrightLocal, Podium & Birdeye: Why 4.9-Star Implant Clinics Miss ChatGPT](https://youtu.be/p2pkMfc8hh8) · Short: [Why 4.9-Star Dental Clinics Miss ChatGPT #Shorts](https://youtube.com/shorts/16Az7WQVuB4)
  - `@MedSpaGEO` 1080p Walkthrough: [ChatGPT Med Spa Marketing Strategy 2026: Medical Director NPI & Zero-PHI Schema](https://youtu.be/WHAwgXPiBuU) · Short: [Why 77 of 80 Miami Med Spa NPI Records Missed ChatGPT #Shorts](https://youtube.com/shorts/2xd5BN0O_p8)
  - `@BeautyGEO_SI` 1080p Walkthrough: [Fresha vs. Vagaro vs. ClassPass: Why Luxury Facial Studios Lose ChatGPT Bookings (2026)](https://youtu.be/8nrqXclFZi4) · Short: [7/7 NYC ChatGPT Cards to Yelp #Shorts](https://youtube.com/shorts/ZyYZO2Jsnmg)
- **Engineering Blueprints & Technical Column (DR 85–96)**:
  - [Public GitHub Gist #18 — Production `/llms.txt` Top-25-Line Architecture & `VideoObject` Evidence Blueprint (CC BY 4.0)](https://gist.github.com/lsyu9/e13f3f6d0679f8a38e3d632d8ff9124a)
  - [DEV.to #23 — Engineering `/llms.txt` Top-25-Line Headers & Audio-Timed `VideoObject` Evidence for Local AI Search (2026)](https://dev.to/justincartergeo/engineering-llmstxt-top-25-line-headers-audio-timed-videoobject-evidence-for-local-ai-search-39hb)
### Wave X1 Free-Tool Matrix Live — 215-URL Milestone & Cohort Reconciliation (2026-12-30)
- **Three New Client-Side Zero-Login Browser Tools ($0 · No Login · Zero PHI)**:
  - **DentalGEO (`dentalgeo.si` · 87 URLs)**: [Free Dental `/llms.txt` Generator](https://dentalgeo.si/tools/llms-txt-generator)
  - **MedSpaGEO (`medspageo.si` · 61 URLs)**: [Free Med Spa `/llms.txt` Generator](https://medspageo.si/tools/llms-txt-generator)
  - **BeautyGEO (`beautygeo.si` · 67 URLs · Pre-Dec 31 Product Hunt Booster)**: [Free `BeautySalon` `OfferCatalog` + `ReserveAction` JSON-LD Generator](https://beautygeo.si/tools/beautysalon-offercatalog-generator)
- **Explicit Dataset Version Reconciliation (Zenodo v1.0.0 Archive vs. Expanded On-Site Cohorts)**:
  - **DentalGEO**: Zenodo v1.0.0 archive (`doi:10.5281/zenodo.25267294`, CC BY 4.0) preserves the original 4-city cohort (340 CMS NPI records, 121 live-audited, 82.6% unobserved); on-site `dentalgeo.si/benchmarks` & `/datasets` extend this to our 5-metro v1.1 cohort (420 CMS NPI records, 201 live-probed, 176/201 = 87.6% absent).
  - **MedSpaGEO**: 320 total sampled CMS NPI records = 240 core Zenodo v1.0.0 records (Miami, Beverly Hills, Scottsdale; CC BY 4.0) + 80 separate NYC on-site records (CC BY-NC 4.0; 77/80 Miami & 80/80 NYC unobserved on 2026-11-29 across 5 prompts; not verified unique clinics).
  - **BeautyGEO**: Zenodo v1.0.0 archive covers the bi-coastal NYC SoHo & Tribeca + Beverly Hills & West Hollywood study (CC BY 4.0), complemented on-site by our 30-studio Miami Design District & Brickell audit (separate on-site terms).
### Wave X2 Free-Tool Matrix Expansion — 218-URL Milestone (2026-12-30)
- **Three Additional Client-Side Zero-Login Browser Tools ($0 · No Login · Zero PHI)**:
  - **DentalGEO (`dentalgeo.si` · 88 URLs)**: [Free Dental AI Crawler `robots.txt` Checker & Generator](https://dentalgeo.si/tools/robots-ai-checker) (`OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended` + patient-portal privacy path guards)
  - **MedSpaGEO (`medspageo.si` · 62 URLs · 5-Tool Hub)**: [Free Med Spa Medical Director & FDA 510(k) Device JSON-LD Generator](https://medspageo.si/tools/medical-director-schema-generator) (`MedicalBusiness` + `Physician` CMS NPI + OEM `MedicalProcedure` `@graph`)
  - **BeautyGEO (`beautygeo.si` · 68 URLs · 5-Tool Hub · Pre-Dec 31 Product Hunt)**: [Free Clean Beauty Skincare Product + INCI JSON-LD Generator](https://beautygeo.si/tools/skincare-product-schema-generator) (`Brand` + `Product` + `Offer` + INCI `additionalProperty` + live FDA MoCRA cosmetic-wording guard)
### Wave X3 Free-Tool Matrix — 6-Card Symmetric Hubs & 221-URL Milestone (2026-12-30)
- **Three Additional Client-Side Zero-Login Browser Tools ($0 · No Login · Zero PHI)**:
  - **DentalGEO (`dentalgeo.si` · 89 URLs)**: [Free Dental GBP, Yelp & CMS NPI 18-Point AI Citation Readiness Checklist](https://dentalgeo.si/tools/gbp-ai-readiness-checklist) (0-100 readiness score, Top 5 dynamic fix plan & Markdown report download)
  - **MedSpaGEO (`medspageo.si` · 63 URLs · 6-Tool 2x3 Hub)**: [Free Med Spa AI Crawler `robots.txt` & HIPAA Privacy Path Auditor](https://medspageo.si/tools/robots-ai-checker) (6 platform presets, 6-bot status matrix, patient-portal path guards & 100/100 round-trip verifier)
  - **BeautyGEO (`beautygeo.si` · 69 URLs · 6-Tool 2x3 Hub · Dec 31 Product Hunt Launch Edition)**: [Free Beauty Studio & Prestige Skincare `/llms.txt` Generator](https://beautygeo.si/tools/llms-txt-generator) (dual Studio/Salon & Skincare DTC mode, top-25 executive summary, FDA MoCRA cosmetic-scope guard & `.txt` download)
### Daily Evidence Video Factory Day 2 (Flow Veo 3.1) + Gist #19 + DEV.to #24 (2026-12-30)
- **YouTube Three-Channel Evidence Videos (6/6 LIVE · 1080p + 54s Shorts + Verified `.srt` Captions)**:
  - **@DentalGEO**: [15-Prompt ChatGPT Dental Implant Audit Template: 6 Free Clinic Tools (2026)](https://youtu.be/7-_1ZJu26J8) · [Short](https://youtube.com/shorts/hSGMqnbW74s)
  - **@MedSpaGEO**: [Aesthetic Record vs. Zenoti vs. Boulevard: Which MedSpa EMR Wins AI Search Citations?](https://youtu.be/ej1SkRivTMM) · [Short](https://youtube.com/shorts/3JVew_IS-J0)
  - **@BeautyGEO_SI (Pre-Dec 31 Product Hunt)**: [Free BeautyGEO AI Tools Walkthrough: 6 Zero-Login ChatGPT Tools for Salons & Skincare ($0)](https://youtu.be/zFasQIkukWY) · [Short](https://youtube.com/shorts/_P1Y67wZAkc)
- **Public GitHub Gist #19 (CC BY 4.0 · DR 96)**: [AI Search Crawler Audit (`robots.txt`), 5-Second Node Probe & GBP/Dentist Entity JSON-LD Blueprint (2026)](https://gist.github.com/lsyu9/3ba9e0c735ceab9409175251712ae143)
- **DEV.to #24 (`@justincartergeo` · DR 85 · `Some AI` Disclosed)**: [Auditing AI Crawler Blocks (`robots.txt`), GBP Entity Gaps & 15-Prompt Implant Visibility for Dental Clinics (2026)](https://dev.to/justincartergeo/auditing-ai-crawler-blocks-robotstxt-gbp-entity-gaps-15-prompt-implant-visibility-for-dental-4l03)
### BeautyGEO Dec 31 Product Hunt Launch-Eve Authority Pack (2026-12-30)
- **Public GitHub Gist #20 (DR 96 · CC BY 4.0)**: [BeautyGEO 2026 Zero-Login Technical Starter Kit (`OfferCatalog` + MoCRA INCI + Top-25 `/llms.txt`)](https://gist.github.com/lsyu9/3b182e2b68056a287f3537e78ed3a00a)
- **DEV.to #25 (DR 85 · 25-Article Milestone)**: [6 Zero-Login Browser Tools for Luxury Facial Studios & Clean Skincare Brands in AI Search (2026)](https://dev.to/justincartergeo/6-zero-login-browser-tools-for-luxury-facial-studios-clean-skincare-brands-in-ai-search-2i68)
- **Product Hunt Launch (Dec 31, 2026 · 12:01 AM PT)**: https://www.producthunt.com/products/beautygeo-free-ai-tools

### Daily Evidence Video Factory Day 3 (Flow Veo 3.1) + Gist #21 + DEV.to #26 (2026-12-31)
- **YouTube Three-Channel Evidence Videos (6/6 LIVE · 1080p + 54s Shorts + Verified `.srt` Captions + Pinned UTM Comments)**:
  - **@DentalGEO**: [Dentrix, Open Dental & Eaglesoft to ChatGPT: Zero-PHI Schema Guide for Implant Clinics (2026)](https://youtu.be/1piezkxl7Bs) · [Short](https://youtube.com/shorts/vranw0mPZjc)
  - **@MedSpaGEO**: [MedSpaGEO vs. RealSelf & Yelp Ads: High-Ticket Morpheus8 AI Visibility Breakdown (2026)](https://youtu.be/1H0Eb5tEkuI) · [Short](https://youtube.com/shorts/7qcYqyAxcZw)
  - **@BeautyGEO_SI (Dec 31 Product Hunt Launch Day)**: [Why Luxury Hair Extensions & Balayage Salons Miss ChatGPT (+ Dec 31 Product Hunt Free AI Tools)](https://youtu.be/3qCXHo9aIQI) · [Short](https://youtube.com/shorts/-2gmKReWadk)
- **Public GitHub Gist #21 (CC BY 4.0 · DR 96)**: [MedSpaGEO 2026 Physician NPI, Morpheus8 OfferCatalog/ReserveAction JSON-LD, AI Crawler `robots.txt` & 15-Line Live Node Probe](https://gist.github.com/lsyu9/9aac74e1136dbcf2731304c4b1407c3b)
- **DEV.to #26 (`@justincartergeo` · DR 85 · `Some AI` Disclosed)**: [MedSpaGEO vs. RealSelf & Yelp Ads: Engineering Physician NPI & Morpheus8 Entity Schema for ChatGPT Citations (2026)](https://dev.to/justincartergeo/medspageo-vs-realself-yelp-ads-engineering-physician-npi-morpheus8-entity-schema-for-chatgpt-1ng7)

### Daily Evidence Video Factory Day 4 (Flow Veo 3.1) + Gist #22 + DEV.to #27 (2027-01-01)
- **YouTube Three-Channel Evidence Videos (6/6 LIVE · 1080p + 54s Shorts + Verified `.srt` Captions + Pinned UTM Comments)**:
  - **@DentalGEO**: [DentalGEO vs. Weave, NexHealth & PatientPop: Upstream AI Discovery vs. Front-Desk Tools (2026)](https://youtu.be/eHUQYlLiLqE) · [Short](https://youtube.com/shorts/33QQyOqLChQ)
  - **@MedSpaGEO**: [Free MedSpaGEO 5-Prompt & Physician NPI Schema Walkthrough ($0, Zero Login — 2026)](https://youtu.be/ny4eOIw2mcw) · [Short](https://youtube.com/shorts/0XnOUxndCM4)
  - **@BeautyGEO_SI**: [Clean Beauty Retinol & Peptide Serums: MoCRA-Safe ChatGPT Citations Guide (2026)](https://youtu.be/EOU42g_CTQs) · [Short](https://youtube.com/shorts/3qMBW2INOzg)
- **Public GitHub Gist #22 (CC BY 4.0 · DR 96)**: [BeautyGEO 2027 MoCRA-Safe Retinol & Peptide Serum Product+INCI JSON-LD, Top-25 /llms.txt & 25-Line Node Linter](https://gist.github.com/lsyu9/9c035e393aa1027a317d313ab02bc5e2)
- **DEV.to #27 (`@justincartergeo` · DR 85 · `Some AI` Disclosed)**: [Clean Beauty Retinol & Peptide Serums: Engineering MoCRA-Safe Product INCI Schema & /llms.txt for ChatGPT (2027)](https://dev.to/justincartergeo/clean-beauty-retinol-peptide-serums-engineering-mocra-safe-product-inci-schema-llmstxt-for-2ohk)

### Daily Evidence Video Factory Day 5 (Upgraded Flow/Veo 3.1 + 4-Beat Shorts) + Wave X4 7-Tool Hubs + Gist #23 + DEV.to #28 (2027-01-02)
- **Upgraded 21 Free Zero-Login Browser Tools (7 per Brand · Live Website Scanner + 1-Page Executive PDF Export)**:
  - **DentalGEO**: [All 7 Free Dental AI Tools](https://dentalgeo.si/tools) · [Free Implant FAQPage Schema Generator](https://dentalgeo.si/tools/implant-faq-schema-generator)
  - **MedSpaGEO**: [All 7 Free MedSpa AI Tools](https://medspageo.si/tools) · [Free Device Protocol Schema Generator](https://medspageo.si/tools/device-protocol-schema-generator)
  - **BeautyGEO**: [All 7 Free Beauty AI Tools](https://beautygeo.si/tools) · [Free AI Robots Crawler Checker](https://beautygeo.si/tools/robots-ai-checker)
- **YouTube Three-Channel Evidence Videos Day 5 (6/6 LIVE · 1080p + 54s 4-Beat Shorts + Published English `.srt` Captions)**:
  - **@DentalGEO**: [Full-Mouth Prosthodontist AI Visibility: How $35K–$85K Implant Patients Choose in ChatGPT (2026)](https://youtu.be/niPAoNCUGSI) · [Short](https://youtube.com/shorts/l3GGcfR7Stk)
  - **@MedSpaGEO**: [HydraFacial & Laser Membership AI Visibility: Winning Recurring Patients in ChatGPT (2026)](https://youtu.be/OFmNBOtYwJE) · [Short](https://youtube.com/shorts/9JqvQPFmpVY)
  - **@BeautyGEO_SI**: [Lymphatic Drainage & LED Sculpting Facials AI Search Guide: Winning Direct ChatGPT Bookings (2026)](https://youtu.be/CVmiRCc1js0) · [Short](https://youtube.com/shorts/--ITDQkycLo)
- **Public GitHub Gist #23 (CC BY 4.0 · DR 96)**: [DentalGEO 2027 Full-Mouth Prosthodontist & All-on-4 Implant FAQPage + Dentist JSON-LD @graph, Top-25 /llms.txt & 30-Line Node Probe](https://gist.github.com/lsyu9/5b58f3f3cc60442becb3bedc9a97ab6e)
- **DEV.to #28 (`@justincartergeo` · DR 85 · `Some AI` Disclosed)**: [Full-Mouth Dental Implants in ChatGPT & Gemini: Prosthodontist FAQPage JSON-LD & /llms.txt (2027)](https://dev.to/justincartergeo/full-mouth-dental-implants-in-chatgpt-gemini-prosthodontist-faqpage-json-ld-llmstxt-2027-2fck)

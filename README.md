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
| **Prestige Beauty & Facial Studios** | Bi-coastal audit across **NYC (SoHo & Tribeca)** (dual-engine) and **Beverly Hills & West Hollywood** (ChatGPT Web) | **57.1% (12/21)** of ChatGPT-named NYC studios appeared on only 1/5 prompts; only **2 studios** (`NYC-FAC-001`, `NYC-FAC-002`) achieved multi-query repeat visibility across both engines; only **1/25** Beverly Hills studios reached 3/5 prompts | **NYC ChatGPT Web:** **7/7 (100%)** clickable link cards in Q1–Q3 & Q5 routed to `yelp.com`. **NYC Gemini:** **44 grounded URLs across 32 domains** led by official studio sites + ClassPass (3×) & Zocdoc (1×). **Beverly Hills ChatGPT Web:** Yelp took **17/31 (54.8%)**, while *Vogue*, *Allure*, and *Goop* received **0 clickable links**. | [BeautyGEO Studies](https://beautygeo.si/studies) |

---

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

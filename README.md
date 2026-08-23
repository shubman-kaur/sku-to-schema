# sku-to-schema

AI-Powered Product Intelligence for Industrial Commerce — built for UniHack 2026

Turns 1,000 raw, messy distributor rows into the official 252-column commerce-ready catalog schema, with explainable confidence tags, manufacturer-verified marketing copy, and honest data-quality flags instead of fabricated values.

**Live demo:** https://multani6.github.io/sku-to-schema/
**Standalone walkthrough:** https://multani6.github.io/sku-to-schema/live_demo.html

## The problem

Distributor product data arrives as short, inconsistent, often abbreviated text — no standard brand field, no manufacturer master list, no attribute structure. The task: transform this into a fully structured 252-column catalog schema, at scale, without inventing data that isn't there.

Only two files were provided by the organizers: a 1,000-row raw input CSV and a 252-column expected-output schema with two worked examples. No lookup tables, no manufacturer master list, no UOM standards — everything had to be engineered from the data itself.

## Approach — a 3-tier depth gradient

Rather than applying uniform shallow processing to all 1,000 rows, the pipeline allocates depth deliberately based on where it pays off:

| Tier | Rows | Depth | Why |
|---|---|---|---|
| Tier 1 | 10 dishwashers | Full 252-column depth, 100% manufacturer-verified marketing copy | Directly benchmarked against the organizers' own worked examples — the only tier where accuracy against ground truth can actually be measured |
| Tier 2 | 74 major appliances | Medium depth, 63/74 (85%) manufacturer/retailer-verified marketing copy | Dryers, washers, fridges, ranges, microwaves — high-value, well-identified SKUs |
| Tier 3 | 916 mixed industrial rows | Light depth, honest flagging, 60/916 rows with verified manufacturer source URLs | Rough classification, one solid description, explicit `DATA_QUALITY_FLAG` where source text is too generic to safely infer specs |

This is a deliberate architectural choice, not a shortcut: full-depth processing on all 1,000 rows wasn't reliable given the source data quality, and a shallow pass on everything would waste the signal available in the better-identified SKUs.

## What makes this different

**1. It finds and fixes its own errors, and says so.**
Multiple real brand/manufacturer-attribution bugs were found and fixed through systematic verification, not left to LLM confidence alone:
- TC5003BN mislabeled as LG → corrected to Speed Queen (Alliance Laundry Systems)
- PDT715SYVFS mislabeled as Electrolux → corrected to GE Appliances (Haier) — a PD- prefix collision error, tagged HIGH confidence by the model, only caught via manual verification
- XOU-series rows wrongly attributed to GE Cafe → corrected to XO Appliance
- SMC2266KS mislabeled Samsung → corrected to Sharp
- SLER30524SS mislabeled Samsung → corrected to Beko
- PMOS1980AF mislabeled GE → corrected to Frigidaire Professional
- Three additional Tier 3 rows found unfixed during a final review-queue audit — RDI (post-sleeve manufacturer), Owens Corning (abbreviated spelling variant), and Mobile Warming by Fieldsheer (an 11th sibling in an already-fixed product family) — all corrected via targeted alias/prefix overrides

**2. Confidence claims are labeled honestly.**
An independent rule-based calibration check reached 100% internal consistency. That figure is reported with an explicit caveat: the rule table's patterns overlap with prefix hints already given to the LLM during enrichment, so this reflects internal consistency, not independent external validation — and it's labeled that way everywhere it's cited.

**3. Fabrication is treated as worse than an honest gap.**
Where source data is too thin to responsibly fill a field (130 of the 916 Tier-3 rows), the pipeline flags it — `GENERIC_DESC_MPN_REQUIRED` — instead of guessing. The organizers' own scoring guidance states fabricated values score zero; this design choice follows directly from that.

**4. A real bug that majority-vote logic would have missed.**
Early manufacturer resolution used majority-vote across similar MPN patterns — which would have confidently misattributed Speed Queen dryers to Whirlpool. Fixed with an authoritative override table, applied before grouping so the row lands in the correct brand group from the start.

**5. Marketing copy and source URLs are pulled from real sources, not generated.**
Tier 1 (10/10) and most of Tier 2 (63/74) carry manufacturer-verified marketing descriptions and product URLs, sourced via live web research and cross-checked against multiple authorized retailers where a direct manufacturer page wasn't available. Where verification wasn't possible in the available time, the field is honestly left LLM-generated and tagged as such — not silently presented as verified.

## Architecture

raw_data/ → organizer-provided input + expected output
scripts/ → full pipeline: enrichment, classification, calibration,
manufacturer-consistency fixes, source-data merging,
dashboard generation
outputs/ → final submission CSV, dashboard data, verification worksheet
archive/ → earlier IndiaMART-scraping iteration, kept as part of
the build history (pivoted to the official dataset)
index.html → interactive dashboard (confidence ledger, category
breakdown, review queue, live enrichment walkthrough)
live_demo.html → standalone version of the live walkthrough widget


Pipeline: Python + Groq API (LLM enrichment) → rule-based classification cascade (manufacturer rule → keyword fallback → LLM, in that cost order) → confidence calibration → manufacturer-consistency enforcement (alias tables, MPN-prefix overrides, majority-vote with authoritative overrides) → source-data merge (verified URLs + marketing copy) → merge into final 252-column CSV.

Dashboard: Static HTML + React (CDN) + Tailwind (CDN) — zero build step, zero install, deployed on GitHub Pages.

## Results

- 1,000 / 1,000 rows delivered in the official 252-column schema, validated end-to-end on both the provided sample and an unseen test dataset — zero pipeline failures
- Tier 1: 10/10 rows with manufacturer-verified marketing copy and source URLs
- Tier 2: 63/74 (85%) rows with manufacturer/retailer-verified marketing copy
- Tier 3: 60/916 rows with verified manufacturer source URLs (honest representative sample, not full coverage)
- 130/916 Tier-3 rows explicitly flagged `GENERIC_DESC_MPN_REQUIRED` rather than fabricated
- Multiple real manufacturer-attribution bugs found and fixed via systematic verification (see above)

## Honest limitations

- Tier 3 marketing descriptions remain LLM-generated for the 856 rows without a verified source — explicitly tagged `SOURCE_TYPE=LLM_INFERRED`, not presented as verified
- Tier 3 source-URL coverage (60/916, ~6.5%) is a representative sample proving the sourcing methodology scales, not full-catalog coverage — a deliberate scope decision given the solo/timeline constraint
- The 100% calibration figure reflects internal consistency with the enrichment prompt's own hints, not independent ground-truth validation (see above)
- 11 of 74 Tier 2 rows still carry LLM-generated (not manufacturer-verified) marketing copy

## Running it locally

git clone https://github.com/shubman-kaur/sku-to-schema.git
cd sku-to-schema
python -m http.server 8000


Then open `http://localhost:8000/index.html`. No build step, no dependencies to install — the dashboard loads React, Tailwind, and fonts from CDN at runtime.

To re-run the enrichment pipeline itself, scripts in `scripts/` require a Groq API key set as the `GROQ_API_KEY` environment variable. All scripts run from the project root, e.g. `python scripts/run_pipeline.py`.
python -m http.server 8000
```

Then open `http://localhost:8000/index.html`. No build step, no dependencies to install — the dashboard loads React, Tailwind, and fonts from CDN at runtime.

To re-run the enrichment pipeline itself, scripts in `scripts/` require a Groq API key set as the `GROQ_API_KEY` environment variable.

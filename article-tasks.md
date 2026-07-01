# Article Tasks

## Purpose

This file tracks the work needed to turn `ai-supply-chain-risk-draft.md` into a publication-ready article, using `/Users/whatl3y/writing/btc-saylor-risk` as the structural and stylistic reference.

## Deliverables in this repo

- `ai-supply-chain-risk-draft.md` - the canonical article draft (opinion essay with analytical grounding), with full source notes.
- `data-analysis.md` - the arithmetic, definitions, verification status, and source caveats behind every figure.
- `ai-supply-chain-x-article.html` - clean reading/posting version (body only, no source notes), matching the reference x-article format.
- `cover-image.html` / `cover-image.png` - 1200x675 cover art (rendered at 2x) in the reference's dark warning/glitch idiom, themed for the AI buildout.

## Completed

- ~~Use the btc-saylor-risk article as the structural reference.~~ Matched the opinion-essay style, spaced-hyphen punctuation, source notes, and the cover/HTML/tasks deliverable set.
- ~~Establish the central thesis.~~ Framed the risk as a maturity mismatch between long-lived physical infrastructure and still-uncertain, partly circular AI monetization.
- ~~Build the hyperscaler capex table.~~ Amazon, Alphabet, Meta, Microsoft annual and March 2026 quarter figures, verified to the dollar against live SEC XBRL company-concept data, plus 2026 forward guidance and the capex-exceeds-operating-cash-flow point.
- ~~Add supplier-side chip evidence.~~ Nvidia Q1 FY2027 revenue, inventory, $95.2B obligations, the Q1 FY2026 H20 charge, and 10-K supply-chain disclosures (with "stranded" reframed as analysis, not a quote).
- ~~Add the semiconductor bottleneck specifics.~~ CoWoS sold out for 2026, HBM sold out, ~90% DRAM price spike, ASML backlog, and the Microsoft "can't energize capacity" constraint.
- ~~Add the memory-efficiency bear case.~~ New section, "The memory bet has a technical bear case": the scale of the memory/HBM investment (content per GPU, ~40-47% of build cost, SK Hynix $1T re-rating, $35B to $100B TAM), the efficiency wave attacking memory intensity (KV-cache compression/MLA, FP4, MoE, Mamba/SSM hybrids, CXL/PIM/disaggregated serving), the DeepSeek Jan-2025 repricing precedent, memory's commodity cyclicality, and the Jevons-paradox bull rebuttal.
- ~~Add the timing framing.~~ New section, "There is no way to time this, but the direction is clear": the date is unknowable, the constraints compound, and the un-timeability is itself the danger; watch the sequence, not the calendar.
- ~~Add the circular/vendor-financing section.~~ OpenAI's ~$1.4T compute commitments vs ~$20B ARR, Nvidia's up-to-$100B into OpenAI, Microsoft/Nvidia into Anthropic, and the Bloomberg "circular deals" framing.
- ~~Add power and grid evidence.~~ LBNL projections, IEA, NERC/PJM, JLARC, plus the PJM Dec 2025 capacity-auction ratepayer hit, large-load tariffs, nuclear PPAs, and the GE Vernova turbine backlog.
- ~~Deepen the "where leverage hides" section.~~ Meta's ~$30B Hyperion SPV, Oracle's $638B RPO (~54% OpenAI), CoreWeave's GPU-collateralized debt, Morgan Stanley risk transfers, the AI bond binge, and the IMF "low leverage" tension.
- ~~Add demand-side consumer analysis.~~ Fed SHED 2025, NY Fed Q1 2026 debt, FRED series, the K-shaped spending split, negative real wages, BNPL, and the advertising linkage.
- ~~Add finance-cycle analysis.~~ Depreciation/utilization, the accounting-life vs economic-life gap (Burry critique), and the ROI gap (Bain $2T, MIT 95%).
- ~~Add model-provider valuation analysis.~~ OpenAI, Anthropic, and SpaceX/xAI sections covering funding, IPO filings, compute commitments, governance, TAM, and public-market risk.
- ~~Address the long-term robot and Mars narrative.~~ Distinguished real long-term optionality from near-term cash flows.
- ~~Include counterarguments and a scenario table.~~ Soft landing, digestion cycle, hard stop.
- ~~Run a deep research / fact-check pass.~~ Six clusters verified against live primary sources with an adversarial re-check; corrections logged in `data-analysis.md` section 0.
- ~~Apply verified corrections.~~ SHED economy rating to ~25pp; OpenAI $39B-loss caveat (~$41.5B non-cash charge; ~$21B operating loss; "260%" = cost/revenue); Anthropic-Colossus reframed as the xAI lease with the 90-day-termination ceiling caveat; Nvidia H20 charge dated to Q1 FY2026.
- ~~Run the humanizer pass.~~ Converted em dashes to the reference's spaced hyphens, removed en-dash ranges, and varied repetitive "This is where/why" sentence openers.
- ~~Add source notes.~~ Grouped primary and best-available sources at the end of the draft and in the data appendix.
- ~~Produce the HTML and cover-image deliverables.~~ Clean HTML article and a rendered cover PNG.

## Remaining before publication

- Decide the headline. Currently `The AI Supply Chain Risk`; `The AI Buildout Risk` is an alternative that parallels the reference's `The Saylor Risk`.
- Decide whether to lean more macro/financial or more supply-chain/energy. The current draft balances both; it now runs long (~6,000+ words) and could be cut for a general-interest outlet.
- Parse the direct S-1/prospectus filings for SpaceX, OpenAI, and Anthropic and replace secondary-source figures (especially the SpaceX Q1 2026 per-segment splits, currently medium confidence) with primary numbers.
- Replace the OpenAI loss figures with prospectus numbers once OpenAI's S-1 is public; the current figures are from leaked-financials reporting, framed as such.
- Refresh all SEC company facts and any new capex guidance issued after June 25, 2026, before publication.
- Recheck SpaceX post-IPO share price, market cap, any debt issuance, and index-inclusion status immediately before publication (it has been volatile; the draft cites the June 24 level).
- Migrate the NERC citation to the 2025 Long-Term Reliability Assessment, or explicitly date the 2024 figures, since a newer edition now exists.
- Verify the memory-section figures against primary IR before publication: Micron's Q3 FY2026 revenue/margins, SK Hynix's exact market cap, and HBM's revenue-share vs. wafer-share (the ~20% revenue-share is a 2024 TrendForce figure; per-GPU HBM stack counts for H200/B200/Rubin rest partly on secondary sources). The efficiency-technique figures and the DeepSeek repricing numbers were adversarially verified.
- Re-verify the UMich sentiment print (49.8 is an April 2026 figure) and the latest FRED values at publication.
- Attribute, do not assert, the disputed/allegation items: the Moody's/Zandi top-10%-of-spending share and Michael Burry's $176B depreciation estimate (both already framed as such in the draft).
- Decide whether the HTML/x-article should include the source notes (the reference omitted them; the current HTML follows that and stops at the conclusion).
- Add a byline, publication date, and target-outlet formatting; convert source notes to footnotes/endnotes once the venue is known.
- Optional: add a rendered chart (capex 2023-2026 and LBNL power scenarios) rather than tables, if the venue supports it.
- Final read-aloud pass for cadence and repeated phrasing, and a legal/accuracy pass to confirm all claims beyond direct source facts are framed as analysis.

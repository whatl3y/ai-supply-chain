# Data Analysis Notes

*Last refresh: June 25, 2026*

This file keeps the arithmetic, definitions, source caveats, and verification status behind `ai-supply-chain-risk-draft.md`. Every 2026-dated figure was re-verified against a live source in a fact-check pass dated June 25, 2026. Confidence and source quality are noted throughout.

## 0. Verification status and corrections applied

The article was fact-checked claim by claim, including an adversarial re-check of every high-stakes 2026 figure. Summary of what changed from earlier drafts:

| Item | Status | Action taken |
| --- | --- | --- |
| Hyperscaler capex (all periods) | Confirmed to the dollar against SEC XBRL | Kept as-is; added 2026 guidance and aggregate context |
| Nvidia Q1 FY2027 + 10-K figures | Confirmed against primary 8-K and 10-K | Kept; tightened H20 charge to "Q1 fiscal 2026"; "stranded" reframed as analysis, not a quote |
| OpenAI $39B 2025 loss | Confirmed but misleading without context | Added caveat: includes a ~$41.5B one-time non-cash conversion charge; operating loss ~$21B (~160% of revenue); "260%" is a cost/revenue ratio (~$34B/$13B) |
| Anthropic-SpaceX compute "Colossus and Colossus II" | Corrected | Reframed as a lease of essentially all of xAI's Colossus 1 at ~$1.25B/month (~$15B/yr) through May 2029, with a 90-day mutual termination clause; counterparty is xAI (a SpaceX segment) |
| SHED national-economy rating "down 24pp" | Corrected | Changed to ~25pp (50% in 2019 → 25% in 2025) |
| SpaceX Q1 2026 per-segment splits | Medium confidence | Article cites FY2025 segments + Q1 totals; per-segment Q1 splits not re-confirmed from a primary breakdown and are downplayed |
| SpaceX AI-segment capex $12.7B | Confirmed, label tightened | Labeled explicitly as AI-segment-specific (total 2025 company capex ~$20.7B); 2025 results recast post-xAI merger |
| NERC 2024 LTRA | Outdated edition exists | Dated the figures; noted a 2025 LTRA is now published |
| K-shaped top-10% = ~49% of spending | Disputed | Attributed to Moody's/Zandi and flagged as disputed |
| Burry $176B understated depreciation | Allegation | Attributed to Burry and labeled an allegation, not settled fact |
| SpaceX "first-day intraday high / $2.21T" | Refuted (never in draft) | Do not use; first-day close $160.95 / ~$2.1T is correct; intraday high was $225.64 on June 16, 2026 |

## 1. Hyperscaler Capex Sample

The article uses SEC XBRL company facts (cash-flow statement, "purchases of property and equipment" / "payments to acquire productive assets") to build a physical-investment sample for the four largest U.S. cloud builders. Verified live against the `companyconcept` XBRL endpoints on June 25, 2026.

The labels are not identical:

- Amazon: `PaymentsToAcquireProductiveAssets`
- Alphabet / Meta / Microsoft: `PaymentsToAcquirePropertyPlantAndEquipment`

Microsoft uses a June fiscal year; the others use calendar years. The annual sample is therefore directional rather than a perfectly synchronized calendar panel. The March 2026 quarter is more directly comparable because all four reported periods ending March 31, 2026 (Microsoft's fiscal Q3 2026).

| Company | 2023 / FY2023 | 2024 / FY2024 | 2025 / FY2025 | March 2026 quarter |
| --- | ---: | ---: | ---: | ---: |
| Amazon | $52.73B | $83.00B | $131.82B | $44.20B |
| Alphabet | $32.25B | $52.53B | $91.45B | $35.67B |
| Meta | $27.05B¹ | $37.26B | $69.69B | $19.00B |
| Microsoft | $28.11B | $44.48B | $64.55B | $30.88B² |
| **Total** | **$140.1B** | **$217.3B** | **$357.5B** | **$129.8B** |

¹ Meta FY2023 restated; as-originally-filed was $27.27B. Using the restated figure, the 2023 total rounds to ~$140.1B; using the original, ~$140.4B. The article uses the restated figure consistently.
² Microsoft's March 2026 quarter (fiscal Q3 2026) is +84.4% vs the March 2025 quarter (~$16.75B).

Derived points (all confirmed):

- Sample annual cash outlays rose from ~$140.1B (2023/FY2023) to $357.5B (2025/FY2025).
- The March 2026 quarter totaled ~$129.8B; annualized (×4) ≈ **$519.0B**, about 45% above the 2025 level.
- Growth 2023→2025: Amazon 150%, Alphabet 184%, Meta 158%, Microsoft (FY) 130%.

New 2026 context (added to article):

- Forward 2026 guidance: Amazon ~$200B (~+52% vs 2025); Alphabet $180-190B (with a stated intent to "significantly increase" in 2027); Microsoft ~$190B; Meta $125-145B (the raise itself pressured Meta's stock).
- Analyst aggregates for 2026 Big Tech / hyperscaler AI capex: consensus ~$725B; Morgan Stanley ~$805B (including Oracle); Goldman $500B+.
- In 2026, the four-company group's combined capital spending is on track to **exceed its combined operating cash flow** - the "self-funded out of profits" framing is breaking down at the margin.

## 2. Nvidia as Supplier Signal

Nvidia converts hyperscaler AI demand into semiconductor revenue, inventory, purchase commitments, and supply-chain risk. All figures confirmed against the May 20, 2026 results release (8-K) and the FY2026 Form 10-K (year ended Jan 25, 2026).

| Item | Figure |
| --- | ---: |
| Q1 FY2027 total revenue | $81.6B (+85% YoY, +20% QoQ) |
| Q1 FY2027 Data Center revenue | $75.2B (+92% YoY) |
| Data Center compute | $60.4B (+77% YoY) |
| Data Center networking | $14.8B (+199% YoY) |
| Q2 FY2027 guidance | ~$91.0B ±2% (assumes ~zero China DC compute) |
| Inventory (Jan 25, 2026) | $21.4B (from ~$10.08B prior year) |
| Inventory purchase + long-term supply/capacity obligations | $95.2B (substantially all through FY2027) |
| Separate multi-year cloud commitments | $27B |
| H20 charge | $4.5B in **Q1 fiscal 2026** (April 2025 quarter); ~$8B H20 revenue foregone |
| FY2026 ecosystem equity investments | $17.5B in private companies / infrastructure funds |

Supply-chain disclosures (10-K, verbatim concepts): fabless model; foundries TSMC and Samsung; memory from SK Hynix, Micron, Samsung; CoWoS advanced packaging; contract manufacturers Hon Hai, Wistron, Fabrinet; supply chain "mainly concentrated in Asia"; long lead times, non-cancelable orders, deposits and prepayments. Financing language (verbatim): the company "has been asked to offer financing arrangements... We have not entered into any financing arrangements."

Caveats:
- "Stranded inventory" is the article's framing. The 10-K says export controls cause "excess inventory and purchase obligations as we recently experienced with the H20." Do not present "stranded" as a quote.

## 3. The Circular / Vendor-Financing Web (new section)

This is the strongest new material and the clearest expression of the maturity-mismatch thesis.

| Item | Figure | Source quality |
| --- | --- | --- |
| OpenAI stacked compute commitments | ~$1.4T over ~8 yrs / ~30 GW, vs ~$20B ARR (Altman, Nov 2025) | Reported (Altman remarks) |
| - vendor breakdown | Broadcom ~$350B, Oracle ~$300B, Microsoft ~$250B, Nvidia up to $100B, AMD ~$90B, AWS ~$38B, CoreWeave ~$22B | Reported |
| Nvidia → OpenAI | Up to $100B equity, deployed per GW; CFO: "most of the money will go back to Nvidia" (Sept 22, 2025) | Company/CNBC |
| Microsoft / Nvidia → Anthropic | Up to $5B (MSFT) and $10B (NVDA) alongside Anthropic's $30B Azure commitment (Nov 18, 2025) | Microsoft blog |
| Framing | "If OpenAI can't pay Oracle, Oracle can't pay Nvidia, Nvidia's stock crashes" | Bloomberg "AI Circular Deals" |

Interpretation: legitimate vendor financing (seeding demand for expensive infrastructure) is distinct from sham round-tripping. The article makes that distinction explicitly and frames the concern as concentration of fate rather than fraud.

## 4. Where Leverage Hides (expanded)

| Item | Figure | Source quality |
| --- | --- | --- |
| Meta "Hyperion" SPV | ~$30B via Blue Owl/PIMCO; notes due 2049; Meta retains ~20%; off-balance-sheet | DataCenterDynamics |
| Oracle RPO | ~$638B (+~363% YoY); ~54% (~$300B) tied to OpenAI; only debt-funded hyperscaler (~$100B) | DataCenterDynamics |
| CoreWeave | >$17.3B debt; ~$2.1B annual interest; Microsoft ~62-71% of revenue; GPU-collateralized loans | Sacra |
| xAI GPU SPV | ~$20B lease-to-own; Nvidia funds up to ~$2B of the equity that buys Nvidia chips | Bloomberg |
| Morgan Stanley | Offloading AI-loan exposure via Significant Risk Transfers; warns of overexposure to a few names | Fortune |
| AI bond issuance | Meta $30B (Oct 30, 2025, largest non-M&A IG deal at the time); Oracle $25B (Feb 2026); ~$121B in 2025; up to ~$900B new debt may be needed in 2026 | CNBC |
| AI-linked borrowing | ~$236B by end-May 2026 (~4x prior year); JPMorgan sees $30-40B/yr DC securitization | Insurance Journal |
| IMF concentration warning | 7 stocks ~33% of S&P 500; concentration > dot-com peak; claims surge "not fuelled by heavy leverage" | IMF GFSR / Irish Times |

Interpretation: the off-balance-sheet and private-credit evidence sits in direct tension with the IMF's "low leverage" reassurance. Credit risk is migrating to non-banks (insurers, pensions, private-credit LPs), the same pattern that obscured pre-2008 exposure.

## 5. Semiconductor / Packaging / Memory Bottleneck (expanded)

| Item | Figure | Source quality |
| --- | --- | --- |
| TSMC CoWoS | Sold out for 2026; demand ~1M wafers vs ~370k in 2024; packaging ASPs +10-20%/yr | TrendForce |
| HBM | SK Hynix "sold out our entire 2026 HBM supply"; sold out into 2026 | TrendForce |
| Conventional DRAM | Contract prices +~90% in Q1 2026; server DRAM +60-70% | TrendForce |
| ASML (EUV monopoly) | Record €38.8B backlog; CEO: supply "won't meet demand" | Futurum / ASML |
| Microsoft 2026 capex | ~$190B (+61%); ~$25B attributable to memory/chip price inflation; ~$80B backlog it cannot fulfill due to power constraints | CNBC |
| Gallium (IEA) | China ~99% of refined supply; 2030 DC demand could exceed 10% of today's supply | IEA |

## 5a. The Memory-Efficiency Bear Case (new)

The article argues that the memory (HBM/DRAM) capex supercycle is priced on memory intensity per unit of intelligence rising, while a shipped 2024-2026 wave of architecture and infra is engineered to bend that curve down. Verified via a dedicated research pass (efficiency-technique cluster adversarially checked; memory-market and DeepSeek/Jevons clusters re-run directly).

**The scale of the memory bet:**

| Item | Figure | Source quality |
| --- | --- | --- |
| HBM per accelerator | H100 80GB → H200 141GB → B200 192GB → B300 288GB → Rubin 288GB HBM4 (~3.6x capacity H100→B300; bandwidth 3.35 → 22 TB/s) | Nvidia primary (product pages/blogs) |
| HBM share of GPU cost | ~40-47% of accelerator manufacturing/build cost (Epoch AI: B200 ~45%, ~$2.9k of ~$6.4k); ~two-thirds of BOM with advanced packaging. NOTE: share of build cost, not sale price (Nvidia margin dominates price) | Analyst teardowns (Epoch AI high; SemiAnalysis) |
| HBM share of DRAM | ~5% of bits but ~20% of DRAM revenue (2024, TrendForce); HBM ~18% (2025) → ~22% (2026) → ~30% (2027) of DRAM wafer input (1GB HBM ≈ 4x wafer area). AI ≈ 20% of global DRAM wafers in 2026 | TrendForce (primary press) |
| HBM market size | ~$35B (2025) → ~$54.6-60B (2026, +58-70%) → ~$100B TAM by 2028 (Micron, ~40% CAGR) | Yole / BofA / Micron |
| Demand growth (the baseline capex builds to) | HBM bit demand +130% (2025), +~70% (2026); ASIC-segment HBM +35x 2024→2028 (~74% CAGR) | TrendForce / Counterpoint |
| 2026 memory capex | DRAM ~$61.3B (+14%): SK Hynix $20.5B, Samsung ~$20B, Micron ~$20B (raised to ~$27B FY26); "minimal impact on bit supply" | TrendForce (primary press) |
| SK Hynix re-rating | Stock ~+274% in 2025; market cap crossed $1T (May 2026); Q1 2026 operating margin 72% (industry record), revenue +198% YoY | CNBC / Bloomberg |
| "Cycle is dead" tell | Micron pointing to ~$100B in booked contracts (2026); analysts declaring boom-bust over | TechTimes / Yahoo Finance |

**The efficiency wave (all adversarially verified):**

| Technique | Memory savings | Shipped example |
| --- | --- | --- |
| GQA | ~4-8x KV cache | Near-universal (Llama, Qwen, Mistral, Gemma) |
| MLA (multi-head latent attention) | KV cache -93.3%; ~70 KB/token vs 328-516 KB (GQA) = ~5-7x; throughput 5.76x | DeepSeek-V2/V3 |
| PagedAttention (vLLM) | KV waste 60-80% → <4%; 2-4x throughput | vLLM (serving standard) |
| FP8 training | ~halves parameter memory vs BF16 (<0.25% loss) | DeepSeek-V3 (Dec 2024) |
| NVFP4 (FP4) | ~3.5x vs FP16 (~1.8x vs FP8) | Blackwell inference; MLPerf v5.1 pretraining (Nov 2025) |
| MoE | 37B active of 671B ≈ 18x lower per-token bandwidth (weights still resident) | DeepSeek-V3, Llama 4, Qwen |
| SSM / linear attention | Fixed-size state vs KV growing with context | Falcon-Mamba, Zamba, Nemotron-H |
| Granite 4.0 (hybrid Mamba-2) | >70% long-context memory reduction | IBM (GA Oct 2025) |
| Jamba (Transformer-Mamba) | ~order-of-magnitude KV cut; 256K context on one 8×80GB box | AI21 Jamba-1.5-Large |
| CXL 4.0 pooling / PIM / disaggregated serving | Reclaims stranded DRAM; pushes KV to cheaper DDR/SSD tiers | CXL 4.0 (Nov 2025); Samsung/SK Hynix PIM; Nvidia Dynamo |

Correction applied from adversarial pass: KV quantization INT8 = ~2x (not ~4x; 4x is INT4). FP4 pretraining is emerging, not yet mainstream (most training still FP8/BF16) - hedged in prose.

**DeepSeek repricing (Jan 27, 2025) - the precedent:**

- Nvidia −17% / −$589B in one day (largest single-day market-cap loss in U.S. history); Broadcom −17%, ASML ~−6-7%, Micron ~−11%, AMD −6%; power names (Constellation −21%, Vistra −28%, GE Vernova −21%).
- DeepSeek-R1 API: ~$0.55 input / $2.19 output per M tokens vs OpenAI o1 ~$15 / $60 (~27x cheaper). Headline training ~$5.6M = one final run's rented GPU time only (SemiAnalysis pegged true cluster cost ~$1.6B; Amodei disputed the efficiency ratio). Techniques: MLA + MoE + FP8.

**Jevons rebuttal (bull case):**

- Nadella (Jan 27, 2025): "As AI gets more efficient and accessible, we will see its use skyrocket, turning it into a commodity we just can't get enough of."
- Counter-counter: reasoning models generate long token traces and are KV-cache-hungry (a DeepSeek-R1-distill 8B generating 32K tokens uses ~4.1GB of KV cache), clawing back savings; MoE keeps all parameters resident, so capacity demand can rise even as per-token streaming falls.

**Cyclicality (why an air pocket bites):**

- 2022-2023 crash: global DRAM revenue −32.5% QoQ (4Q22); Micron FY2023 net loss $5.83B (revenue −49%); SK Hynix FY2023 operating loss 7.73T won (net margin ~−28%); Samsung chip division loss ~15T won; Samsung cut output ~50%.
- Historical pattern: revenue declines 25-40% per bust, margins from >50% to low-20s or negative, ~6-8 quarter troughs; fabs cost $15-20B and take 2-3 years, so supply floods after demand turns.
- Named bear precedent: Morgan Stanley "Winter Looms" (Sept 2024) double-downgraded SK Hynix and cut its target ~54% on HBM-glut fears, then later reversed to a "supercycle" call - evidence the memory cycle is notoriously hard to time in either direction.

Interpretation: the bear case is a claim about the slope of memory demand, not a prediction it falls. The bull rebuttal (Jevons/elasticity) is that the volume term dominates. As with the rest of the article, the point is direction and magnitude under uncertainty, plus the demonstrated fact (DeepSeek) that the market will reprice the whole memory-adjacent complex on a single efficiency surprise.

## 6. Model Provider and Mega-IPO Signals

Source quality varies: hyperscaler/Nvidia/power/consumer figures are mostly primary; OpenAI/Anthropic private valuations and SpaceX S-1 segment splits are reported/secondary.

| Company | Current signal | Source caveat |
| --- | --- | --- |
| OpenAI | $122B round at $852B valuation (Mar 31, 2026); confidential S-1 filed June 8, 2026; banks reportedly target >$1T | Bloomberg / CNBC |
| Anthropic | $65B Series H at $965B post-money (May 28, 2026), up from $380B (Feb 12, 2026 Series G); confidential S-1 filed June 1, 2026 (~Oct Nasdaq target) | Anthropic / TechCrunch |
| SpaceX | IPO June 12, 2026; ~$75B raised at $135/share (largest ever); ~$1.77T IPO-price valuation; first-day close $160.95 (~$2.1T) | CNBC / Fortune |

OpenAI details:

- Restructured Oct 28, 2025 → OpenAI Group PBC (PBC) controlled by the OpenAI Foundation; Foundation ~26% (~$130B); Microsoft ~27% (~$135B) plus a $250B incremental Azure commitment.
- Stargate: $500B over 4 years, $100B immediate; funders SoftBank, OpenAI, Oracle, MGX. By late Sept 2025, ~8 GW / >$450B committed (use the higher figure).
- Net loss $5.09B (2024) → $38.53B (2025) on ~$13.07B revenue. **Caveat:** the $38.53B net loss includes a ~$41.5B one-time non-cash charge (fair-value/convertible change from the for-profit conversion); the **operating loss was ~$21B (~160% of revenue)**. The "260%" figure = total spending (~$34B) / revenue (~$13.07B) ≈ 2.6x. Microsoft received ~$17.2B in 2025. Treat as reported (leaked financials), not a prospectus.

Anthropic details:

- Claude Opus 4.5 released Nov 24, 2025; priced $5/$25 per million input/output tokens (down ~67% from $15/$75); available on Anthropic apps, API, and all three major clouds.
- Anthropic leased essentially all of xAI's Colossus 1 (>300 MW, >220,000 Nvidia GPUs) at ~$1.25B/month (~$15B/yr), running toward May 2029 (~$40B+ ceiling). **Caveat:** there is a 90-day mutual termination clause, so the cumulative total is a ceiling, not a guarantee. Counterparty is xAI, now a SpaceX segment.

SpaceX details:

- 2025 revenue ~$18.7B (+33%), net loss ~$4.9B (results recast post-xAI merger, Feb 2026). Starlink ~$11.4B.
- AI segment: ~$3.2B revenue, −$1.2B segment adjusted EBITDA, ~$6.35B operating loss, **$12.7B AI-segment-specific capex** (total company capex ~$20.7B in 2025; do not conflate).
- TAM: $28.5T excluding China/Russia - AI $26.5T (incl. ~$22.7T enterprise apps), connectivity ~$1.6T, space ~$370B. IPO-price valuation implied ~94x sales ("above 90x").
- Musk 85.1% voting power pre-offering. Comp milestones: Tranche 1 (1B shares) requires a $7.5T market cap plus a permanent Mars colony of ≥1M inhabitants; Tranche 2 (~300M shares) ties to orbital data centers delivering 100 TW/yr against market-cap thresholds up to ~$6.6T. SpaceX describes the milestones as "improbable."
- Price action: first-day close $160.95 (~$2.1T); intraday high $225.64 (June 16); low $147.11 (June 23); ~$154.54 (June 24). **Do not** cite any "$168.75 / $2.21T first-day high" figure - refuted.

Medium-confidence items to flag at publication: SpaceX Q1 2026 per-segment splits ($3.26B Starlink / $619M space / $818M AI) trace to secondary coverage and could not be re-confirmed from a primary breakdown; cite FY2025 segments + Q1 totals (~$4.7B) for maximum defensibility.

## 7. Data Center Electricity Demand

LBNL 2024 U.S. Data Center Energy Usage Report (published Dec 20, 2024), confirmed verbatim against the report PDF.

| Year / Scenario | U.S. data center electricity | Share of U.S. electricity |
| --- | ---: | ---: |
| 2018 | 76 TWh | 1.9% |
| 2023 | 176 TWh | 4.4% |
| 2028 low | 325 TWh | 6.7% |
| 2028 high | 580 TWh | 12.0% |

- 2018→2023: ~+132%. 2023→2028 low: ~+85%. 2023→2028 high: ~+230%.
- 2028 load estimate: 74-132 GW at 50% average utilization.
- LBNL: efficiency improvements no longer offset accelerated-server load growth.
- IEA global figure: data center electricity roughly doubles to ~945 TWh by 2030.
- Caveat: 2028 figures are modeled scenarios, not measured values.

## 8. Grid and Local Cost Risk

NERC Long-Term Reliability Assessment (2024 edition; a 2025 edition now exists - date the figures or migrate):

- Most of North America faces mounting resource-adequacy challenges over 10 years; peak-demand/energy growth forecasts highest in two decades; data centers, crypto, and AI named as fast-connecting large loads.
- PJM: summer peak +25,575 MW and winter peak +28,410 MW over 10 years; only 15.8% of queued generation reached commercial operation.

Virginia JLARC, Data Centers in Virginia (2024):

- Northern Virginia: ~13% of global operational capacity, ~25% of the Americas.
- Typical 250,000-sq-ft data center: ~50 FTE (≈half contract) vs up to ~1,500 at construction peak.
- Unconstrained power demand would **double** in 10 years (not "triple" - some press got this wrong), mainly from data centers.
- Typical Dominion residential customer: +$14-$37/month in generation+transmission by 2040 (real dollars). Stranded-infrastructure risk identified.

New 2025-2026 power material (added):

| Item | Figure | Source |
| --- | --- | --- |
| PJM Dec 2025 capacity auction | Cleared ~$329.17/MW-day (near cap; 3rd record); ~$16.4B total; ~$6.5B (40%) attributed to data centers, much for facilities not yet built | Utility Dive |
| AEP Ohio data-center tariff | >25 MW pay for 85% of contracted capacity; Columbus residential bills still +~$27/month | Ohio Capital Journal |
| Large-load tariffs | ≥65 pending/in place across 34 states by end-2025 | EUCI |
| Nuclear PPAs | Microsoft/Constellation (Three Mile Island restart, 835 MW, 2028); Amazon/Talen (Susquehanna, up to 1.92 GW, 17-yr); Meta/Constellation (Clinton, 1,121 MW, 20-yr) | Data Center Frontier |
| Gas turbines | GE Vernova backlog ~100 GW (sold out through 2030); ~20% data-center-driven | Utility Dive |

## 9. Consumer Constraint Indicators

Federal Reserve SHED 2025 (published May 13, 2026; fielded Oct 2025):

| Indicator | Figure |
| --- | ---: |
| Adults doing okay / living comfortably | 73% |
| Price increases a minor/major concern | "just above 9 in 10" (keep this phrasing, not a hard 90%) |
| Concerned about finding/keeping a job | 42% (up from 37% in 2024) |
| Rate national economy good/excellent | ~25% (down ~25pp from ~50% in 2019; down 3pp YoY) |
| Could cover a $400 emergency with cash | 63% |
| Did not pay all bills in prior month | 16% |
| Skipped medical expenses due to cost | 26% |
| Major unexpected expense in prior year | 59% |
| Used generative AI at work | ~1 in 4 (graduate-degree holders 4x+ more likely than HS-or-less) |

NY Fed Household Debt and Credit, Q1 2026 (released May 12, 2026):

| Indicator | Figure |
| --- | ---: |
| Total household debt | $18.8T (up $4.6T since end-2019)* |
| Mortgage balances | $13.19T |
| Auto loan balances | $1.69T |
| Student loan balances | $1.66T |
| Credit-card balances | $1.25T |
| Debt in some stage of delinquency | 4.8% |
| Student loans 90+ days delinquent | 10.3% (up from 9.6% in Q4 2025) |

\* The "+$4.6T since 2019" comparison rests on the primary NY Fed release; arithmetically consistent with a ~$14.15T end-2019 baseline but single-sourced.

FRED time series (verified via FRED CSV exports):

| Series | Value | Note |
| --- | ---: | --- |
| PSAVERT | 3.0% (May 2026) | Personal saving rate |
| DRCCLACBS | 2.92% (Q1 2026) | Credit-card delinquency, all commercial banks |
| TDSP | 11.164% (Q1 2026) | Household debt-service as % of disposable income |
| UMCSENT | 49.8 (April 2026) | UMich consumer sentiment (label as April; verify freshness at publication) |

K-shaped and labor evidence (added):

- Moody's/Zandi: top 10% of earners ~49.2% of consumer spending (Q2 2025, highest since 1989); top 20% spending +6.5% YoY vs bottom 80% +2.6% (below inflation). **Disputed** (UC Berkeley's Levy argues the methodology overstates the top decile) - attribute and caveat.
- May 2026 labor: unemployment 4.3%, payrolls +172K (concentrated in leisure/hospitality, government, health care); wage growth ~3.4% vs inflation ~3.8% → negative real wages; U-6 ~8.1%.
- BNPL ~$995B global spend (2026); ~43% usage among sub-620 credit scores, ~37% among recently delinquent - "phantom debt" concentrated in the fragile bottom of the K.
- U.S. ad spend projected +9.5% in 2026 (IAB); ~$725B of 2026 AI capex is ultimately underwritten by ad/discretionary revenue - the linchpin connecting consumer health to AI demand.

## 10. ROI Gap / Bubble Discourse (new)

| Item | Figure | Source quality |
| --- | --- | --- |
| Bain | ~$2T of new annual revenue needed by 2030; ~$800B shortfall even after AI cost savings | Bain press release |
| MIT / NANDA | ~95% of enterprise GenAI pilots show no measurable ROI | Fortune / MIT report |
| Michael Burry | Alleges hyperscalers understate depreciation by ~$176B (2026-2028) via 5-6yr GPU useful life vs real 2-3yr | Burry (allegation); CNBC corroborated |
| Nvidia roadmap | Blackwell → Rubin → Feynman annual cadence (Rubin H2 2026; ~1/10 cost-per-token claims) | Medium confidence (vendor/analyst, not a filing) |

## 11. Source Caveats

- SEC XBRL tags are company-specific and occasionally change. The four-company capex sample is not total global AI capex - it excludes Oracle, Tesla/xAI, CoreWeave and other neoclouds, REITs, utilities, private developers, and sovereign projects. A dollar of PP&E is not a dollar of AI-only spending.
- OpenAI and Anthropic valuations and financials are reported private-company data; replace with S-1/prospectus figures when public.
- SpaceX segment financials are sourced through S-1 coverage; parse the direct filing before publication for exact segment lines. The Q1 2026 per-segment splits are medium confidence.
- LBNL 2028 and JLARC "doubling" figures are modeled projections, not measured values.
- Consumer indicators are mixed; the claim is distributional and marginal, not a broad-collapse claim.
- The K-shaped 49.2% spending share and Burry's $176B are disputed/allegations - attribute, do not assert.

## 12. Economic Interpretation Framework

The draft treats AI buildout risk as the interaction of:

- **Capex intensity** - very large up-front physical investment, now partly debt-funded as it exceeds operating cash flow.
- **Utilization risk** - data centers and GPUs need paid workloads at sufficient pricing.
- **Hardware-cycle risk** - accelerators lose economic value faster than buildings, substations, and transmission; an accounting-life vs economic-life gap (Burry critique).
- **Contractual leverage** - leases, capacity reservations, power PPAs, purchase commitments, and non-cancelable orders fix cost even if demand slows.
- **Perimeter and off-balance-sheet leverage** - the center (hyperscalers) is strong, but suppliers, neoclouds, developers, utilities, and private-credit holders are more exposed, and much of the debt has moved into SPVs and non-bank hands.
- **Circular financing** - chip/cloud vendors funding their own customers concentrates the chain's fate on a few labs' unproven monetization.
- **Demand-translation risk** - enterprise AI revenue ultimately links back to consumer spending via advertising, commerce, subscriptions, device cycles, public finance, and small-business budgets.
- **Disclosure risk** - OpenAI, Anthropic, and SpaceX can validate or undermine the economics of the buildout once public investors see detailed financials.

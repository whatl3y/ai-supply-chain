# The AI Supply Chain Risk

*Draft date: June 25, 2026*

There is a risk sitting underneath the AI buildout that is easy to miss if the discussion stays trapped inside model benchmarks, chatbot usage, and quarterly cloud growth.

The risk is not that AI is fake. It is that the physical and financial buildout around AI has grown so large, so fast, and so far ahead of revenue that it now depends on several fragile assumptions holding at once. Chips have to keep arriving. Power has to keep getting built. Capital has to stay cheap enough. Customers have to keep scaling paid usage. And households have to stay healthy enough for the consumer economy to absorb the next layer of AI-enabled products, advertising, subscriptions, devices, and eventually robots.

That is a far more demanding proposition than "AI will be important."

In my view, the core problem is a maturity mismatch. The industry is committing to long-lived physical infrastructure - data centers, substations, transmission lines, gas plants, nuclear restarts, semiconductor capacity, advanced packaging lines, memory supply, specialized buildings - against a revenue story that is still partly experimental, partly circular, and partly dependent on a wealthy slice of the economy continuing to spend while the rest of the consumer base weakens.

Markets have been treating AI as a software adoption curve. The buildout increasingly behaves like an industrial credit cycle. Those two things fail in very different ways.

## The buildout is already large enough to matter

Start with scale, because scale is what turns a technology story into a systemic one.

Across Amazon, Alphabet, Meta, and Microsoft, recent annual cash outlays for property, plant, and productive assets came to roughly $357.5 billion, using each company's own SEC cash-flow tags. In the March 2026 quarter alone, that same four-company sample spent about $129.8 billion. Annualize that quarter and you get a run-rate near $519 billion - and that is before this year's guidance, which points higher still.

Numbers like these have outgrown the phrase "technology budget." They describe a capital-investment wave large enough to move suppliers, utilities, construction labor, credit markets, local politics, and eventually the macro data.

| Company | 2023 / FY2023 | 2024 / FY2024 | 2025 / FY2025 | March 2026 quarter |
| --- | ---: | ---: | ---: | ---: |
| Amazon, productive-asset purchases | $52.7B | $83.0B | $131.8B | $44.2B |
| Alphabet, PP&E purchases | $32.3B | $52.5B | $91.4B | $35.7B |
| Meta, PP&E purchases | $27.0B | $37.3B | $69.7B | $19.0B |
| Microsoft, PP&E purchases | $28.1B | $44.5B | $64.6B | $30.9B |
| **Sample total** | **$140.1B** | **$217.3B** | **$357.5B** | **$129.8B** |

The accounting labels are not identical. Amazon reports "payments to acquire productive assets," the others report property and equipment purchases, and Microsoft runs on a June fiscal year. But the direction does not depend on the label. From 2023 to 2025, Amazon's purchases rose about 150%, Alphabet's about 184%, Meta's about 158%, and Microsoft's about 130%. Microsoft's March 2026 quarter alone ran roughly 84% above the comparable quarter a year earlier.

The forward guidance has only steepened the curve. Heading into 2026, Amazon has pointed to capital investment near $200 billion, Alphabet to roughly $180-190 billion with a promise to "significantly increase" again in 2027, Microsoft to something close to $190 billion, and Meta to a $125-145 billion range that was high enough to knock its own stock lower on the day it was disclosed. Wall Street tallies of total hyperscaler and Big Tech AI spending for 2026 now cluster around $725 billion on the conservative end and above $800 billion once Oracle and the neoclouds are included.

Here is the detail that changes the character of the cycle: in 2026, the four-company group's combined capital spending is on track to exceed its combined operating cash flow. The reassuring story of the past two years - that these firms are simply self-funding investment out of enormous profits - is starting to break down at the margin. When the richest companies in the world begin borrowing to build, the discussion stops being about ambition and starts being about leverage.

And their spending does not stay inside their own walls. Each dollar becomes someone else's backlog, someone else's hiring plan, someone else's interconnection request, someone else's debt-financed data center shell, someone else's multi-year supply commitment. Once an ecosystem this large forms around one demand narrative, the systemic question shifts. It is no longer "Will AI be useful?" It becomes "What happens if useful AI does not monetize fast enough to justify the physical plant being built for it?"

## The Nvidia signal cuts both ways

No company captures the boom better than Nvidia, and none captures the embedded risk more clearly.

In May 2026, Nvidia reported first-quarter fiscal 2027 revenue of $81.6 billion, up 85% from a year earlier. Data Center revenue reached $75.2 billion, up 92%. Data Center compute alone was $60.4 billion, and networking was $14.8 billion, the latter nearly tripling year over year. Management guided the next quarter to roughly $91 billion - while assuming essentially zero data-center compute revenue from China, a reminder of how much policy now sits inside the numbers.

Those results are extraordinary, and they are real. The hyperscaler capex wave is being converted into hard orders for highly specialized equipment, which then radiate outward into memory demand, networking, packaging, and power.

But Nvidia's own filings show the other face of the boom. The company runs a fabless model dependent on foundries such as TSMC and Samsung, memory from SK Hynix, Micron, and Samsung, CoWoS advanced packaging, and contract manufacturers including Hon Hai, Wistron, and Fabrinet. Its supply chain remains mainly concentrated in Asia even as it expands into the United States and Latin America. It discloses long lead times, non-cancelable orders, and deposits and premiums paid to lock in future supply. As of January 25, 2026, Nvidia carried $21.4 billion of inventory - roughly double a year earlier - and $95.2 billion of outstanding inventory-purchase and long-term supply-and-capacity obligations, substantially all coming due through fiscal 2027, alongside a separate $27 billion of multi-year cloud commitments.

That is the shape of the risk. This supply chain cannot flex down quickly if demand expectations change, because it is built through lead-time commitments rather than software downloads.

Nvidia has already lived a small version of the problem. In the first quarter of fiscal 2026, U.S. export licensing on its H20 products for China forced a $4.5 billion charge tied to excess inventory and purchase obligations, with roughly $8 billion of additional H20 revenue foregone. In the same annual report, the company warns plainly that export controls raise the risk of investing in advanced semiconductors, because a product can be restricted by the time it reaches market and leave the company holding excess inventory and obligations. The word the company uses is not "stranded," but that is the concept: a product can be real, demanded, and technically excellent, and still be economically impaired by regulation, geopolitics, timing, or a demand forecast that turns out to be wrong.

## Chips are a bottlenecked system

The chip constraint is usually described as if the industry simply needs more GPUs. That understates it.

An AI accelerator is really a whole stack: leading-edge fabrication, lithography, substrates, advanced packaging, high-bandwidth memory, networking silicon, power delivery, cooling, systems integration, firmware, software, customer qualification, and a data center ready to receive it. If any one layer is constrained, the whole revenue path slows. "More semiconductor capacity" is not the same as "more AI capacity," because mature-node logic, leading-edge logic, packaging, and memory do not arrive on the same timeline.

In 2025 and into 2026, the bottleneck stopped being abstract and started showing up in prices. TSMC's CoWoS advanced packaging - the step that bonds logic and memory into a working accelerator - has been reported fully booked for 2026, with demand for something near a million wafers against a few hundred thousand two years earlier, and packaging prices climbing on the order of 10-20% a year. High-bandwidth memory has been sold out into 2026 and beyond; SK Hynix has said it sold out its entire 2026 HBM supply, and the squeeze spilled into conventional memory, where contract DRAM prices jumped roughly 90% in a single quarter and server DRAM rose 60-70%. Upstream of all of it, ASML, the only maker of EUV lithography machines, reported a record backlog and a chief executive openly conceding that supply will not meet demand.

The effects are now landing on the buyers' own disclosures. Microsoft has attributed billions of dollars of its rising 2026 capital spending to memory and chip-price inflation, even as it says it cannot fulfill a large backlog of demand because it lacks the power to energize the capacity. That single sentence captures the whole problem: chips and power are not parallel constraints, they are sequential ones, and the binding limit keeps moving.

The International Energy Agency's *Energy and AI* report adds one more pressure point. It notes that AI supply chains are complex and globalized, and that gallium is critical to data center supply chains. China accounts for roughly 99% of refined gallium supply, and the IEA estimates that data center gallium demand in 2030 could exceed 10% of today's total supply. Gallium alone does not break the boom. The point is that the supply chain has many single points of stress stacked behind the one visible bottleneck. GPUs are what people see. Behind them sit packaging, memory, substrates, power electronics, transformers, turbines, high-voltage equipment, permitting offices, and interconnection queues.

Markets have been pricing this like a cloud gross-margin story. It is starting to operate like a war for scarce industrial inputs.

## Power is the second bottleneck

If chips are the first constraint, electricity is the second, and it is harder to fix.

Lawrence Berkeley National Laboratory's 2024 U.S. Data Center Energy Usage Report estimated that American data centers consumed about 76 TWh in 2018, or 1.9% of U.S. electricity. By 2023 that had risen to 176 TWh, or 4.4%. For 2028, the lab modeled a range of roughly 325 to 580 TWh - about 6.7% to 12.0% of projected national consumption - implying a load of 74 to 132 gigawatts at 50% average utilization. The IEA's global figure tells the same story at world scale: data center electricity demand roughly doubling to around 945 TWh by 2030.

| Year / scenario | U.S. data center electricity | Share of U.S. electricity |
| --- | ---: | ---: |
| 2018 | 76 TWh | 1.9% |
| 2023 | 176 TWh | 4.4% |
| 2028, low | 325 TWh | 6.7% |
| 2028, high | 580 TWh | 12.0% |

What changed is that efficiency stopped rescuing the grid. In the earlier internet era, gains in server and data center efficiency absorbed most of the growth in workload. LBNL says that dynamic has reversed: efficiency improvements no longer offset the load created by accelerated, AI-class servers.

The deeper issue is tempo. A cloud company can sign a chip order, lease land, and announce a campus far faster than a utility can build transmission, interconnect generation, win local approvals, and harden a grid. Gas turbines have lead times. Transformers have lead times. Transmission permits have lead times. Nuclear runs on decade-scale clocks. Even solar and storage need land, equipment, and interconnection.

The North American Electric Reliability Corporation has been blunt about the squeeze. Its long-term reliability assessment describes most of the bulk power system facing mounting resource-adequacy challenges over the next ten years, with peak-demand and energy-growth forecasts higher than at any point in two decades, and it names data centers, crypto, and AI as large loads that can connect faster than planners can forecast. PJM, the grid that includes Northern Virginia's "Data Center Alley," is the clearest warning case: a ten-year forecast showing summer peak load up about 25,575 MW and winter peak up about 28,410 MW, while only 15.8% of the generation projects in its interconnection queue had reached commercial operation. New supply is arriving more slowly than retirements and demand. (A newer edition of the assessment has since been published; the direction has not improved.)

The colliding timelines have pushed hyperscalers into power deals that look nothing like ordinary procurement. Microsoft contracted with Constellation to restart a unit at Three Mile Island, around 835 MW targeted for 2028. Amazon took up to 1.92 GW from Talen's Susquehanna nuclear plant under a long-term arrangement. Meta signed a 20-year deal for the roughly 1,121 MW Clinton nuclear plant. GE Vernova's gas-turbine backlog has swelled to around 100 GW and is effectively sold out through 2030, with a meaningful share driven by data centers. These are long-duration, take-or-pay-style commitments - the energy analog of Nvidia's non-cancelable orders - and they lock in cost regardless of whether the AI demand that justified them shows up on schedule.

## The grid risk becomes a ratepayer risk

Data centers bring real local benefits: construction jobs, tax base, fiber, grid upgrades, high-value activity. But the benefits and the costs do not always land on the same people.

Virginia's JLARC review is the best case study because Northern Virginia is the largest data center market on earth, holding roughly 13% of global operational capacity and 25% of capacity in the Americas. JLARC found that a typical 250,000-square-foot data center supports about 50 full-time jobs once operating - roughly half of them contractors - even though construction can require up to about 1,500 workers. The construction boom is large; the permanent employment footprint is small relative to the power it draws.

JLARC also concluded that Virginia's unconstrained power demand would roughly double within ten years, with data centers as the main driver, and that even meeting half of that would require substantial new generation and transmission, some of it leaning on technologies like advanced nuclear that are not yet proven at the needed scale. Most important for systemic risk, it warned that data center growth could raise costs for everyone else, estimating that a typical Dominion residential customer could see monthly generation and transmission costs rise by $14 to $37 by 2040 in real dollars. It flagged stranded-infrastructure risk if forecasts miss or facilities close, and financial risk to cooperatives if a large customer stops paying or disputes a bill.

That risk has already begun to show up in market prices rather than projections. PJM's December 2025 capacity auction cleared near its administrative cap of about $329 per megawatt-day - a third consecutive record - for a total cost around $16.4 billion, of which the market monitor attributed roughly $6.5 billion, about 40%, to data centers, much of it for facilities not yet built. The political response is spreading. AEP Ohio won approval for a tariff requiring large data centers to pay for 85% of the capacity they contract whether they use it or not, while Columbus residential bills still rose around $27 a month. By the end of 2025, large-load tariffs of this kind were pending or in place across more than thirty states.

This is the political edge of the buildout. The public will tolerate higher power prices for a factory that employs thousands of local workers. It is far less likely to tolerate higher prices for server farms that employ dozens and serve remote cloud customers. The industry can argue, often correctly, that data centers sign contracts and fund upgrades. But system planning turns on more than average cost allocation. It turns on peak load, timing, local congestion, and who is left holding the bill if the forecast is wrong. That political risk does not belong in a footnote.

## The capex loop is becoming reflexive - and increasingly circular

The buildout runs on a self-reinforcing loop. Hyperscalers spend aggressively because they believe demand will be enormous and because falling behind could be fatal. Suppliers scale commitments because hyperscalers spend. Utilities plan load growth because developers request capacity. Developers finance campuses because cloud demand looks insatiable. Equity markets reward everyone attached to the trade, and strong markets make the whole thing feel validated. The loop holds as long as every participant believes the next layer of demand will arrive.

Reflexive loops do not require fraud to become unstable. They only require a gap between the speed of investment and the speed of monetization.

What is new in this cycle is that the loop has become visibly circular at the level of individual deals. A chipmaker invests equity in a model lab, and the model lab uses the money to buy that chipmaker's chips. A cloud vendor takes a stake in a lab, and the lab commits to spend many times that stake on the vendor's cloud. The clearest example: Nvidia agreed to invest up to $100 billion in OpenAI, deployed as capacity comes online, even as OpenAI is one of the largest buyers of Nvidia silicon. Nvidia's own finance chief described the arrangement candidly, noting that most of the money would flow back to Nvidia. In a parallel move, Microsoft and Nvidia agreed to invest up to $5 billion and $10 billion respectively into Anthropic, around the same time Anthropic committed $30 billion to Microsoft's Azure cloud.

There is a defensible version of this - vendor financing is a normal way to seed demand for expensive, useful infrastructure, and it is not the same thing as sham round-tripping. But the line is thin, and the structure concentrates fate. As Bloomberg put it in mapping the web of "circular" AI deals, if OpenAI cannot pay Oracle, Oracle cannot pay Nvidia, and the most valuable company in the market reprices. The capital, the cloud credits, the customer commitments, and the supplier backlogs have begun validating one another before the end market is demonstrably deep enough to support all of them at mature margins.

## Depreciation is the clock

The capex debate usually fixates on total spending. The more important operating question is utilization, and behind it, depreciation.

A data center earns its keep only if enough customers use it at prices high enough to cover power, cooling, networking, maintenance, software, staffing, financing, depreciation, and the next upgrade cycle. The building's mere existence proves nothing. The same is true of the GPUs inside it. A cluster that is full at premium prices is strategic infrastructure. A cluster that sits half-used after a faster architecture arrives is stranded capital with cooling fans.

Here AI parts company with earlier infrastructure booms. Power plants, transmission, and buildings can have useful lives measured in decades. AI accelerators can have a much shorter economic half-life, because each generation can be meaningfully more efficient per token. Nvidia has signaled an annual product cadence - Blackwell, then Rubin, then Feynman - with each step promising large drops in cost per unit of intelligence. A provider may depreciate hardware over five or six years on paper, but the market can render an older cluster economically second-tier far faster than that.

The accounting choice has become its own controversy. Michael Burry, the investor known for shorting the housing bubble, has argued publicly that hyperscalers are flattering earnings by depreciating GPUs over five to six years when their real useful life is closer to two or three, estimating that this understates depreciation across the major players by roughly $176 billion over 2026 to 2028. The claim is contested, and I treat it as an allegation rather than a settled fact. But the underlying tension is hard to dismiss: if hardware ages faster economically than it does on the balance sheet, reported profitability is borrowing from a future write-down.

That creates a double bind. The shell and the power want long-duration planning. The compute layer wants rapid refresh. While demand compounds, the mismatch is manageable - older capacity slides into cheaper inference, internal workloads, and research. If demand disappoints, the mismatch becomes a margin problem, because the owner still has the building, the lease, the power contract, the depreciation, and the sunk hardware cost while the asset slides down the price curve.

This is why "tokens keep getting cheaper" cuts both ways. Falling inference cost can expand demand, which is genuinely bullish. It can also make recently purchased capacity less profitable if volume does not rise fast enough to offset the price compression. A commodity-style race to cheaper intelligence would be wonderful for users and brutal for owners of expensive, freshly installed infrastructure. The whole boom carries embedded operating leverage: when utilization and pricing are strong, returns look superb; when either weakens, the downside arrives quickly, because the fixed-cost base is already in the ground.

## The memory bet has a technical bear case

To find the most crowded, most one-directional trade inside the whole buildout, look at memory. High-bandwidth memory content per accelerator has climbed from 80 gigabytes on an H100 to 288 gigabytes on today's Blackwell Ultra and Rubin parts, and bandwidth has risen faster still, from about 3.4 terabytes per second to roughly 22. Analyst teardowns now put HBM at something like 40 to 47 percent of a leading accelerator's build cost, and closer to two-thirds once advanced packaging is counted in. Memory has gone from a component to the main event. HBM already throws off roughly a fifth of all DRAM revenue on just a few percent of the bits, and it now consumes close to a fifth of the world's DRAM wafers, a share headed toward a third by 2027, because a gigabyte of HBM eats several times the wafer area of ordinary memory. The market for it is expected to nearly triple from around $35 billion in 2025 toward $100 billion by 2028. SK Hynix, the HBM leader, watched its stock roughly triple in 2025 and its market value cross $1 trillion in 2026, and it posted a 72 percent operating margin early that year, a record for the chip industry, on revenue up nearly 200 percent. All three memory makers are pouring tens of billions into new fabs.

Every dollar of that rests on one assumption: that memory intensity per unit of intelligence keeps climbing, and that token volume compounds on top of it, so HBM demand grows more or less vertically. That is exactly the assumption a wave of architecture and serving infrastructure is being built to break.

Start with the KV cache, the block of memory a model uses to hold a conversation in mind as it generates. It grows with context length and batch size, and on long-context, high-concurrency inference it has become one of the largest consumers of expensive HBM. It is also the thing engineers have attacked hardest. Grouped-query attention, now standard in nearly every open model, already shrinks it four to eight times. DeepSeek's multi-head latent attention compresses it by about 93 percent. vLLM's PagedAttention cut the waste from memory fragmentation from 60-80 percent down to under 4. Lower precision does the same to model weights: production training moved from 16-bit to 8-bit in 2024, and Nvidia's Blackwell chips run inference in 4-bit, each step roughly halving the memory a given model needs. Mixture-of-experts designs activate a sliver of a model per token, 37 billion parameters out of 671 billion in DeepSeek's case, cutting the memory bandwidth each token touches. And a class of architectures that barely existed in production two years ago, the state-space and hybrid models like IBM's Granite 4.0, AI21's Jamba, and Nvidia's Nemotron-H, swap the ever-growing KV cache for a fixed-size state, cutting long-context memory by 70 percent or an order of magnitude. Underneath all of it, memory-system plumbing such as CXL pooling to reclaim stranded DRAM, processing-in-memory, and disaggregated serving that pushes the KV cache onto cheaper DDR and flash is being built specifically to keep data off premium HBM.

None of these is a lab curiosity. They ship in the most-used open models and the standard serving stacks. Individually each is an optimization. Together they are a sustained, well-funded engineering campaign to need less memory per unit of useful output, aimed squarely at the demand curve the fabs are being built against.

The market has already shown how it reacts to a single point on that curve. On January 27, 2025, DeepSeek released a model that matched frontier reasoning at a fraction of the cost, priced near $0.55 and $2.19 per million input and output tokens against roughly $15 and $60 for OpenAI's comparable model, and trained, by its own headline figure, for about $5.6 million in GPU time, using exactly these techniques: latent attention, mixture-of-experts, and 8-bit training. Nvidia fell 17 percent that day and shed $589 billion in market value, the largest one-day loss in market history, and it took the memory-and-AI-supply complex with it, Broadcom off 17 percent and ASML and Micron falling alongside. The training number was misleading. It covered one final run's rented compute, not the roughly $1.6 billion of cluster cost SemiAnalysis later estimated, and Anthropic's Dario Amodei argued the true efficiency gain was far smaller than advertised. But the market did not wait for the footnotes. One credible efficiency surprise repriced the entire memory-adjacent trade in a single session.

That matters more for memory than for almost anything else, because memory is a commodity with a brutal boom-bust history. As recently as 2023, a glut drove the sector into one of its worst routs on record: SK Hynix posted a net margin around negative 28 percent, Samsung cut output by roughly half to defend prices, and Micron's stock had already halved. Memory cycles overshoot in both directions because fabs take years to build and everyone builds to the same forecast at the same time. An efficiency-driven softening in demand does not get absorbed gracefully in a business like that. It arrives as a price crash. And the classic warning sign is already audible: the louder claim in 2026 is that AI has finally broken the cycle, with Micron pointing to $100 billion in booked contracts and analysts declaring the boom-bust pattern dead. That is the sentence every memory cycle produces at its top.

The bull rebuttal is real and deserves to be stated at full strength. It is Jevons paradox, the observation that making something cheaper to use tends to increase how much of it gets used, not reduce it. Satya Nadella made the point the day of the DeepSeek selloff: as AI gets more efficient and accessible, he wrote, its use will skyrocket into a commodity we cannot get enough of. If leaner models make inference dramatically cheaper, operators may serve so much more of it that total memory demand climbs anyway. There is even a twist that cuts against the bear case from the inside: the reasoning models being made cheaper generate enormous chains of intermediate tokens, and those traces are themselves voracious consumers of KV-cache memory, clawing back part of the savings. Mixture-of-experts trims bandwidth per token but keeps every parameter resident, so capacity demand can rise even as streaming falls.

So this is not a forecast that memory demand collapses. It is the same point this piece keeps landing on, applied to the corner of the market where the crowding, the cyclicality, and the valuations are most extreme. The memory names are priced for a demand curve that only bends upward, while a large and capable slice of the industry is being paid to bend it the other way. The market has already demonstrated, once, that it will reprice the whole complex in an afternoon when those two forces meet. In the most cyclical and most concentrated part of the buildout, that asymmetry is the risk.

## Where the leverage actually hides

The largest builders are cash-rich, which has fed a comforting assumption that the AI economy is unlevered. It is not. The leverage has mostly moved to where it is harder to see.

Some of it is explicit debt, and increasingly so. Meta sold $30 billion of bonds in late October 2025, the largest non-merger investment-grade deal on record at the time, and Oracle followed with $25 billion in early 2026. Across 2025, AI-linked issuance ran above $120 billion, and analysts have warned the sector could need on the order of $900 billion of fresh debt in 2026. By late spring of 2026, AI-linked borrowing for the year had reportedly reached roughly $236 billion, several times the prior year's pace.

More of it is migrating off balance sheets entirely. Meta arranged a roughly $30 billion financing for its Louisiana "Hyperion" campus through a special-purpose vehicle backed by Blue Owl and PIMCO, with notes maturing in 2049 and Meta retaining only a minority interest - keeping much of the debt off its own books. Elon Musk's xAI assembled a roughly $20 billion lease-to-own vehicle for GPUs, with Nvidia funding a slice of the very equity used to buy Nvidia chips. JPMorgan has estimated $30 to $40 billion a year of data center securitization flowing into asset-backed and commercial-mortgage-backed markets.

And much of the risk is being deliberately passed to non-banks. Morgan Stanley has been moving AI-loan exposure off its books through significant risk transfers, while warning that the lending may leave banks overexposed to a small group of companies. The buyers of that transferred risk are insurers, pension funds, and private-credit vehicles - the same kind of migration into less-visible, less-regulated hands that preceded earlier credit shocks. The IMF, for its part, has flagged that market concentration now exceeds the dot-com peak, with a handful of stocks making up roughly a third of the S&P 500, while reassuring investors that the surge is "not fuelled by heavy leverage." The off-balance-sheet and private-credit evidence sits in direct tension with that reassurance.

Two names concentrate the danger. Oracle has become the only major hyperscaler funding its buildout substantially with debt, around $100 billion, against a remaining-performance-obligation backlog that ballooned to roughly $638 billion - of which more than half, near $300 billion, traces to a single customer, OpenAI. CoreWeave, the largest of the "neocloud" GPU landlords, carries more than $17 billion of debt, pays something like $2 billion a year in interest, derives the majority of its revenue from one or two customers, and has financed itself partly through loans collateralized by the GPUs themselves. If demand for those GPUs softens, the asset value and the loan backed by it impair at the same moment.

Nvidia's own filings name the dynamic without endorsing it. The company says it has been asked to offer financing arrangements to support customers' and partners' data center buildouts, and that, so far, it has not entered into any. That careful disclaimer is itself the signal: when an ecosystem starts asking its primary supplier for financing, organic demand has stopped being sufficient on its own.

None of this is automatically bad. Infrastructure is routinely financed through long-term contracts and structured debt because the assets are expensive and durable. The problem appears when the contract base rests on optimistic demand. Then the risk does not vanish - it relocates, from the strong center to the weaker perimeter, where it is harder to monitor and faster to break.

## The model labs are the transmission channel

Hyperscalers, chips, power, suppliers, utilities, and consumers form most of the stack. But the model providers now sit at its center, and they deserve to be treated as a distinct risk node.

OpenAI, Anthropic, and the Musk complex of SpaceX and xAI are not simple software licensors. They are demand generators for GPU clusters, power contracts, networking gear, data center campuses, and cloud balance sheets. They are also becoming public-market or near-public-market instruments, which means their valuations can feed directly into index funds, retirement accounts, private-credit structures, employee liquidity, supplier confidence, and the next round of hyperscaler capex. The change that defines 2026 is that these are no longer venture-stage labs. They have become trillion-dollar-scale financial objects.

| Company | Current market signal | Why it matters for systemic risk |
| --- | --- | --- |
| OpenAI | $122B round at an $852B valuation (March 2026); confidential S-1 filed June 8, 2026; banks reportedly target a $1T-plus debut. | Strongest consumer brand and the most visible infrastructure appetite, paired with extreme compute intensity and still-unproven unit economics. |
| Anthropic | $65B Series H at a $965B post-money valuation (May 2026), up from $380B in February; confidential S-1 filed June 1, 2026. | The leading OpenAI challenger in coding and enterprise agents, and proof that frontier labs require enormous, recurring capital and compute. |
| SpaceX / xAI | SpaceX completed a June 12, 2026 IPO, raising about $75B at $135/share for a roughly $1.77T IPO-price valuation and a ~$2.1T first-day close. | The first mega-cap public-market test of the blended AI-plus-space narrative, with AI infrastructure embedded directly in the valuation. |

The loop tightens here. The labs need compute to improve products. Better products justify higher valuations. Higher valuations raise capital and attract talent. More capital funds more compute. More compute supports larger launches, which reinforce the belief that future demand will justify still more infrastructure. The loop can be productive. It can also be circular. The risk is that investor capital, cloud credits, customer commitments, and supplier backlogs keep validating each other ahead of the end market that is supposed to pay for all of it.

## OpenAI is the cleanest stress test

OpenAI is the cleanest test because it has the strongest consumer brand, the clearest enterprise momentum, and the largest infrastructure appetite.

Its structure already shows how financial the story has become. Founded as a nonprofit in 2015, it created a for-profit subsidiary in 2019 and then, on October 28, 2025, restructured the for-profit into OpenAI Group PBC, a public benefit corporation controlled by the OpenAI Foundation. The Foundation holds about 26% of the group, worth roughly $130 billion at the recapitalization, while Microsoft holds about 27%, worth around $135 billion, alongside an incremental $250 billion Azure commitment from OpenAI. This is no longer a startup cap table. It is a multi-constituency capital structure: nonprofit mission control, a strategic cloud partner that is also a major shareholder, employee and investor equity, vast cloud commitments, and now public-market investors waiting in the wings.

Then there is the physical plan. The Stargate project announced an intention to invest $500 billion over four years in U.S. AI infrastructure for OpenAI, beginning with $100 billion deployed immediately, funded by SoftBank, OpenAI, Oracle, and MGX. By late September 2025, the partners were describing something near 8 gigawatts and more than $450 billion already committed. OpenAI is doing far more than selling software; it is helping will a half-trillion-dollar infrastructure program into existence.

The most striking number is the one that sits underneath the valuation. By Sam Altman's own account in late 2025, OpenAI had taken on roughly $1.4 trillion of data center and compute commitments stretched over about eight years and some 30 gigawatts - against annualized revenue of roughly $20 billion. The commitments stack across vendors: about $350 billion with Broadcom, $300 billion with Oracle, $250 billion with Microsoft, up to $100 billion with Nvidia, about $90 billion with AMD, plus Amazon and CoreWeave. A company with $20 billion of recurring revenue has underwritten well over a trillion dollars of forward obligations. That single ratio is the maturity-mismatch thesis expressed in one line.

The financial picture has to carry all of that. Reporting based on leaked financials indicates OpenAI's net loss widened from about $5 billion in 2024 to roughly $38.5 billion in 2025 on around $13 billion of revenue. Those figures need careful handling, because the $38.5 billion net loss is inflated by a one-time, non-cash charge of about $41.5 billion tied to the October restructuring; the underlying operating loss was closer to $21 billion, or roughly 160% of revenue. The often-quoted "260%" is a different ratio - total spending of about $34 billion against $13 billion of revenue, or about 2.6 times. The accounting distinction matters, and getting it wrong would overstate the cash burn. But even on the conservative read, the analytical issue is unavoidable: a frontier lab can post enormous revenue and remain economically fragile if compute, training, inference subsidies, talent, and partner payments rise faster than paid usage.

Price competition is what makes this so dangerous. If OpenAI cuts prices to defend share against Anthropic, Google, Meta, xAI, and open models, the market may cheer user growth while margins move the wrong way. Cheaper tokens grow the market and commoditize the output of very expensive infrastructure at the same time.

The public-market risk is that an IPO drags the hidden economics into daylight. Investors would finally see gross margins, compute commitments, related-party economics, customer concentration, cloud dependence, model amortization, and the loss trajectory. That disclosure could strengthen the bull case if revenue quality is better than skeptics fear. It could also reprice the entire AI supply chain if the economics look more like a subsidized compute pass-through than a software-margin business. OpenAI is more than a company in the cycle; it is a disclosure event waiting to happen.

## Anthropic is the second proof point

Anthropic matters because it shows the OpenAI dynamic is not a one-off.

The company has a genuine product and a clear enterprise wedge in coding, agents, and computer use. Its Claude Opus 4.5 release in November 2025 was positioned squarely around coding workflows, long-horizon agents, and enterprise tasks across the major clouds, and it cut Opus-tier pricing to $5 and $25 per million input and output tokens - down roughly two-thirds from the prior generation. That is exactly the kind of product surface that can justify real revenue, because coding assistants and enterprise agents are not toys if they save time for expensive labor.

But the valuation now needs far more than product-market fit. Anthropic's Series H raised $65 billion at a $965 billion post-money valuation in May 2026, up from $380 billion only three months earlier, and the company filed confidentially for an IPO on June 1, 2026, with a Nasdaq debut targeted for the autumn. That is a staggering re-rating for a company founded in 2021.

The bull case is that Anthropic becomes the enterprise trust layer for AI - safety-first brand, strong coding performance, broad cloud distribution. If agents become the new software interface, Claude could be a core operating layer for businesses. The bear case is that it is running the same economic race as everyone else: funding frontier training, inference, safety research, enterprise support, and talent while competing against better-capitalized rivals and free open models. If capabilities converge and buyers turn price-sensitive, the labs can end up in a contest where the best experience wins share but the compute suppliers capture most of the economics.

Anthropic also illustrates how hidden the supply-chain linkages have become. To secure capacity, it agreed to lease essentially all of xAI's "Colossus 1" facility - more than 300 megawatts and over 220,000 Nvidia GPUs - paying about $1.25 billion a month, roughly $15 billion a year, with the arrangement running toward May 2029. Stacked up, that is north of $40 billion of compute, though the deal carries a 90-day mutual termination clause, so the headline total is a ceiling rather than a guarantee. The counterparty is xAI, now a segment of the newly public SpaceX. Frontier labs are no longer just customers of traditional cloud; they are large counterparties in bespoke, multi-billion-dollar compute agreements with other near-mega-cap infrastructure owners.

That creates a fresh contagion path. While Anthropic's valuation holds, that lease reads as proof of demand. If Anthropic stumbles, or public investors reject its economics, a contract that looked like blue-chip AI revenue can suddenly look like counterparty and utilization risk for the infrastructure owner on the other side. Anthropic's eventual prospectus will reveal whether it resembles a high-margin enterprise software platform, an AI utility, or a compute-heavy lab that needs public capital to keep pace. The distinction is the whole question.

## SpaceX turns the AI dream into public-market collateral

SpaceX is the most important addition to this story because it fuses three narratives that are usually analyzed apart: rockets, satellite internet, and AI infrastructure.

As of late June 2026, the IPO is no longer hypothetical. SpaceX went public on June 12, raising about $75 billion at $135 a share - the largest IPO on record - for an offering valuation near $1.77 trillion, and the stock closed its first day around $160.95, implying roughly $2.1 trillion. The volatility since has been instructive: an intraday high above $225 within days, a slide to the $147 area by June 23, and a level near $154 on June 24. A formerly private aerospace and satellite firm is now a public mega-cap carrying rockets, Starlink, xAI, the X social platform, orbital-compute ambitions, Mars, and Musk's control in a single equity.

The prospectus is why this belongs in an AI supply-chain article. For 2025, recast to include the early-2026 acquisition of xAI, SpaceX reported about $18.7 billion of revenue, up roughly a third, against a net loss near $4.9 billion. Starlink contributed around $11.4 billion. The AI segment generated about $3.2 billion of revenue but lost roughly $1.2 billion in segment adjusted EBITDA and far more on an operating basis - and, most tellingly, the AI segment alone spent about $12.7 billion in capital expenditure, more than the company's space and connectivity segments combined. The company most associated with rockets is now spending like an AI infrastructure firm.

Then there is the addressable-market claim. The S-1 identifies a $28.5 trillion total addressable market excluding China and Russia, of which roughly $26.5 trillion is AI - including some $22.7 trillion of enterprise applications - with connectivity near $1.6 trillion and space around $370 billion. At the IPO price, that valued the company at something like 94 times sales. This is how far the narrative has stretched: SpaceX is not priced on launches, Starlink, and government contracts. It is priced on the possibility that AI infrastructure, orbital data centers, Grok, social distribution through X, chips, humanoid robots, Mars, and space-based compute all become parts of one vast future market.

The governance terms make the speculative edge explicit. Musk held about 85.1% of voting power before the offering, and his compensation milestones read like a manifesto rather than a comp plan: one tranche of a billion shares vesting only if SpaceX reaches a $7.5 trillion market capitalization and establishes a permanent Mars colony of at least a million inhabitants, and a further tranche tied to orbital data centers delivering 100 terawatts of compute a year against market-cap thresholds reaching into the trillions. SpaceX itself describes these milestones as improbable. They are nonetheless now embedded in a public security that sits in index funds and retirement accounts.

Nobody should mistake this for a bet against SpaceX as a company. It has transformed launch economics, and Starlink is a real, growing business. The exposure is that public investors are now underwriting a blended story in which proven infrastructure and speculative future infrastructure are difficult to separate. If the stock trades well, it becomes acquisition currency, collateral, and validation for the entire AI infrastructure trade. If it trades poorly, it becomes the first high-profile case of public markets rejecting a mega-cap AI TAM. Either way, it shapes the context into which OpenAI and Anthropic will list.

SpaceX also shows how the Mars story leaks into present-day capital allocation. A Mars economy may eventually exist; orbital data centers may eventually matter. But today's investors are paying for terrestrial chips, terrestrial power, terrestrial data centers, satellites, rocket development, debt service, and public-company volatility. When a future-civilization narrative is allowed to support a 90-times-sales valuation, the article's core risk turns concrete: distant optionality is being used to finance near-term industrial commitments.

## The weak consumer is the demand-side trap

The boom is usually framed as an enterprise story, which is partly right. The first direct buyers are clouds, labs, governments, and large corporations. But the economy that ultimately has to pay for AI is still consumer-driven, and the connection runs through more channels than it first appears.

Advertising budgets depend on consumer spending and business confidence. E-commerce and cloud workloads depend on transaction volume. Software subscriptions depend on households, small businesses, and enterprises absorbing another monthly bill. Device upgrades depend on discretionary income and credit. Robotics demand eventually depends on households, logistics firms, hospitals, and manufacturers writing big checks. Public-sector AI depends on fiscal room and voter tolerance. A weak consumer can throttle all of it even if the technology keeps improving.

The most direct linkage is advertising. The roughly $725 billion of 2026 AI capital spending by the largest platforms is underwritten, in large part, by advertising and discretionary revenue. U.S. ad spend is projected to grow about 9.5% in 2026, which sounds healthy - but ad budgets are among the first things cut when the consumer who funds them weakens. If the bottom of the income distribution stops spending, advertising and cloud budgets are early casualties, and the capex that those budgets support starts to look exposed.

The K-shaped economy is the crux. The top of the K can keep the boom looking durable far longer than the broad economy can actually support. Higher-income households own more assets, gain more from rising markets, and keep buying premium services. Moody's analysis puts the top 10% of earners at roughly half of all consumer spending - about 49% in 2025, the highest share in decades - with the top 20% growing their spending more than 6% year over year while the bottom 80% grew theirs only about 2.6%, below inflation. That headline figure is disputed; some economists argue the methodology overstates the top decile. But even discounted, it captures a real split: aggregate spending can look fine while the marginal household has almost no room for another bill.

The Federal Reserve's 2025 Survey of Household Economics and Decisionmaking, published in May 2026, shows the strain underneath the average. The share of adults "doing okay or living comfortably" held at 73%, but well-being slipped for young adults, low-income families, and Black adults. Just above nine in ten adults called price increases a concern. Worry about finding or keeping a job rose to 42% from 37% a year earlier. Only about a quarter of adults rated the national economy as good or excellent, down about 25 points from roughly half in 2019. Sixty-three percent said they could cover a $400 emergency with cash; 16% did not pay all of their bills in the prior month; 26% skipped medical care over cost; 59% had faced a major unexpected expense in the past year.

The credit data echo it. The New York Fed reported household debt at $18.8 trillion in the first quarter of 2026, up about $4.6 trillion since the end of 2019, with $13.19 trillion in mortgages, $1.69 trillion in auto loans, $1.66 trillion in student loans, and $1.25 trillion in credit cards. Aggregate delinquency was a contained 4.8%, but student loans 90-plus days delinquent had climbed to 10.3%. The personal saving rate was 3.0% in May 2026, debt-service burdens had risen off pandemic lows to about 11.2% of disposable income, and the University of Michigan's consumer sentiment index sat at 49.8 in April 2026, far below pre-pandemic norms. Newer "phantom" debt compounds the picture: buy-now-pay-later spending is running near a trillion dollars globally, with usage concentrated among lower-credit and recently delinquent borrowers who do not show up cleanly in the official debt totals.

The labor market completes it. Even with unemployment around 4.3% in mid-2026 and payrolls still growing, the gains were narrow - concentrated in a few sectors - and wage growth near 3.4% trailed inflation closer to 3.8%, leaving real wages slightly negative while the broader U-6 underemployment rate sat above 8%.

None of this proves a recession. It does suggest there is limited room for another broad discretionary layer. And many of the most ambitious AI end markets - personal subscriptions, AI devices, humanoid robots, autonomous services, robotaxis, smart-home hardware, AI tutors, premium assistants, ad-funded consumption - all need a household sector that can either spend directly or sustain the businesses funded by its spending. If the consumer weakens, AI demand does not have to vanish. It only has to grow slower than the infrastructure built for it. That gap is the whole risk.

## The robot and Mars narratives are not near-term cash flows

The long-term story has expanded well beyond chatbots and cloud. It now includes personal robots, embodied AI, autonomous factories, AI-designed drugs, AI scientists, defense autonomy, robotaxis, and a Mars economy. Some of it may become real. The mistake is treating distant optionality as if it already supports today's capex intensity.

Personal robots are the clearest example. A household robot that did useful general work would be transformative. But a mass-market robot is far more than a model. It is motors, sensors, batteries, actuators, safety systems, manufacturing yield, warranty reserves, service networks, consumer financing, liability law, insurance, software reliability, and social acceptance. Even with fast-improving intelligence, the physical product cycle can stay slow, costly, and messy for years.

A Mars economy is further still. SpaceX has changed launch economics and may keep doing remarkable things. But a self-sustaining Mars settlement will not pay down 2026 data center depreciation. It is optionality on a distant industrial future, while this year's grid upgrades and GPU clusters need cash flow now.

Froth enters right here. Markets habitually take a plausible twenty-year destination and use it to justify a five-year spending frenzy. Railroads were real. Fiber was real. Smartphones, solar, and shale were real. Every one of them still produced cycles, overbuilds, bankruptcies, margin compression, and stranded capital. AI can be entirely real and still pass through a brutal investment-digestion period.

## How the loop breaks

The loop does not need a single dramatic failure. It can come apart through a sequence of smaller frictions.

The first is power. Interconnection delays, transmission bottlenecks, equipment shortages, local opposition, water limits, and rising electricity prices slow projects or raise their cost. Developers pay more for power certainty, utilities seek rate recovery, and households push back.

The second is chips. While packaging, HBM, substrates, and leading-edge capacity stay tight, customers over-order to secure supply. If the cycle turns, the over-ordering becomes excess inventory, and suppliers absorb lower utilization, renegotiated commitments, and write-downs.

The third is enterprise ROI. Most companies will use AI; not every use case clears the bar of premium compute spending. A widely cited MIT study found that around 95% of enterprise generative-AI pilots showed no measurable return. When CFOs start demanding proof of payback, workloads turn price-sensitive, experiments get cut, and inference keeps growing while pricing falls. The capacity is still there; the margin profile changes.

The fourth is the consumer, through the channels already described - advertising, e-commerce, subscriptions, devices, discretionary services, and small-business budgets.

The fifth is capital markets. As long as AI-linked equities trade at high multiples, capex feels validated. If multiples compress, boards turn disciplined, and every announced data center gets measured against free cash flow, depreciation, energy cost, utilization, and actual customer commitments. The spending that looked visionary gets reframed as excess. Bain & Company has estimated that the industry needs roughly $2 trillion of new annual revenue by 2030 to justify the compute being planned, and projects something like an $800 billion shortfall even after accounting for AI-driven cost savings. That gap is the arithmetic version of this friction.

The sixth is politics. Communities that welcomed data centers for tax revenue can sour if power bills climb, water gets scarce, or the job count looks small against the burden. Tax incentives get harder to defend. Rate cases get contested. Permits slow.

No single friction is fatal. Together, they form the risk stack, and they tend to arrive in clusters because they share the same trigger: a pause in the belief that the next layer of demand is guaranteed.

## What makes this systemic

The word "systemic" should be used carefully. This is not a claim that AI data centers are the subprime mortgages of 2007. The systemic element is broader and more industrial than a single bad asset class.

AI capex now ties together mega-cap equity valuations, model-lab IPO valuations, semiconductor revenue, Asian foundry and packaging capacity, memory pricing, U.S. power planning, utility rate bases, data center credit, construction employment, energy policy, export controls, corporate software budgets, advertising demand, and household balance sheets. A slowdown would not stay neatly inside one line item.

If demand disappoints, the first effect is likely a market repricing: lower multiples for AI beneficiaries, harder scrutiny of capex, weaker appetite for speculative developers, and tougher questions for OpenAI, Anthropic, and SpaceX. Then it would surface in supplier orders, equipment backlogs, memory pricing, construction starts, power-project timing, and hiring. Utilities and local governments that planned around data center load would face awkward questions about who pays for half-built infrastructure. And because so much of the financing has moved into private credit, bonds, and off-balance-sheet vehicles held by insurers and pension funds, the losses would not all sit with the companies whose names are on the buildings.

The biggest hyperscalers can absorb a great deal. Amazon, Microsoft, Alphabet, and Meta are not fragile. But their suppliers, developers, utilities, lenders, and capital-market satellites are less resilient - and, increasingly, more leveraged. The fragility does not come from a weak center. It comes from the fact that a few cash-rich companies have become the demand signal for an entire industrial expansion, so when a handful of actors coordinate the expectations of a much larger ecosystem, their eventual discipline can open a sudden air pocket for everyone beneath them.

## The counterargument is serious

The strongest counterargument is that the capex is rational, and it deserves a fair hearing.

Usage is growing fast. Coding assistants already pay for themselves in many shops. Enterprises are folding AI into support, security, analytics, software, marketing, and operations. Governments want sovereign AI. Drug companies, manufacturers, banks, and retailers are experimenting because the upside is large. Inference demand can keep growing even if training growth slows. Cheaper intelligence can expand the market faster than it compresses price. The hyperscalers have strong balance sheets and deep operating cash flow. Power can be built. Efficiency can keep improving. Robotics and embodied AI may eventually create demand that dwarfs everything visible today.

All of that is plausible, and some of it is already happening.

But none of it eliminates cycle risk. The best technologies often create the most dangerous investment cycles precisely because participants can point to genuine progress while overbuilding around it. The internet was real in 1999. Fiber was useful in 2001. Housing demand was real in 2006. Shale changed energy markets. Solar and batteries are remaking the grid. Not one of those truths prevented overinvestment, mistimed capital, credit losses, excess inventory, or stranded assets. The question is not whether AI is important. It is whether this specific physical buildout is correctly sized, timed, financed, powered, and monetized. That question is still open.

## There is no way to time this, but the direction is clear

I want to be precise about what this argument is and what it is not. It is not a prediction that something breaks next quarter, or even next year. Manias are notoriously hard to time, and they tend to run hotter and longer than skeptics expect. One breakthrough model, one genuinely profitable agent product, a couple of strong cloud-earnings quarters, or a fresh wave of cheap capital can each re-extend the runway and make every doubter look early for a while. In markets, being early is almost impossible to distinguish from being wrong, and I have no special insight into the date.

What I do have a view on is direction. The constraints in this piece do not resolve themselves by waiting; they compound. Non-cancelable orders still come due. Depreciation still runs on its own clock. Power still takes years to build. The roughly $1.4 trillion of compute commitments stacked against about $20 billion of revenue does not shrink because everyone looks away. Capex that already runs ahead of operating cash flow has to be funded by something. A stretched consumer does not quietly re-leverage. Herbert Stein's old line still applies: if something cannot go on forever, it will stop. What the constraints change is the question, from "if" to "when and how."

The uncomfortable part is that the difficulty of timing it is exactly what makes it dangerous. Because nobody can point to the date, every participant assumes there is still road left: one more capex cycle, one more funding round, one more year of pulling demand forward. That shared assumption is what lets the buildout overshoot in the first place. The overshoot and the unpredictability are the same phenomenon, not two separate ones.

So I am not watching the calendar. I am watching the sequence. When the turn comes, it probably will not arrive as a single headline. It will look like a cluster of the frictions already described landing close together: a hyperscaler trimming capex guidance, the first model-lab prospectus exposing real gross margins, a data center developer or neocloud that cannot refinance, a ratepayer revolt that kills a tax incentive, a run of CFOs asking for proof of payback. Any one of those is noise. Several at once is the signal. The reason to name the risk now, while the date is still unknowable, is simple: by the time it is knowable, the positioning is already done.

## Scenarios

The next few years probably resolve into one of three broad paths.

| Scenario | What happens | System impact |
| --- | --- | --- |
| Soft landing | Demand keeps rising, power and chip supply expand, efficiency improves, enterprise use cases monetize, and capex growth slows without a crash. | Valuations hold, suppliers digest capacity, utilities build into real load, and AI settles into a normal infrastructure category. |
| Digestion cycle | AI stays useful, but near-term monetization lags the buildout. Capex slows, cloud pricing pressure rises, lab IPOs force harder disclosure, projects get delayed, and suppliers manage inventory and commitment risk. | Multiples compress, construction and equipment demand cool, weaker developers and neoclouds struggle, and ratepayer fights intensify in high-growth regions. |
| Hard stop | Consumer weakness, enterprise budget cuts, power bottlenecks, export shocks, disappointing OpenAI or Anthropic disclosures, SpaceX volatility, or a credit-market freeze hit together. Demand still exists, but the system is overcommitted. | Supplier write-downs, stranded assets, utility cost disputes, sharp capex cuts, private-credit losses, layoffs, and contagion across AI-linked equities and debt. |

My base case is not collapse. It is that the market underprices the middle path. A digestion cycle is less dramatic than a bursting bubble and far more likely than a clean exponential takeoff, which makes it easy to dismiss and easy to be unprepared for. The danger is a long air pocket: too much infrastructure for the realized pace of demand, too much power planning for uncertain load, too much supplier and credit commitment for an export-control-heavy world, and too much equity value resting on the assumption that every layer of the stack scales smoothly at once.

## Conclusion

The AI buildout is one of the most important economic stories in the world. It may also be one of the most fragile, and the fragility has nothing to do with AI being useless.

It comes from the distance between the long-term dream and the near-term commitment. OpenAI, Anthropic, and SpaceX may turn out to be foundational companies of the next economy. Personal robots, autonomous factories, AI scientists, and even a Mars economy may be part of the long arc. But the bills arriving now are for GPUs, land, substations, transformers, gas plants, nuclear restarts, transmission, water, cooling, construction labor, advanced packaging, high-bandwidth memory, and a decade of non-cancelable capacity. Those bills need cash flows, and cash flows need a customer who can pay.

In a K-shaped economy, the top of the distribution can sustain a powerful boom for a long time. Wealthy households spend, mega-caps invest, markets reward the winners, cloud customers experiment, suppliers expand, and politicians welcome the construction. The whole system can look self-confirming right up until it isn't. If the broad consumer weakens, the demand chain narrows: advertising slows, subscription fatigue sets in, device upgrades stretch out, small businesses trim software seats, enterprises demand ROI, capital markets ask harder questions, utilities face ratepayer anger, and suppliers rediscover that long lead-time commitments cut both ways.

That is the AI supply chain risk. The future may still belong to AI. But the path from here to there runs through chips, power, households, credit, politics, and time - and markets are currently behaving as though all of those constraints will bend around the narrative. History suggests it is usually the narrative that has to bend around the constraints.

## Source Notes

The following sources informed this draft and should be refreshed again immediately before publication. Figures dated in 2026 were verified against live sources as of June 25, 2026; where a claim rests on secondary coverage rather than a primary filing, that is noted in the data appendix.

**Hyperscaler capex (SEC XBRL company facts, cash-flow basis)**
- Amazon: https://data.sec.gov/api/xbrl/companyconcept/CIK0001018724/us-gaap/PaymentsToAcquireProductiveAssets.json
- Alphabet: https://data.sec.gov/api/xbrl/companyconcept/CIK0001652044/us-gaap/PaymentsToAcquirePropertyPlantAndEquipment.json
- Meta: https://data.sec.gov/api/xbrl/companyconcept/CIK0001326801/us-gaap/PaymentsToAcquirePropertyPlantAndEquipment.json
- Microsoft: https://data.sec.gov/api/xbrl/companyconcept/CIK0000789019/us-gaap/PaymentsToAcquirePropertyPlantAndEquipment.json
- 2026 guidance: https://www.cnbc.com/2026/04/29/alphabet-googl-q1-2026-earnings.html ; https://www.cnbc.com/2026/04/29/microsoft-msft-q3-earnings-report-2026.html ; https://fortune.com/2026/04/29/meta-zuckerberg-145-billion-ai-spending-roi/
- Aggregate capex and funding: https://wolfstreet.com/2026/02/07/amzn-goog-msft-meta-orcl-plan-700-billion-in-largely-ai-related-capex-in-2026-heres-where-the-cash-comes-from/

**Nvidia and semiconductors**
- Q1 FY2027 results: https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-first-quarter-fiscal-2027
- FY2026 Form 10-K (supply chain, inventory, $95.2B obligations, H20 charge, financing language): https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
- Nvidia-OpenAI investment: https://www.cnbc.com/2025/09/22/nvidia-openai-data-center.html
- TSMC CoWoS: https://www.trendforce.com/news/2025/12/08/news-tsmcs-cowos-l-s-reportedly-fully-booked-osat-partners-step-up-with-ases-cowop-in-focus/
- HBM / DRAM pricing: https://www.trendforce.com/news/2026/01/06/news-samsung-sk-reportedly-hike-server-dram-prices-60-70-google-microsoft-in-the-queue/
- ASML backlog: https://futurumgroup.com/insights/asml-q4-fy-2025-earnings-record-orders-capacity-execution-in-focus/

**Memory efficiency and the memory-names bear case**
- HBM content per GPU (H100 to Rubin) and BOM cost share: https://developer.nvidia.com/blog/inside-nvidia-blackwell-ultra-the-chip-powering-the-ai-factory-era/ ; https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/ ; https://epoch.ai/data-insights/b200-cost-breakdown
- HBM revenue/wafer share, $35B to $100B TAM, and memory capex: https://www.trendforce.com/presscenter/news/20260602-13074.html ; https://news.skhynix.com/2026-market-outlook-focus-on-the-hbm-led-memory-supercycle/ ; https://www.trendforce.com/presscenter/news/20251113-12780.html
- SK Hynix Q1 2026 margins and $1T market cap: https://www.cnbc.com/2026/04/23/sk-hynix-earnings-ai-memory-shortage-hbm-demand.html ; https://www.cnbc.com/2026/05/27/sk-hynix-ai-memory-rally-valuations-chip-demand.html
- KV-cache compression (MLA, GQA, PagedAttention): https://arxiv.org/abs/2405.04434 ; https://arxiv.org/abs/2305.13245 ; https://arxiv.org/abs/2309.06180
- Low precision (FP8 training, NVFP4): https://arxiv.org/abs/2412.19437 ; https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/
- Sub-quadratic / hybrid models (Mamba, Jamba, Granite 4.0, Nemotron-H): https://arxiv.org/abs/2405.21060 ; https://arxiv.org/abs/2408.12570 ; https://www.infoq.com/news/2025/11/ibm-granite-mamba2-enterprise/ ; https://research.nvidia.com/labs/adlr/nemotronh/
- Memory-system infra (CXL 4.0, PIM, disaggregated serving): https://www.businesswire.com/news/home/20251118275848/en/CXL-Consortium-Releases-the-Compute-Express-Link-4.0-Specification-Increasing-Speed-and-Bandwidth ; https://news.samsung.com/us/samsung-hbm-pim-in-memory-processing-wider-range-applications/ ; https://developer.nvidia.com/blog/introducing-nvidia-dynamo-a-low-latency-distributed-inference-framework-for-scaling-reasoning-ai-models/
- DeepSeek repricing (Jan 27, 2025), R1 pricing, and cost skepticism: https://www.cnbc.com/2025/01/27/nvidia-sheds-almost-600-billion-in-market-cap-biggest-drop-ever.html ; https://api-docs.deepseek.com/news/news250120 ; https://newsletter.semianalysis.com/p/deepseek-debates
- Jevons-paradox rebuttal (Nadella): https://fortune.com/2025/01/27/microsoft-ceo-satya-nadella-deepseek-optimism-jevons-paradox/
- Memory cyclicality (2023 downturn) and Morgan Stanley "Winter Looms": https://www.prnewswire.com/news-releases/sk-hynix-reports-financial-results-for-2023-4q23-302043921.html ; https://www.kedglobal.com/korean-chipmakers/newsView/ked202409190005

**Model providers**
- OpenAI round and valuation: https://www.bloomberg.com/news/articles/2026-03-31/openai-valued-at-852-billion-after-completing-122-billion-round
- OpenAI confidential S-1: https://www.cnbc.com/2026/06/08/openai-confidentially-files-for-ipo-prepping-wall-street-for-ai-debut.html
- OpenAI financials (leaked): https://www.wheresyoured.at/exclusive-openai-financials/
- OpenAI restructuring: https://www.cnbc.com/2025/10/28/open-ai-for-profit-microsoft.html
- OpenAI compute commitments (~$1.4T): https://techcrunch.com/2025/11/06/sam-altman-says-openai-has-20b-arr-and-about-1-4-trillion-in-data-center-commitments/
- Stargate: https://openai.com/index/announcing-the-stargate-project/
- Anthropic Series H: https://www.anthropic.com/news/series-h
- Anthropic IPO filing: https://techcrunch.com/2026/05/28/anthropic-raises-65-billion-nears-1t-valuation-ahead-of-ipo/
- Claude Opus 4.5: https://www.anthropic.com/news/claude-opus-4-5
- Microsoft / Nvidia / Anthropic partnerships: https://blogs.microsoft.com/blog/2025/11/18/microsoft-nvidia-and-anthropic-announce-strategic-partnerships/
- Anthropic-xAI Colossus lease: https://techcrunch.com/2026/05/20/anthropic-will-pay-xai-1-25-billion-per-month-for-compute/
- SpaceX IPO: https://www.cnbc.com/2026/06/12/spacex-ipo-spcx-live-updates.html
- SpaceX price action: https://www.tradingview.com/symbols/NASDAQ-SPCX/
- SpaceX S-1 financials: https://fortune.com/2026/05/20/spacex-finally-files-ipo-prospectus-reveals-revenue-is-up-but-losses-are-too/
- SpaceX TAM and valuation: https://fortune.com/2026/05/20/spacex-ipo-filing-s1-total-addressable-market-make-life-multiplanetary/
- Musk control and comp milestones: https://fortune.com/2026/06/22/elon-musk-billion-shares-spacex-settle-million-humans-mars-colony/

**Data-center finance, private credit, and circular deals**
- Meta Hyperion SPV: https://www.datacenterdynamics.com/en/news/meta-secures-30bn-blue-owl-finance-package-for-louisiana-data-center-report/
- Morgan Stanley risk transfers: https://fortune.com/2025/12/04/morgan-stanley-significant-risk-transfer-loans-data-center-ai-infrastructure-exposure/
- Oracle RPO and OpenAI concentration: https://www.datacenterdynamics.com/en/news/oracle-has-455bn-in-remaining-performance-obligations-at-end-of-q1-2026/
- CoreWeave: https://sacra.com/c/coreweave/
- AI bond binge: https://www.cnbc.com/2026/02/23/big-techs-ai-bond-binge-shatters-unspoken-contract-with-investors.html
- AI-linked borrowing scale: https://www.insurancejournal.com/news/international/2026/02/03/856623.htm
- Bloomberg circular deals: https://www.bloomberg.com/graphics/2026-ai-circular-deals/

**Bubble / ROI-gap discourse**
- Bain $2T revenue gap: https://www.bain.com/about/media-center/press-releases/20252/$2-trillion-in-new-revenue-needed-to-fund-ais-scaling-trend---bain--companys-6th-annual-global-technology-report/
- MIT/NANDA pilot study: https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/
- Michael Burry depreciation critique: https://www.cnbc.com/2025/11/11/big-short-investor-michael-burry-accuses-ai-hyperscalers-of-artificially-boosting-earnings.html
- IMF concentration warning: https://www.irishtimes.com/business/2025/10/14/stock-market-concentration-risk-now-higher-than-dot-com-bubble-period-imf-warns/

**Power, grid, and local cost**
- LBNL 2024 Data Center Energy Usage Report: https://eta-publications.lbl.gov/sites/default/files/2024-12/lbnl-2024-united-states-data-center-energy-usage-report_1.pdf
- IEA Energy and AI: https://www.iea.org/reports/energy-and-ai/executive-summary
- NERC Long-Term Reliability Assessment (2024; 2025 edition now also available): https://www.nerc.com/globalassets/our-work/assessments/2024-ltra_corrected_july_2025.pdf
- Virginia JLARC Data Centers report: https://jlarc.virginia.gov/pdfs/reports/Rpt598-2.pdf
- PJM capacity auction: https://www.utilitydive.com/news/data-centers-pjm-capacity-auction/808951/
- Ohio/AEP ratepayer impact: https://ohiocapitaljournal.com/2025/12/11/energy-market-watchers-see-ohio-electric-bills-rising-as-data-center-demand-continues/
- Large-load tariffs: https://www.euci.com/utilities-adopt-large-load-tariffs-to-cope-with-the-costs-and-power-demands-of-data-centers/
- Hyperscaler nuclear deals: https://www.datacenterfrontier.com/energy/article/55239739/data-center-nuclear-power-update-microsoft-constellation-aws-talen-meta
- GE Vernova gas-turbine backlog: https://www.utilitydive.com/news/ge-vernova-gas-turbine-investor/807662/

**Consumer and the K-shaped economy**
- Fed SHED 2025: https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-executive-summary.htm ; https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-overall-financial-well-being.htm
- NY Fed Household Debt and Credit, Q1 2026: https://www.newyorkfed.org/newsevents/news/research/2026/20260512
- FRED series: https://fred.stlouisfed.org/series/PSAVERT ; https://fred.stlouisfed.org/series/DRCCLACBS ; https://fred.stlouisfed.org/series/TDSP ; https://fred.stlouisfed.org/series/UMCSENT
- K-shaped spending (Moody's / Zandi, disputed): https://thehill.com/business/5935025-moodys-mark-zandi-economy-k-shape/
- Labor market: https://www.bls.gov/news.release/empsit.nr0.htm
- BNPL / phantom debt: https://www.richmondfed.org/publications/research/economic_brief/2026/eb_26-05
- U.S. ad-spend outlook: https://www.iab.com/news/outlook-study-forecasts-9-5-growth-in-u-s-ad-spend/

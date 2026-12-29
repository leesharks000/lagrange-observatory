# The first lunar product: commissioned inquiry
EA-LUNAR-COMPUTE-PILOT-01 · v0.2 · 2026-12-29 · Companion to EA-LUNAR-COMPUTE-01 v0.3 · every figure recomputed and every source re-verified (Appendix)
Lee Sharks / University Moon Base Media Lab — development memorandum; proposed experiments and business hypotheses, no flight procurement or empirical results.

## 1. What someone would pay for
A scientific commission is the smallest independently useful unit of the Moon computer. An investigator specifies a question and constraints, and receives a reproducible observation, a documented negative result, or a measured limitation. The same instrument can be commissioned again by a different investigator. The product is not model access alone, nor a promise to survive catastrophe. It is **access to a material capacity to investigate**.

There is an existing procurement analogue: NASA's CLPS program purchases commercial payload delivery and related services and allows providers to sell capacity such as mass, power and data transmission. NASA's EO-1 Autonomous Sciencecraft Experiment demonstrated autonomous onboard collection and downlink selection. Those precedents support the service category and components, not the existence of this proposed Moon intelligence or its commercial viability.

The economic barrier is independent payload duplication. Putting one instrument on the Moon for each research question makes every question carry its own launch/integration, power, calibration and operations costs. A shared facility attempts to amortize those costs, with each successive commission paying for incremental time and contributing to a reusable scientific memory. The proposed service is a lunar experimental facility, not an Earth cloud server with higher latency.

## 2. A product that can exist before flight
**Lunar Inquiry Laboratory — Ground Edition**: a reproducible workspace for lunar datasets, instrument-constrained research and materials-qualification commissions. Begin with public data plus a terrestrial instrument/simulant partner only when available. No claim that the ground edition generates new lunar observations. The first paid deliverable could be a commissioned scientific data audit, validated reproducible analysis, or independent experimental design for a lunar payload, with declared provenance and limits. The fee pays for work, not exclusive ownership of a public dataset. Real customer willingness to pay is untested.

Candidate early customers: lunar payload developers planning sampling/operations; university planetary researchers needing data processing, reproducibility, hardware-in-loop or experiment support; materials labs studying simulants; funders evaluating reuse of instruments. Demonstrate a cost saving or question otherwise difficult to answer before presenting a paid service. No customers or partners have been contacted. Avoid promising the ground product only because a later space mission is exciting.

## 3. PILOT-01A — ground replay, observation selection
Primary corpus: NASA PDS LRO Diviner Gridded Data Records (thermal and reflected radiation, mineralogy and temperature channels). This is mapped historical data, not raw live instrument acquisition. Use a recorded replay of eligible tiles/observations as a proxy for communication-constrained operations; use PDS masks, geometry, calibration documentation and actual data availability. No results yet.

Task: identify candidate unusual thermal trajectories or mineralogical/thermal combinations, and determine which observations should be sent to a researcher within a fixed data budget. The result is an inspection list with data/uncertainty and reproducible selection history, not a new geological interpretation unless checked.

Design before execution:
- Freeze dataset URLs/product IDs, data versions, downloaded file hashes, quality masks, consent/license as applicable; spatial block holdout, avoid repeated overlapping cells in development and test; define reference target with blind domain review. Distinguish natural geological variation, artifacts/missingness and deliberately inserted synthetic positives. Synthetic anomalies are a separate diagnostic, not evidence of lunar discoveries.
- Test uniform random, fixed grid/coverage, deterministic domain-rule, and adaptive uncertainty/event-score schedules under equal byte allocation. Ground analog only; observed historical data cannot demonstrate in-flight resource performance.
- Reserve independently chosen random raw observations for discovery and negative audits; the selector has no power to erase the audit quota. Archive full local replay data for assessment; flight retention constraints a separate engineering parameter.
- Track held-out recall at fixed budget, false-positive burden, spatial coverage, recall by terrain/observation stratum, bytes transferred, reproducibility, energy and time only when actually measured. No accuracy results without labels; record remaining ambiguity, not an invented truth set.
- Research agent must return a proposed protocol and decision trace; a deterministic scheduler enforces quotas. Human approval for scientific scope and real hardware actions. No unbounded autonomous experimentation.

### Worked transport envelope (assumptions, not mission specification)
Assume 10,000 observations, 1 MB each, total 10 GB decimal. Budget 10% of raw data (1 GB). Allocate 800 observations (800 MB) to scored selection and 200 observations (200 MB) to random audit, selected without replacement from the remainder. Ignore headers/checksums here; real link budgets reserve overhead. At 1 Mbit/s continuous net goodput the full replay takes 80,000 s (~22.2 h). The **transmitted budget** — the whole 1 GB, scored selection plus random audit — takes 8,000 s (~2.22 h); the scored selection alone (800 MB) takes 6,400 s (~1.78 h). An earlier version labelled the 8,000 s figure the “selected set”, which reads as the 800 MB and is corrected here. At 25% link availability the full replay and the transmitted budget take ~88.9 h and ~8.9 h respectively. This is not a predicted lunar link speed.

For an unrecognized class present in 1% of the remaining observations, an independent 200-draw audit has approximate chance 1−.99^200 = 86.6% of seeing at least one; at 0.1% it is ~18.1%. Use exact hypergeometric probability for finite populations and spatial clustering. Thus a random reserve is useful but NOT a guarantee against rare discovery loss. Increase reserve or preserve/revisit full data if mission risks warrant. Record negative results and missed events. The first product sells knowing what can be compressed without destroying the research question; it also reports what cannot be safely compressed.

## 4. PILOT-01B — material experiment (with)
When a terrestrial lab is available, commission a baseline fused silica vs one characterized lunar-regolith simulant sample series for optical inscription/readout. Specify composition, glass preparation, energy budget, geometry, encoding and blind readout; compare optical clarity, raw bit-error, error-corrected recovery, cycle durability and cost per verified bit. Include deliberately failed or opaque samples and uncertainties. NASA JSC's simulant lab provides a documented analogue and source of characterization, not a committed partner. Do not promise high-density inscribed regolith unless demonstrated.

The output of a commission contains manifest, protocol, evidence ledger, failure records and a repeatable capsule. Artifacts are independently exportable and mirrorable; author and test operator are attributed. If a sample exhibits a useful transformation rather than archival memory, test against a digital baseline under total system energy including read/write conversion. No self-improvement claim until demonstrated.

## 5. Economics and threshold to fly
The Astrobotic payload user's guide hosted by NASA (Version 5.0, August 2021) lists $1,200,000/kg surface delivery and $4,500,000/kg rover delivery. These are advertised service benchmarks, not quotes — but they are not merely historical either: the same $1.2M/kg surface figure is still published on the provider's own lander page as of 29 December 2026, for both the Griffin and Peregrine landers, alongside $300,000/kg to lunar orbit and allocations of 1.0 W/kg and 10 kbps/kg. To see the order of magnitude, 3/10/25 kg at the historical surface benchmark implies $3.6M/$12M/$30M for delivery alone as defined in that guide; not a mission estimate, nor necessarily marginal costing for an integrated payload. Do not double-count included launch/integration and operations in a real quote. Flight-qualified hardware, mission-specific interfaces, science operations, redundancy and applicable additional requirements need separate verification.

An illustrative shared-instrument accounting model: let D be all nonrecurring delivered-facility cost, C the incremental cost of a completed commission, N the number of *completed* commissions (not reservations), T the required recovery horizon. Average cost D/N + C, plus maintenance and ongoing common costs allocated consistently. For illustrative D=$12M and N=100, 500, 1,000 completed commissions across the life, the amortized D is $120k, $24k, $12k each respectively. This is arithmetic, not a proposed fee, forecast, or expected throughput. Demand, lifespan, power, uptime and failure probability may make even 100 impossible on the first payload. A single short demonstration is not a self-financing platform.

A viable funding sequence:
1. Sell/use or grant-fund ground deliverables; measure time/cost/quality, repeat inquiries, actual payment and demand for novel observations.
2. Demonstrate analysis agent and bench protocol; show which information cannot be obtained equivalently on Earth and why it matters.
3. Seek sponsored instrument time or hosted payload access first. Start with a small instrument whose outputs can be meaningful within one available mission window; not a guaranteed lunar-night-surviving installation.
4. Seek longer-duration shared facility only with a power, thermal, radiation, communication and maintenance budget; confirmed purchaser demand; verified opportunity cost vs existing mission providers. Establish open interface standards and downstream rights.
5. Move from imported to lunar-fabricated media/component once a controlled comparison supports the transition. Native dynamics is a later research threshold.

A Moon computer that has paid for and retained its instruments can become increasingly valuable without requiring each generation of hardware or intelligence to start from nothing. That is the testable economic counterpart to substrate-differentiated intelligence. It is also conditional on sustained facility access, not a claim that lunar costs automatically decline.

## 6. The constitutive principle
The archive on Earth demonstrates why provenance-preserving memory and an interface permitting further inquiry are part of the machine, not decoration. PER and the current homonym disambiguation are separate work being prepared by Claude; this memo does not incorporate or prejudge their findings. A lunar system must preserve roles: source, author, machine transformation, observation, interpretation, and later correction. Results and source lineage can be carried in independent, versioned records; cryptographic commitments establish consistency with a record, not the truth of its claims. No lunar project should erect its own unchallengeable authority over its materials.

## Appendix. Source and figure ledger

All sources re-resolved 29 December 2026. Figures are recomputed from their stated inputs, not carried forward.

### A. Recomputed figures

| Claim | Inputs | Recomputed | Stated |
|---|---|---:|---:|
| Total replay volume | 10,000 observations × 1 MB | 10 GB decimal | 10 GB |
| Transmitted budget | 10% of raw = 800 scored + 200 audit | 1,000 obs / 1 GB | 1 GB |
| Full replay at 1 Mbit/s | 8 × 10¹⁰ bit ÷ 10⁶ bit/s | 80,000 s = 22.22 h | 22.2 h |
| Transmitted budget at 1 Mbit/s | 8 × 10⁹ bit ÷ 10⁶ bit/s | 8,000 s = 2.22 h | 2.22 h |
| Scored selection alone (800 MB) | 6.4 × 10⁹ bit ÷ 10⁶ bit/s | 6,400 s = 1.78 h | **was mislabelled; now stated** |
| Full replay, 25% availability | 80,000 s ÷ 0.25 | 88.89 h | 88.9 h |
| Budget, 25% availability | 8,000 s ÷ 0.25 | 8.89 h | 8.9 h |
| P(≥1 hit), 1% prevalence, 200 draws | 1 − 0.99²⁰⁰ | 86.60% | 86.6% |
| P(≥1 hit), 0.1% prevalence, 200 draws | 1 − 0.999²⁰⁰ | 18.14% | 18.1% |
| Delivery at historical benchmark | 3 / 10 / 25 kg × $1.2M/kg | $3.6M / $12M / $30M | same |
| Amortized nonrecurring cost | $12M ÷ 100 / 500 / 1,000 | $120k / $24k / $12k | same |

The binomial figures assume independent draws. For a finite population with spatial clustering the exact hypergeometric probability is lower, and the body already says so; the stated percentages are therefore an **upper bound** on the chance of catching a rare class, not an estimate of it.

### B. Sources, and what each does not establish

| Source | Verified as | What it does not establish |
|---|---|---|
| NASA, Commercial Lunar Payload Services | A NASA procurement program for commercial payload delivery, under which providers may sell capacity such as mass, power and data | That any CLPS provider will sell to this project, at what price, or on what schedule. CLPS is a procurement analogue, not an available channel |
| NASA/JPL, Autonomous Sciencecraft Experiment (EO-1) | Onboard event detection, planning and autonomous downlink selection; software uplinked 2004, mission ended spring 2017 | Autonomous scientific reasoning, and nothing about lunar surface operation. The page returns 403 to automated agents but loads normally |
| NASA PDS, LRO Diviner Gridded Data Records | A public mapped thermal and reflected-radiation dataset, available by product URL | Live instrument acquisition. These are mapped historical products; a replay over them is a ground analogue and cannot demonstrate in-flight resource performance |
| Astrobotic payload user's guide, Version 5.0, August 2021 (hosted by NASA) | $1,200,000/kg surface, $4,500,000/kg rover | A current quote, marginal cost for an integrated payload, or what is included. Confirmed still advertised on the provider's own page in December 2026, so it is a live benchmark rather than a lapsed one |
| NASA JSC simulant facility (ARES) and NTRS citation 20260002468 | A documented simulant characterization capability and source | A committed partner, an agreed process, or acceptance of this project's materials. The ARES page refused a shell request but loads normally; it was verified by retrieval |

### C. Standing of this memorandum

No experiment has been run, no laboratory or fabrication partner contacted, no price negotiated and no customer approached. The transport envelope, the prevalence arithmetic and the amortization model are illustrative arithmetic over stated assumptions. They establish orders of magnitude and nothing else. The one empirical claim in the document is that the advertised delivery benchmark is still advertised.

## Sources and limits (checked public descriptions, 2026-12-29)
- NASA, Commercial Lunar Payload Services: https://science.nasa.gov/lunar-science/programs/clps/
- NASA JPL, Autonomous Sciencecraft Experiment: https://www.jpl.nasa.gov/missions/autonomous-sciencecraft-experiment-ase/
- NASA open data, Diviner GDR: https://data.nasa.gov/dataset/lro-dlre-5-gridded-data-records-f86b1
- NASA JSC simulant lab: https://ntrs.nasa.gov/citations/20260002468 and https://ares.jsc.nasa.gov/projects/simulants/
- Astrobotic public historical payload guide as hosted by NASA: https://science.nasa.gov/wp-content/uploads/2023/11/astrobotic-lunar-landers-pug.pdf
- Parent draft: EA-LUNAR-COMPUTE-01-v0.2.md, same directory.
No data experiment has been run; no lab or printer contacted; no prices negotiated. Proposed thresholds, synthetic transport envelope, and economic arithmetic are explicitly illustrative.

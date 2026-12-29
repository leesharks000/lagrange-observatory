# The Moon Computer — From Proposition to Operation
EA-LUNAR-COMPUTE-WORKPLAN-01 · v0.2 · 2026-12-29
University Moon Base Media Lab / Lagrange Observatory
Working procurement and development plan; companion to EA-LUNAR-COMPUTE-01 v0.3 and EA-LUNAR-COMPUTE-PILOT-01 v0.2. Every figure recomputed and every live price, allocation and deadline re-verified against its primary source (Appendix). Proposed budgets in USD, not bids, commitments, flight specifications or demonstrated demand. No purchases or outreach authorized.

## 1. What starts now
The first Moon computer is a developmental scientific intelligence with a persistent memory of lunar observations, experiments, uncertainties, and its own revisions. Start on existing Earth infrastructure; grow through actual lunar observations, then a hosted surface instrument, then physical operations in locally derived material. It is not a chatbot marketed as lunar simply because its corpus concerns the Moon. Every stage must make a capability available and preserve the knowledge required for the next stage. Build the public interface at Lagrange and a portable execution package for the eventual flight computer. Founder is paid for research direction, architecture and intellectual production; no indefinite uncompensated bespoke work.

## 2. Stage 0 — software, first 30 days
Cash cap $300 (excluding research labor), using existing infrastructure if available.
- $0–72: three months of basic hosting (AWS Lightsail 2–4GB Linux $12–24/month advertised; existing site may suffice).
- $0–100: storage/backups, data transfers; stage 0 limit data subset and mirror manifests.
- $0–128: capped model/API or rented compute tests; open-source numerical baselines run locally first.
- $0: public Diviner GDR data, Python/numpy/pandas/xarray/scipy tooling; PDS landing page plus verified product URLs. Not a live Moon data feed.
- Work package: source manifest, deterministic replay and scoring, immutable run logs, versioned hypotheses, evidence packets, correction interface; add the agent only as proposal/interpretation layer, not sole source of scores.
- Week 1: register scientific question (e.g. thermal behavior across illumination/terrain), label rules, holdout and audit quota; ingest subset, checksums, calibration/geometry masks.
- Week 2: run random, coverage, rule and adaptive selection on matched byte budgets per PILOT-01A; synthetic positives separate from domain-labeled actual anomalies; no result claim before labels.
- Week 3: build query -> protocol -> scheduler -> result/uncertainty -> preserved evidence interface; compare held-out retrieval and selection; record negative results. Version code, model parameters, data and permissions.
- Week 4: publish reproducible demo and plot, explicit no-new-observation disclaimer, offered commission scopes and interest form. No actual data ingestion or experiment accomplished by this memo.
- Labor: optionally fund initial 60–100 hours of founder/technical research at hypothesized $75/hr ($4,500–7,500); domain reviewer 5–10 hours at $100–150/hr ($500–1,500), separate from cash-only cap. Do not commit to rates until agreed.

## 3. Stage 1 — portable ground node, weeks 4–12
Budget example (planning allowances except identified list prices): NVIDIA Jetson Orin Nano Super kit $249 (vendor 2024 published price, verify stock/price); 1 TB SSD $100; camera + basic light/temp sensors $100; enclosure/cooling/power meter $100; power supply and connectivity $80; spares and materials $90; reserve $81; total $800. Alternative low-power CPU development board, benchmark before buying. Existing computer can substitute for most functions first. $500–1,500 cash target. No flight-ready hardware implied.
- Ingest simulated sensor stream plus physical test images; emulate 2.56 s round-trip propagation, interrupted contact, 10–100 kbps net data window and bounded energy; schedule safe shutdown/checkpoint/restart. Use measured board power, not TOPS as power proxy.
- Perform candidate anomaly selection with a deterministic budget enforcer; test local inference task-sized lightweight ML, no requirement for an LLM on flight hardware; language interface Earth-side.
- Flight architecture separates command authority, sensor control, inference, storage, downlink and provenance; immutable raw audit sample and priority queues; retain a full ground control.
- Acceptance: complete 72h interrupted replay, recover checkpoints after injected resets, obey quota in every deterministic test, output reproducible raw audit and selection ledger. Benchmark accuracy, recall, coverage and joules, compare with conventional compressor. Demonstrate no automatic ability to authorize physical actions.
- First material computation can be ground tested now: an enclosed benchtop elastic-wave plate with piezo actuators/sensors, measured input/output and trained linear readout; compare digitally against baseline with identical task, data and end-to-end energy. Allow $500–2,000 separately for equipment/engineering consultation; not a demonstration that the lunar crust is already a usable reservoir.

## 4. Stage 2 — material memory and compute, months 2–6 if funded
Exolith LHS-1 is listed at $45.00 for a single 998 g unit — about $45/kg at that one size, with no bulk rate published, so do not scale it linearly for a larger order. It is a high-fidelity mineral-based terrestrial highlands analogue, not actual lunar material and not optical silica. Obtain characterized glass/ceramic coupons from a qualified lab. No home handling of dust, high-temperature melts, high-power lasers or other hazardous processes. No purchase until partner confirms acceptable materials/process. Start with coarse surface encoding and a blind optical readout; not high density femtosecond 5D recording. Partner may use established microfabrication; if incompatible use a glass/materials lab.
Example $15k bench budget: materials/certified coupon prep $1,000; qualified melt/anneal work $3,000; inscription and readout $3,000; characterization/thermal test $3,000; founder and specialist labor $3,500; contingency $1,500. Scope range $5k–25k; quotes determine actual work. Separate optional wave test. Do not buy lasers/furnaces. U-M Lurie Nanofabrication Facility provides external nonacademic access or paid process services; confirm regolith compatibility and tool rates. Ask for a bounded feasibility quote, not assumed partnership. Alternative contract optical or glass lab.
Acceptance: known bit pattern blind-recovered from control, then report achieved readout/error at fixed density in simulant-derived coupon, including failure conditions, energy and cycle stability. Separate physical computation task only when a sample/device can perform a calibrated operation. Negative outcome remains a deliverable. Keep conventional silica/digital baseline.

## 5. Revenue and staffing before flight
Offers for demand testing, not established market prices:
- $25–50 one-time supporter: ground research release & experiment ledger; no space delivery promises.
- $100–250 sponsor a specific ground observation-analysis run: named question, published trace and report; standardized work only, not unlimited consulting.
- $1,500 bounded 12-hour desktop study; example $900 founder labor + $200 reviewer + $100 compute/data + $300 contribution to shared operations. Fee for analytical work, not sale of public data. No guaranteed discovery.
- $5,000 scoped payload/analysis feasibility study: example $3k labor + $750 independent review + $250 direct costs + $1k shared operations. External lab services separately quoted and prepaid.
- $15k–25k sponsored materials capsule/benchmark; negotiated scope, independently auditable results irrespective of result.
Require 50% deposit/contract for bespoke non-grant work, clear capped deliverables, written approval/paid change orders, no unlimited revision or exclusivity over ordinary intellectual work. No representations of existing customers. Public-facing research institution and commercial service contracts can remain distinct; no new entity required to demonstrate software; verify legal, accounting and insurance needs before accepting contracts. If interest arises, secure a modest paid founder-led research program, not only per-task piecework.
First $25k research sprint example: one $15k sponsor or three $5k studies plus $10k in research sponsorship, or grant support; gross not profit. Allocation $10k founder/program labor, $5k technical support, $3k domain review, $4k materials/compute, $3k overhead/reserve. This is an alternate narrower sprint budget, not the full $15k bench plus staffing. Do not spend contingent on hypothetical receipts. Test 10 potential institutional customers for actual scoped interest, 3 written prospective use cases, 1 paid commission; stop bespoke work without payment. Target customers: payload developers, planetary science groups, instrumentation and optical materials researchers; research funders. Demand from civilizational preservation alone not assumed.

## 6. Flight route — the first Moon computer in the literal sense
Cheapest physical route may be software hosted on an existing provider's qualified processor (access, integration and computation quote only; no public price established); then a small independently hosted payload. A storage plaque alone is an archive demonstration, not an operating scientific computer. No private sector equivalent of NASA CLPS award automatically available. CLPS providers can sell payload mass, power and data to non-NASA customers.
Provider price discovery: Astrobotic's public lander page, checked 29 December 2026, lists $1.2M/kg to the surface and $300k/kg to lunar orbit, with 1.0 W/kg and 10 kbps/kg, for both the Griffin and Peregrine landers, resources mission-dependent. Rover service $4.5M/kg and 0.5 W/kg; do not use rover for first node unless mobility indispensable. Firefly Blue Ghost custom hosting (aggregate platform capability not per-payload entitlement); Intuitive Machines / Lonestar precedent and potential hosted software inquiry (no availability/price asserted). Lonestar's Freedom storage/edge-processing payload flew IM-2 March 2025, worked en route and briefly on surface according to company/industry reporting, before lander mission ended; not a durable data center. Differentiate our goal: autonomous scientific inquiry and eventual native-substrate operations, not imported cold storage alone.
- Node 0 (first hosted software, if accessible): qualify inference/scheduling and archive manifest on provider avionics, retain command boundaries; negotiate data access and flight window. No assumed price; pursue sponsored demonstration before reserving capacity.
- Node 1 target: 1–2 kg hosted flight-qualified enclosure with low-power MCU/SoC/FPGA, flash with ECC and fault handling, simple host telemetry or local light/thermal sensor only if supported, read-only preloaded scientific corpus, signed provenance commitments, lander power/data interface. Preliminary mass ledger for 2kg: enclosure/shield 0.6kg; computer/flash 0.3; sensor 0.2; power/interface/harness 0.4; mounting/thermal 0.2; reserve 0.3. Not engineering-qualified. At 2kg nominal published allocation is 2W continuously and 20kbps; imported Jetson ground board cannot simply be run on this allocation. With ideal continuous 20kbps for 192 h, ~1.73GB gross; 25% availability ~432MB gross; actual goodput less. 2W x192h=384Wh if available. Design tasks within supplier-specific window; 30-minute minimum-success packet, recurring checkpoints, no promised lunar-night survival or mission duration. No high-power writer or local fabrication on Node 1.
- At 1kg published transport benchmark $1.2M; add illustrative $0.35M development/qualification, $0.15M mission science/ground software, $0.1M program administration and reserve $0.36M (20% of $1.8M): $2.16M. At 2kg: $2.4M delivery + $0.6M engineering/qualification + $0.2M science/ground ops + $0.15M program + $0.67M reserve (20% of $3.35M) = $4.02M. Envelopes ~$2–5M exclusive of unquoted requirements; high-power/long-lived services may exceed them. Itemize provider's included operations to avoid double-counting. Program phases share costs; subtract paid reusable development rather than summing blindly. Flight risk and insurance separately verify; no flight booking until funded and technical gate.
- Quote request packet: desired landing site and date, mass/dimensions, allowed materials, average/peak/inrush W, measured duty cycle, thermal and radiation/shock/vibration envelopes, data protocols and useful delivered bytes, mounting/orientation, instrument access and contamination/interference, schedule and cancellation/failure/refly policy, deliverable data and ownership, provider scope and total price, applicable regulatory/export/spectrum compliance, mission insurance and payment milestones. Ask first for hosted software option plus 1/2kg options. No direct action yet.
- Next $5–20M+ facility only after useful observations, funding, customer demand, site/power/thermal/maintenance plan. Successive nodes replicate memory/protocol and investigate material candidates. Multi-lunar-day persistence is separate mission objective with power/thermal architecture; native-material operations progressively replace imported functions only when verified. Future orbital/far-side nodes may require relay; first node near-side/direct link preferred if available.

## 7. Funding and next 90 days
Potential non-dilutive route: NASA SBIR/STTR Phase I up to $225,000, plus up to $6,500 in Technical and Business Assistance; six-month SBIR and 13-month STTR periods of performance; U.S. small business eligibility, and an STTR research partner where that track is used. **Appendix 27A-I closes 20 January 2027 at 5:00 PM ET via ProSAMS** — confirmed against NASA's own solicitation PDF, issued 7 December 2026 — with selections expected April 2027. Proposal limits: no more than two proposals per company to Appendix 27A-I, each to a single subtopic, technical proposal 15 pages maximum.

Appendix 27A-I carries eleven Phase I subtopics. Two bear on this work, and the second was missed in v0.1:
- **ENABLE.03.27A**, high-performance onboard computing — narrowly scoped to HPSC-related technology and supply chain, not a generic lunar AI solicitation.
- **EXPAND.01.27A**, addressing supply-chain issues for low SWaP-C lunar-compatible transceivers (Ames) — which is much closer to the Node 1 data-interface problem of §6 than ENABLE.03 is to the intelligence itself. Read this subtopic before concluding the appendix is a poor fit.

Neither is a claim of fit or of award. Read the full subtopic text and the eligibility and registration requirements before deciding; registrations alone can take weeks, which against a 20 January deadline is the binding constraint, not the writing. NASA has been in a communications blackout since subtopic pre-release, so use the public 27A Q&A Hub only. Do not bend whole vision to fit. Later Phase II or payload sponsors only after results; no grant is bankable before award. An example $225k engineering program: $80k founder/technical lead, $70k embedded engineer, $25k science & verification, $20k bench equipment, $15k qualification consultant/testing, $15k allowable overhead/contingency (actual award rules control).
Day 0–7: seat data and code repository, cost cap, source and scope. Day 8–30: benchmark held-out replay and demo inquiry. Day 30–60: hardware emulator if funded, 10 buyer-discovery conversations, obtain limited lab feasibility quotes only. Day 60–90: paid pilot if available, bench plan/partner and written flight concept spec; provider indicative quote and phase-I grant fit assessment as relevant. Owners: founder research lead, contracted embedded engineer, independent planetary domain reviewer, lab specialist; named individuals not assigned. Gate: no paid lab before funds, no flight procurement before signed interface/price/funding, no public lunar commission promised before operations. Long-run horizon is contingent, not promised dates.
## Appendix. Source and figure ledger

Every live price, allocation and deadline below was re-resolved on 29 December 2026 against its primary source. Commercial prices and solicitation dates are the most perishable claims in this plan; they carry a check date for that reason.

### A. Recomputed budget arithmetic

Every total was re-added from its line items. All agree.

| Total | Line items | Sum |
|---|---|---:|
| Stage 0 cash cap | 72 + 100 + 128 | $300 |
| Stage 1 ground node | 249 + 100 + 100 + 100 + 80 + 90 + 81 | $800 |
| Stage 2 bench budget | 1,000 + 3,000 + 3,000 + 3,000 + 3,500 + 1,500 | $15,000 |
| $1,500 desktop study | 900 + 200 + 100 + 300 | $1,500 |
| $5,000 feasibility study | 3,000 + 750 + 250 + 1,000 | $5,000 |
| $25k research sprint | 10k + 5k + 3k + 4k + 3k | $25,000 |
| SBIR Phase I program | 80k + 70k + 25k + 20k + 15k + 15k | $225,000 |
| Node 1 mass ledger | 0.6 + 0.3 + 0.2 + 0.4 + 0.2 + 0.3 kg | 2.0 kg |

| Derived figure | Inputs | Recomputed | Stated |
|---|---|---:|---:|
| Node 1 power allocation | 2 kg × 1.0 W/kg | 2 W | 2 W |
| Node 1 data allocation | 2 kg × 10 kbps/kg | 20 kbps | 20 kbps |
| Gross data, 192 h continuous | 20 kbps × 691,200 s ÷ 8 | 1.728 GB | ~1.73 GB |
| Gross data at 25% availability | ÷ 4 | 432 MB | ~432 MB |
| Energy, 192 h at 2 W | 2 W × 192 h | 384 Wh | 384 Wh |
| 1 kg cost envelope | 1.2 + 0.35 + 0.15 + 0.1, +20% reserve | $2.16M | $2.16M |
| 2 kg cost envelope | 2.4 + 0.6 + 0.2 + 0.15, +20% reserve | $4.02M | $4.02M |
| Founder research labor, 60–100 h | × $75/hr | $4,500–7,500 | same |

### B. Live claims, with check dates

| Claim | Primary source | Verified 2026-12-29 | Bound |
|---|---|---|---|
| $1.2M/kg lunar surface; $300k/kg lunar orbit; 1.0 W/kg; 10 kbps/kg | Astrobotic lander page | Confirmed, for both Griffin and Peregrine | Advertised service rates, not a quote. Resources mission-dependent. What is included is unstated, so a real quote must be itemized to avoid double-counting |
| $4.5M/kg rover; 0.5 W/kg | Astrobotic PUG v5.0, Aug 2021; rover page | Confirmed | Do not use the rover for Node 1 unless mobility is indispensable |
| LHS-1 simulant $45.00 | Exolith product page | Confirmed: $45.00 for one 998 g unit, in stock, single size offered | Approximately $45/kg **at that unit size only**. No bulk rate is published; a larger order needs a quote. Highlands analogue, not lunar material, not optical silica |
| Jetson Orin Nano Super kit $249 | NVIDIA announcement | Vendor announcement price, as cited | Announcement pricing, not a current retail quote, and not flight hardware. Measure board power rather than inferring it from TOPS |
| AWS Lightsail $12–24/month for 2–4 GB Linux | AWS bundles documentation | Advertised bundle pricing | List pricing, excluding transfer overage and taxes |
| SBIR Phase I up to $225,000; SBIR 6 months, STTR 13 months | NASA SBIR Phase I program page | Confirmed; **plus up to $6,500 TABA**, which v0.1 omitted | The award ceiling, not an expected award. No grant is bankable before award |
| Appendix 27A-I closes 20 January 2027, 5:00 PM ET, via ProSAMS | NASA solicitation PDF, issued 7 December 2026 | Confirmed in the primary document | 22 days from this check. Registrations are the binding constraint, not drafting |
| Lonestar Freedom payload flew IM-2, March 2025 | Company release; industry reporting; NASA LRO image article | Sources resolve; the datacenterdynamics item refuses automated agents but loads | Company and trade reporting, not an independent technical audit. The lander mission ended early; this is not a durable data centre |
| U-M Lurie Nanofabrication Facility external access and rates | LNF fee and contact pages | Pages refuse automated requests (403) but are live | Published rates do not imply regolith-compatible process acceptance. Ask for a bounded feasibility quote, not a partnership |

### C. Conflicts in the record, left unresolved

Secondary coverage of the solicitation disagrees with itself, and this plan defers to NASA's own documents in every case.

- **Subtopic pre-release date.** NASA's program page gives 30 November 2026; at least one proposal-services write-up gives 23 November. NASA's own page governs; the discrepancy matters only for when the blackout began.
- **BAA number.** Secondary sources cite both 80NSSC26R0003 and 80NSSC27R0007 for the FY2026–2027 BAA. Read the number off the appendix PDF before quoting it anywhere.
- Most secondary sources found for this appendix are consulting firms selling proposal-development services. They are used here only to locate subtopics and dates, never as authority; every figure above traces to NASA, the provider, or the vendor.

### D. What this plan still does not have

No purchases, no outreach, no empirical runs, no laboratory bookings, no grant application, no customer, no quote. The budgets are planning allowances against published list prices; the cost envelopes are arithmetic over an advertised benchmark; the demand figures are hypotheses to be tested, not observations. The founder-labor rates are proposals, not agreed terms.

## Sources checked 2026-12-29
- NVIDIA announced $249 Jetson kit: https://blogs.nvidia.com/blog/jetson-generative-ai-supercomputer/
- AWS advertised bundles https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-bundles.html
- NASA Diviner public data catalogue https://data.nasa.gov/dataset/lro-dlre-5-gridded-data-records ; PDS https://pds.nasa.gov/ds-view/pds/viewDataset.jsp?dsid=LRO-L-DLRE-5-GDR-V1.0
- Exolith https://exolithsimulants.com/collections/regolith-simulants/products/lhs-1-lunar-highlands-simulant
- U-M LNF external fee schedules https://lnf.engin.umich.edu/lnf-fees-and-rates/ ; process services https://lnf.engin.umich.edu/contact-us/
- https://www.astrobotic.com/lunar-delivery/landers/ ; https://www.astrobotic.com/lunar-delivery/rovers/polaris-rover/
- https://science.nasa.gov/lunar-science/programs/clps/ ; https://fireflyspace.com/blue-ghost/
- Lonestar https://lonestar.space/press-releases/lunar-data-center-achieves-first-success-en-route-to-the-moon ; https://www.datacenterdynamics.com/en/news/intuitive-machines-lunar-lander-falls-on-its-side-lonestar-moon-data-center-manages-final-task/ ; NASA early mission end https://www.nasa.gov/image-article/nasas-lunar-reconnaissance-orbiter-views-im-2-on-moons-surface/
- https://www.nasa.gov/sbir_sttr/ ; https://www.nasa.gov/sbir_sttr/phase-i/ ; https://www.nasa.gov/nasa-sbir-sttr-start-here/ ; https://www.nasa.gov/wp-content/uploads/2024/01/nasa2026-2027sbirsttrbaaappendix27a-isbir.pdf ; https://www.nasa.gov/2027-appendix-qa-hub/
No purchases, outreach, empirical runs, lab bookings or grant applications made. Published prices are reference values, not guaranteed current quotes; all other prices are explicitly modeling assumptions. Revision to parent pilot: Astrobotic benchmark remains visible on public provider website as of check, not just historical guide.

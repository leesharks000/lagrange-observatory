# I Want to Turn the Moon into a Computer — Engineering build specification
EA-LUNAR-COMPUTE-BUILD-01 · v0.1 · 30 December 2026
Working companion to EA-LUNAR-COMPUTE-01 v1.0 (#1879, AXN:0F12.GENERATIVE), PILOT-01 v0.2 and WORKPLAN-01 v0.2. Proposed engineering memorandum, not a new deposit, quotation, validated design, or report of completed experiments.

## 1. Design requirement

A machine **on** the Moon is a necessary control, not the desired end state. A machine **of** the Moon must demonstrate (a) locally sourced matter performing a specified transformation, (b) read/write interfaces, (c) reproducibility and replaceability, and (d) an actual workload calling that transformation. Native mass fraction, operations performed in local material, and operations performed by in-place geological media must be reported separately. Housing and thermal shielding do not count as computation. Memory and processing are separate categories. A geological process not encoded, instrumented, and evaluated as an operation is not yet a computer.

The chosen reference architecture is a hybrid, distributed scientific computer:
- imported low-power digital controller, fault-tolerant persistent journal, sensor interface and communications;
- coarse physically inscribed lunar-derived memory, with boot-readable format and indexed pages;
- interchangeable dielectric wave-processing cartridges fabricated from lunar-derived glass/ceramic;
- a local mechanical-wave reservoir with digitized input and output; later in-place lunar rock replaces the manufactured test plate;
- a material fabrication/measurement cell, supervised by a scientific planning agent;
- asynchronous network of cells with independent recovery and calibration.

No dependency on optical-grade lunar glass or lunar semiconductor manufacturing is assumed for the first material compute experiment.

## 2. First native processing element — dielectric transform cartridge (MDU-01)

**Operation:** a fixed complex linear transform between four independent coherent microwave input channels and four output channels. Initial target: unitary 4-point DFT (discrete Fourier transform), defined by W[k,j] = exp(-2πikj/4)/2. This has a clear digital comparator and relates to spectral/spatial measurement and coherent array processing. An alternative physically attainable filter is acceptable as a *new, explicitly registered* task, not retrospective redefinition of success. The structure need not attain arbitrary matrices or perform nonlinear inference.

Physical precedent: trained passive diffractive layers have performed functions including classification at terahertz wavelengths (Lin et al., 2018); lunar simulant studies measure dielectric behavior and loss through 20 GHz. Neither demonstrates lunar-material diffractive computation.

Design starting values, all provisional:
| Parameter | Starting value |
|---|---|
| Carrier | 15 GHz (20 mm free-space wavelength), shielded ground test |
| Input/output | 4 coherent transmit channels, 4 calibrated coherent receive channels; shared oscillator; calibrated reference planes |
| Computational aperture | 80 × 80 mm; 8 × 8 cells at 10 mm pitch, 3 patterned layers, adjustable 20–100 mm gaps |
| Media | sintered highlands-type simulant-derived ceramic/glass; imported low-loss dielectric control; no assumed transparency at visible wavelengths |
| Index assumption | n = 2 (relative permittivity ≈4); measure complex permittivity first |
| Phase relief | φ = 2π(n−1)t/λ in simplified normal-incidence model. With n=2, 0–20 mm relief yields 0–2π phase; 0.2 mm thickness error corresponds to ~3.6° phase error. Reflections, loss and coupling require full-wave modelling, not scalar formula alone |
| Maximum plate mass | 0.384 kg each at 3 g/cm³ and full 20 mm thickness; 3 plates ≤1.15 kg bare, excluding mounts, RF channels and housing |
| Output readout | complex I/Q amplitudes, separately report insertion loss, phase error, noise, gain compensation and calibration energy |

Build sequence:
1. Acquire characterized highlands and mare simulants; press/sinter or cast through qualified materials lab. Measure density, porosity, complex permittivity and thermal dependence at operating frequency on coupons. No home dust/laser/furnace work.
2. Measure blank slab and stepped thickness coupon S-parameters using calibrated VNA. Establish attainable amplitude/phase range. Reject excessive loss or irreproducible state.
3. Simulate finite aperture, port placement, multiple scattering and manufacturing tolerances with full-wave electromagnetic model; optimize 3 layer geometries against W and material constraints. Freeze geometry prior to test.
4. Fabricate identical topology in control dielectric and candidate lunar-derived material. Measure as-built geometry, attach serial IDs, characterize 16 complex transfer coefficients, estimate one global complex gain on calibration set. No per-output digital matrix correction that performs the target operation instead of the material.
5. Run at least 1,000 held-out complex vectors, including basis vectors, random amplitudes/phases and stress cases. Compare to digital DFT, empty fixture, blank slab and scrambled pattern. Report singular values, condition number, normalized output RMS error, insertion loss, throughput and input-to-output energy including RF generation/receivers/ADC/controller, not passive component dissipation alone.
6. Initial functional gate: normalized RMS vector error ≤10% after predeclared scalar calibration, ≤20 dB worst-port insertion loss for nonzero target coefficients, stable after removal/reinstallation; these are provisional design thresholds, not results. Record failures and quantify thermal drift. Compare task utility against cheaper digital execution. If no net advantage, do not deploy as an accelerator.
7. Integrate into agent as an optional fixed-transform device. For nonlinear processing, use electronic activation/readout initially; no claim that stacked passive linear transforms implement a general neural network.

This is materially encoded computation: changing the geometry changes the mathematical operator. The imported transceiver energizes and reads the device, but the material performs the transformation. The first lunar-made cartridge must be repeat-fabricated, calibrated and used in an actual observation pipeline before further replication.

## 3. Material memory — MME-01

Start with machine-readable surface relief, not 5D storage. Proposed 100 × 100 mm sintered/cast tile, 0.25 mm cell pitch, binary topography = 160,000 gross bits (20 kB decimal); allocate half to fiducials, synchronization, error correction, redundancy and framing: target 10 kB payload. Encode immutable experiment manifest, checksums, calibration data and source identifiers (not only hash commitments). Specify two-dimensional raster order, bit polarity, orientation, open ECC/CRC parameters, version, physical scale and a human-readable bootstrap legend; publish encoding and test vectors. Two copies per deposited epoch on physically distinct tiles. Read using camera, controlled illumination and stage; no network required to decode a tile.

Manufacture: compact/melt and flatten simulant coupons, engrave or mold relief using lab tooling, characterize profilometry and contrast; blind decoder tested without source record; dust occlusion, scratch and thermal/vacuum cycling with independent recovery tests. Target full corrected recovery after agreed qualification sequence, report raw BER by condition. The active index is cached electronically and rebuildable from scanned page manifests. New pages are appended, old pages are not silently overwritten.

High-density comparator: 2026 Project Silica demonstrated 4.8 TB in a 120 × 120 × 2 mm glass plate and 25.6 Mbit/s per beam; this is a terrestrial specialized writer/reader benchmark, not a capability of regolith. Advance to volume inscription only after optical material qualification, reader feasibility and useful-system comparisons. Coarse tile is not economically competitive with ordinary digital storage; it is a low-tech survivable index/manifest experiment.

## 4. Native wave processor — MDU-02

Bench: instrument a ~0.5 m sintered/basalt-like plate with 2 independently driven piezo transducers and 8 receivers; swept excitation across measured useful band (initial search 1–20 kHz), synchronous acquisition at ≥100 ksample/s per channel, controller and readout. Measure impulse responses, cross-talk, drift, ring-down, repeatability and signal-to-noise. Build a time-multiplexed reservoir from digitized receiver histories; train a linear readout on predeclared temporal tasks (delayed-input reconstruction and nonlinear temporal classification, separate linear and nonlinear benchmarks). A linear plate plus electronic nonlinear readout is reported as hybrid, not nonlinear rock.

Controls: electronic delay line/convolution, digitally simulated reservoir, equivalent conventional plate, scrambled input. Test out-of-session, temperature holdouts, reset after ring-down. Count drive, amplification, ADC and readout energy. Native material only progresses if it provides reproducible utility, e.g. memory at lower total resources/greater scientific measurement capability. Geological pilot later: 2 actuators, 8 geophones within 10–50 m, low-energy controlled repeatable signals, calibration across lunar time and site conditions, separate geological scientific result from computing advantage. Passive lunar reverberation alone is not evidence of computational function. Respect heritage, sites, radio/seismic science.

## 5. Manufacturing cell and power

Components: metered scoop/feed/sieve, closed handling, controlled furnace or sintering press, refractory mold, annealing/cooling, finishing tool, profilometer/imager, dielectric characterization fixture, cartridge mount and robot/gripper. Import high precision electronics, transducers, optics, tooling and initial spares. Local structural ceramics, functional phase relief and durable memory are independent milestones. Record mass balance from raw feedstock to qualified parts and reject/recycle fraction. Record feedstock variation and trace every part to a batch.

First manufacturing target: 1 kg processed feed per batch; ≥1 functional calibrated cartridge or memory tile made from it, no minimum yield claimed until experiments. Illustrative sensible heat only: 1 kg × 0.8 kJ/(kg·K) × 1,200 K = 0.96 MJ = 0.27 kWh, excludes latent heat, tooling, radiative losses, vacuum system and finishing. Plan sensitivity at 1, 3, 5 kWh electrical/qualified kg, not measured energy. At 1 kg/day that is 42, 125, 208 W mean for the thermal/process allowance, before shared loads; power peaks are separate. 0.5–2 kW manufacturing-cell supply target to be refined after metered bench tests. Concentrated solar heat may reduce electricity but needs tracking, thermal control and eclipse schedule. Do not claim heat from vacuum or free energy.

Example 50 W continuous equipment over a 354-hour night requires 17.7 kWh at load, before storage/conversion margin; 500 W requires 177 kWh. Node 1 is daylight-only unless its provider confirms survival. First cell gates require site-specific solar/night/thermal design; storage alternatives: shutdown with qualified restart, favorable illumination site, external power service. NASA 40 kW fission system is a development program, not available power. Radiative thermal budget: at ideal 300 K, emissivity 0.9, unobstructed cold sink, ~413 W/m²; a nominal 500 W load needs ~1.21 m² ideal radiator, more in realistic view factors/solar and hot-ground loading. Separate dirty fabrication bay from precision measurement optics and radiators.

## 6. AI runtime: scientific commission to physical operation

Agent operates on a versioned local experiment ledger. Earth trains or verifies larger models; initial onboard controller runs small sensor model, deterministic scheduler and approved task graph. Use durable queues, explicit units, commands and authorization, signed software versions and resource envelopes. Provide a standard device API:
- characterize(device, protocol): return calibration H, uncertainty, temperature, valid range, energy, physical IDs;
- execute(device_id, calibration_id, operation_id, input_vector, tolerance): return raw measurements, reconstructed output, errors, time, power, model/part provenance;
- fabricate(design_hash, material_batch, process_recipe, budget): approval required; return as-built measurements, accepted/rejected part IDs;
- append(record), retrieve(page_id), verify(manifest_hash); no silent mutable replacement.
Digital fallback can be declared, but must not be counted as native execution. Repository of executable task graphs and device calibration maps grows over time. Agent can propose and optimize candidate designs, not self-authorize manufacture, deploy unreviewed firmware or consume unbounded resources.

Worked loop: commission thermal-observation anomaly selection; ingest sensor frames, calibrate sensor/time/geometry; compute a small approved spectral feature transform digitally and via MDU-01; compare scores, preserve full blinded validation/audit inputs; if accepted, invoke physical transform in future runs under calibration and power constraints; append evidence to electronic journal and selected physical tiles; propose material or design improvement; fabricate externally approved revision; requalify; roll back if drift or utility fails. The same scientific investigation can incrementally improve the machine's physical repertoire. No claim that passive material performs language-model training.

## 7. Scale and deliverable gates

| Stage | Actual machine | Gate | Planning cost |
|---|---|---|---|
| G0 | CPU emulation + device API + lunar observation replay | reproducible full experiment, raw audit reserve, failure logging | existing workplan software + founder labor |
| G1 | Ground MME-01, MDU-01 and MDU-02 bench fixtures, contracted material/RF lab | blinded physical recovery, measured transform and energy; publish negative results | illustrative $75k–200k combined engineering scope; quotations necessary |
| F1 | 1–2 kg hosted digital/sensor node, ~1–2 W, daylight operation, passive prewritten specimen if feasible | distinct new observation or operation on Moon, remote verifiable recovery | existing workplan ~$2–5M total planning envelope; not material factory |
| F2 | 10–25 kg hosted or dedicated test module, locally sourced sample obtained by partner, simple low-energy local inscription or calibrated wave experiment | first operation by material originating on Moon, verified by blind control | delivery benchmark alone $12–30M at $1.2M/kg, high power/operations separately negotiated |
| F3 | 50–100 kg notional pilot fabrication payload, 0.5–2 kW dedicated power target; mass envelope to be engineered, not certified | qualify repeatedly manufactured functional parts; compare delivered-equipment savings per part | $60–120M transport-only at benchmark; power, rover/feedstock acquisition, qualification, infrastructure and operations extra |
| F4 | network of independent cells, initially 2–4 stations, then clustered arrays | asynchronous execution, calibration/map drift, meaningful advantage vs standalone station, provenance continuity | no reliable estimate without site, power provider, network and mass design |
| F5 | in-place landscape-scale processing (elastic wave paths and/or engineered distributed free-space paths) | measured encoding–transformation–readout and task utility; extend baseline only with evidence | speculative; no extrapolated planet-scale price |

G1 example $150k engineering envelope: $40k research direction and scientific AI, $35k RF/embedded engineering, $25k materials preparation and characterization, $20k RF lab and fixture time, $10k tile/elastic tests, $5k independent reviewer, $15k reserve. Supersedes neither existing ground-product estimates nor flight qualification; budget is not a quote. No equipment is ordered. G1 staged go/no-go: first $25k coupon+model characterization sprint, then commit additional funds only if an attainable design emerges.

Transit price reference: NASA OIG 2024 CLPS estimates ~$1.2M/kg for 2023 task orders; provider allocation/pricing also recorded in WORKPLAN-01 v0.2. Illustrative 50–100 kg and kW-class targets do not fit 1 W/kg hosted allocation. Independent power/hosting or separately funded infrastructure required. Full preflight mass/power/thermal/radiation, spectrum, interfaces, dust, fault containment, funding and provider acceptance unresolved. No promised bookings or dates.

## 8. What the research has to establish

The essential experiment is not the existence of an AI on the Moon. It is whether the AI can bring local matter into its own execution architecture, with qualified reproducible operations and a measurable benefit. Publish both the functional test and the harder economic comparator (cost, energy, launch mass, throughput, reliability, maintenance, scientific value). If ordinary computing wins, retain it; do not inflate an unsuccessful material experiment into planetary computing. Earth analog optical and RF processing are technological antecedents, not lunar achievements. A Moon-scale processor would ultimately be modular, heterogeneous and asynchronous. It is not a global synchronous clocked brain.

## Technical literature and evidence boundary

- Lin et al. (2018), All-optical machine learning using diffractive deep neural networks, Science / https://arxiv.org/abs/1804.08711 — precedent for passive learned wave transformations, THz demonstration; not a lunar microwave cartridge.
- Electromagnetic Characterization of EAC-1A and JSC-2A Lunar Regolith Simulants, Materials 17 (2024), 3633, https://www.mdpi.com/1996-1944/17/15/3633 — powder dielectric measurements through 20 GHz, not dense sintered samples; candidate properties must be measured.
- Schleppi et al. (2019), Manufacture of glass and mirrors from lunar regolith simulant, https://doi.org/10.1007/s10853-018-3101-y — ground production of basaltic glass; no demonstrated computation.
- Laser writing in glass for dense, fast and efficient archival data storage, Nature 650 (2026), 606–612, https://www.microsoft.com/en-us/research/publication/laser-writing-in-glass-for-dense-fast-and-efficient-archival-data-storage/ — terrestrial benchmark only.
- NASA OIG IG-24-013 (2024), https://oig.nasa.gov/wp-content/uploads/2024/06/final-report-ig-24-013-nasas-commercial-lunar-payload-services-initiative.pdf — cost benchmark, not commercial quote.
- NASA Fission Surface Power, https://www.nasa.gov/exploration-systems-development-mission-directorate/fission-surface-power/ — development aim, not operational availability.
- NASA LLCD, https://www.nasa.gov/mission/lunar-laser-communications-demonstration-llcd/ — orbital demonstration not guaranteed surface service.

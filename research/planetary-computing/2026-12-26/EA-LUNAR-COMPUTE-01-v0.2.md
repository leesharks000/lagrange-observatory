# I Want to Turn the Moon into a Computer

**Lee Sharks**  
EA-LUNAR-COMPUTE-01 · v0.2 · December 26, 2026  
Working draft · Not yet deposited

I want to turn the Moon into a computer. I do not mean that I want to put a computer on the Moon.

We have become surprisingly provincial about the sky. Even the most extravagant contemporary visions of space development tend to terminate in transportation, extraction, habitation, or the reproduction of terrestrial infrastructure on another world. The question is how to get there, what we can take from there, and how to live there as we live here. Almost nobody asks what else a world might be capable of becoming.

What if the Moon is not principally a destination, but a material with which we can think?

This is not an argument against computers made of silicon, or against building lunar bases. It is an argument that the destination of extraterrestrial engineering need not be the reproduction of the Earth. The different material circumstances of the solar system are opportunities for different architectures of computation. We need to begin to see them.

## I. Why do it?

The first answer is not the survival of civilization. A project justified principally by a catastrophe that has not happened has difficulty demonstrating value in the world in which its builders actually live.

The positive proposition is to give civilization capacities it does not yet possess: new instruments of observation, new material architectures of intelligence, a durable public memory, and an infrastructure of coordination extending beyond Earth. These are capabilities that can be used and paid for before anyone has to believe in a millennium-long future.

A lunar observatory can observe conditions and signals that terrestrial instruments cannot readily isolate. A distributed lunar scientific network can share expensive sensors, clocks, communications links, calibration records, compute and data services among missions. A lunar materials laboratory can develop fabrication techniques that reduce the mass subsequent missions must import. A physical archive can provide an additional, institutionally independent point of custody for knowledge whose survival is currently entrusted to mutable platforms.

Each function has a prospective constituency already engaged in paying for the terrestrial or spaceborne analogue: scientific agencies pay for observing time and instruments; space operators need communications, navigation and timing; universities and industrial partners pay for materials research; publishers, repositories and regulated institutions pay for durable custody and auditability. Whether they would pay the incremental cost of a lunar service is an empirical commercial question, not a fact established by this proposal.

The more radical proposition is that these functions can become parts of one growing instrument. Instead of flying a succession of isolated instruments to the Moon, each of which dies with its mission, build an accumulating architecture: the next instrument can use the previous instrument's measurements, network, timing, reference materials and memory. The capital expenditure becomes a potential substrate for subsequent research rather than an isolated expedition.

We should go to the Moon to learn what we can do with the Moon that we cannot do as well without it. Every proposed function must face that test. Ordinary storage and ordinary compute will generally be cheaper on Earth. The most plausible early lunar services are those required by lunar missions themselves, those dependent on a particular observational environment, and those for which genuinely independent custody justifies a premium.

The ultimate ambition is not to evacuate Earth. It is to enlarge the world within which intelligence operates.

The principal worked example of this proposal is an artificial intelligence that develops on, with and eventually through the Moon. Not a terrestrial chatbot relocated to another gravitational environment, but an accumulating scientific intelligence for which the Moon is simultaneously a field of inquiry, a source of memory and a prospective computational substrate. The archive, instruments, manufacturing processes and networks described below are components of that intelligence, rather than separate justifications for the expense of a lunar settlement.

## II. Three meanings of lunar computation

| Level | What is computing? | Standing |
|---|---|---|
| Computing **on** the Moon | Imported digital instruments, networks and processors | Established components; difficult lunar integration |
| Computing **with** the Moon | Locally fabricated glass, ceramics, optical structures and other engineered lunar materials | Ground demonstrations of some materials and processes; lunar systems unproven |
| Computing **through** the Moon | Native thermal cycles, elastic wave propagation, illumination and other large-scale physical dynamics | Research hypotheses and, at greater scale, speculation |

The first is the enabling infrastructure. The second begins to change the substrate of the computer. The third changes the boundary of the machine itself.

These levels can coexist. There is no requirement that the first lunar computer be made entirely of lunar matter, and no reason to abandon electronic control where it works. The question is whether the material processes of the Moon can perform increasingly significant operations that would otherwise have to be performed by imported equipment.

A natural physical process does not become a computer merely because it is complex. For the purposes of this project, a computational operation must have an encoding, a physical transformation, a readout, and a specified task against which it can be evaluated.

## III. The primary worked example: an intelligence made with the Moon

What kind of intelligence would develop if its principal relation to the world were neither the ingestion of human textual production nor the completion of discrete tasks, but the continuous empirical investigation of a celestial body?

I propose a lunar scientific intelligence whose development is coupled to the development of its own material and observational infrastructure. This is the first worked example of **substrate-differentiated intelligence**: an architecture in which the physical affordances of a world help determine the operations an intelligence can perform, the evidence to which it has access, and the material form of its further development.

Initially it would be recognizably artificial intelligence as we know it. Imported processors would run scientific models, planning systems, computer vision and language interfaces. Much of the initial training would occur on Earth. Local inference, instrument control, limited adaptation and data selection would take place on the Moon. Existing work on autonomous spacecraft science provides an engineering antecedent: NASA's EO-1 Autonomous Sciencecraft Experiment demonstrated onboard scientific event detection, planning and selection of downlinked observations. It did not demonstrate autonomous general scientific reasoning. [15]

The novelty is the direction of development, not the first processor.

### A. The intelligence as an instrument

Consider a concrete scientific commission: determine which lunar-derived materials are suitable for optical inscription and, in later experiments, specialized photonic information processing.

An investigator on Earth submits a question, a protocol, a budget and an allocation of observational or experimental time. The lunar system:

1. Consults its retained knowledge of local material composition, prior experiments and available instrumentation.
2. Proposes a bounded set of candidate samples and tests, including controls.
3. Under approved safety and resource constraints, coordinates sampling, preparation, measurement and imaging by robotic equipment.
4. Returns calibrated observations, uncertainty estimates and its interpretation; it identifies gaps and proposes further measurements.
5. Preserves the raw data, protocol, model versions, provenance and results in independently replicated records, with selected durable material inscription.
6. Makes those records available for subsequent experiments by other investigators, including attempts at refutation.

Initially, individual stages could be remote operations with conventional automation. A scientific agent would progressively reduce the amount of repetitive manual coordination; it would not be granted unsupervised control over costly or irreversible physical actions. An externally reviewable result is the product, not the mere fact that an AI has generated an answer.

The same architecture could support geological mapping, radio astronomy, space-weather observations, surface operations and instrument calibration. It can conduct investigations whose physical inputs do not exist in a terrestrial data centre.

This is a credible first economic proposition: a research group can purchase access to a shared experimental capability rather than contract for a complete independent lunar mission. Whether it actually saves money must be established against alternative mission arrangements, including terrestrial simulation where adequate. A pilot should measure cost per validated observation, investigator time saved, instrument utilization, communication volume, and reproducibility. The system must preserve raw or representative validation data so that AI-assisted data selection does not silently eliminate unexpected discoveries.

### B. An intelligence with a geological memory

A scientific intelligence should be able to inspect not merely what it currently believes, but the recoverable history of how it came to believe it.

Its working memory comprises active electronic storage and computation; its long-duration memory comprises retained observations, source documents, model checkpoints, revisions, refutations, and provenance. The lunar glass archive described below supplies a possible passive storage tier. It does not directly supply fast neural-network memory.

For scale, nominal 4-bit weight storage for a 7-billion-parameter model is 3.5 GB; for 70 billion, 35 GB; for one trillion, 500 GB. A demonstrated terrestrial glass plate of about 4.84 TB could in principle store multiple model generations or very large scientific corpora. These are weight-only estimates: real checkpoints, inference, training, retrieval, indexing and transport require additional resources. A lunar vault of weights is not a lunar AI data centre.

What the material layer potentially buys is cumulative intellectual development without requiring every generation of the intelligence to destroy or supersede the record of the preceding generation. An append-only record can preserve multiple competing hypotheses along with the evidence that distinguished them. That does not by itself make an AI reliable or corrigible; it makes some of the conditions for auditing, revising and contesting its activity materially available.

### C. An intelligence whose operations become material

Neural computation is not intrinsically confined to electronic transistors. Laboratory research has demonstrated optical matrix multiplication, nonlinear photonic neural computation in engineered polycrystalline media, and reverberant-wave reservoir computing. [6, 16–18]

This permits a second phase of the lunar intelligence: the materials it investigates can become candidates for its own computing architecture.

Suppose that one class of locally derived or locally manufactured optical materials proves capable of performing a useful transformation of encoded signals. Qualify that component against an imported conventional processor, measuring accuracy, throughput, energy across the whole system (including conversion and control), fabrication mass and cost, environmental lifetime, and reproducibility. If it wins for a specified task, integrate it into a hybrid processor. If it fails, retain the scientific result and continue using the imported processor.

The first such transformation might be a modest filter, classifier, or multiply operation. It need not be an entire neural network. A system in which even a fraction of useful computation is performed by locally manufactured components would have begun a different developmental path from a system dependent entirely on imported processors.

This yields an iterative architecture:

- The intelligence investigates lunar matter.
- The investigation identifies potentially useful physical operations.
- Engineers fabricate and qualify components exploiting those operations.
- Verified components may enlarge the intelligence's computational capabilities.
- The augmented intelligence assists further research.

This is not a prediction of runaway self-improvement or full lunar semiconductor manufacture. It is a conditional, experimentally governed feedback loop between intelligence and materials engineering. Imported sensors, electronics, optics, tools and human review remain part of the system unless and until better substitutes exist.

Its economic significance is the possibility of progressively increasing useful locally supported capability per kilogram of equipment delivered from Earth. The relevant result is net advantage after the cost of local manufacture and maintenance, not a count of locally sourced components.

### D. An intelligence whose duration exceeds an interaction

The lunar intelligence would not have to confine its activity to the temporal form of a conversation. It could coordinate a month-long series of observations, maintain a multi-year experimental program, intermittently operate as power and communications permit, and preserve its findings across equipment and model generations.

Fast sensor operations would remain electronic. Mission planning would occur over minutes to days. Thermal and astronomical cycles might supply reference epochs. Long-duration archival and experimental relations would develop across years.

An asynchronous intelligence is not intrinsically wiser than a fast one. But preserving the distinction between inference speed and intellectual duration opens an architecture for research that does not have to resolve every question within an interaction.

### E. Three developmental thresholds

| Threshold | What must be demonstrated | Present purpose |
|---|---|---|
| Intelligence **on** the Moon | A remotely supervised scientific agent coordinates real instruments, returns reproducible evidence and reduces operational burden | Shared scientific laboratory; mission services |
| Intelligence **with** the Moon | Lunar-relevant materials demonstrably store retrievable records or perform specified useful computational transformations | Materials qualification; durable archival and hybrid compute research |
| Intelligence **through** the Moon | A controlled native physical process performs a useful, benchmarked operation under an explicit encoding and readout | New physical computing and sensing modalities |

A practical first mission requires only the first threshold and experimental work toward the second. It need not promise the third. The intermediate capabilities are independently useful.

The full proposal is neither a lunar data centre nor a lunar library, although it contains elements of both. It is a scientific intelligence that accumulates the means of knowing a world, preserves the history of that knowledge, and participates in the controlled investigation of the materials through which it may subsequently operate.

The object is not the relocation of an existing architecture of intelligence. It is the discovery of the developmental possibilities opened by a different substrate.

## IV. Memory made of the Moon

The most immediately approachable material layer of the worked example is inscription. Its function is to retain the evidence and developmental history of the scientific intelligence, as well as to serve an independently governed public archive.

In 2026, Microsoft researchers reported an end-to-end laser-written glass archival system with a usable capacity of approximately 4.84 TB per fused-silica plate, 301 recording layers and a demonstrated write rate of 25.6 Mbit/s. This is not a proposal for a new physical effect. It is a development in the engineering of optical storage. [1]

Using a nominal 120 × 120 × 2 mm plate and bulk fused-silica density, one obtains the following illustrative scaling. These are media-only extrapolations, not lunar system specifications.

| Quantity | Approximate value |
|---|---:|
| Usable capacity per plate | 4.84 TB |
| Capacity per cubic metre of solid plates | 168 PB |
| Capacity per 100 kg of bare plates | 7.6 PB |
| Demonstrated write rate per beam | 3.2 MB/s |
| Continuous writing time for 1 TB | 3.6 days |
| Continuous writing time for 1 PB | 9.9 years |

A realistic installation will have lower volumetric and mass efficiency because it needs packaging, shielding, readers, thermal control, error correction where not already included in the benchmark, and access mechanisms. There is no demonstrated lunar service lifetime for this medium.

More significantly, lunar soil is not fused silica of optical quality. Experiments with regolith simulants have already produced basaltic glass and mirrors, but that is not a demonstration of high-density three-dimensional archival encoding. [2] Refinement, optical homogeneity, bubbles, iron-bearing absorbers, annealing and power costs are engineering questions.

The appropriate program is therefore a ladder:

1. Fly Earth-fabricated media with a demonstrably usable reader.
2. Encode and retrieve coarse records on locally relevant glass and ceramic samples in terrestrial experiments.
3. Establish how density, read error and fabrication energy vary with composition, purity and processing.
4. Demonstrate local inscription and eventually local fabrication on the Moon.
5. Expand only when operational performance warrants it.

The initial archive need not receive all its content through a radio link. Large immutable collections can be written, verified and transported physically; incremental records can arrive electronically. A few dozen bytes can commit cryptographically to a much larger collection without transferring that collection.

This suggests an important distinction: the Moon as **archive** holds recoverable information; the Moon as **witness** holds evidence of a prior commitment to information. A cryptographic root can validate an inclusion proof against an old commitment, but cannot reconstruct a missing work, prove its factual truth, or independently establish its original authorship. [3] A serious public record needs both functions and multiple independently administered custodians.

The Moon offers a different failure domain, not freedom from politics, damage, or jurisdiction. The architecture must be designed against capture, including capture by its own operators.

## V. A computer with more than one kind of time

The Moon's solar day is about 29.53 Earth days; its sidereal orbital period is about 27.3 days. Across much of its surface, prolonged illumination alternates with prolonged darkness, with large temperature changes; local terrain, latitude and depth complicate that pattern. [4]

Where terrestrial computing normally expends energy maintaining its operating environment, a lunar architecture might make some use of environmental variation as a resource.

Possible operations include temperature-threshold switching, phase-change states, scheduling against illumination, thermal-mechanical transformations and autonomous synchronization to a shared astronomical reference. The solar cycle could supply a recurring epoch for archival attestations and long-period measurements, while electronics perform faster local operations. A month-long tick is not a substitute for a processor clock.

The standard is again comparative: characterize hysteresis, error rate, switching energy, fatigue and reliability. A thermal gradient is not free electrical energy; a viable heat engine requires heat flow, a sink, conversion hardware and control. Night survival and waste heat rejection remain expensive problems.

The interesting architecture is polytemporal: nanoseconds for electronic control, seconds for communication and observation, hours and days for material processes, lunar months for reconciliation, and years for accumulation. At the average Earth–Moon separation, round-trip light time alone is about 2.56 seconds. Across one lunar diameter, even an unobstructed vacuum signal takes about 11.6 milliseconds. The architecture should be asynchronous and distributed, not a world-sized synchronous silicon chip.

## VI. Computing through the Moon

Apollo seismic records reveal prolonged scattered wave codas in the fractured lunar medium. [5] Separately, physical reservoir computing has been demonstrated in engineered reverberant-wave systems. [6]

These two observations suggest a question, not a conclusion: can a controlled, instrumented region of lunar material act as a useful physical information processor?

Inject a known signal through small transducers. Measure its response at spatially separated receivers. Characterize the transfer functions and persistence of the response. Test whether the medium can carry out useful filtering, pattern discrimination or temporal inference with less energy, hardware or operational complexity than a conventional baseline.

Begin in laboratories, then on bounded lunar testbeds compatible with scientific and heritage protection. Use held-out inputs and compare with a linear convolution model and a conventional digital reservoir under comparable resource budgets. Specifically test memory, stability, nonlinearity and controllability. Long reverberation alone proves none of these: a linear medium cannot supply arbitrary nonlinear computation merely by ringing for a long time.

An equally important intermediate result would be a better scientific instrument for interpreting the Moon's internal structure. A program that fails to establish computational advantage need not fail to produce science.

Other avenues include free-space optical signal transformations and distributed radio observation. Native conditions may give advantages in particular tasks, even when the underlying electronic components are conventional. For example, the lunar far side can shield radio instruments from much terrestrial interference; it is not intrinsically immune to solar, spacecraft or local radio emissions. An observational sanctuary must be actively preserved.

These are not engineering claims that the entire lunar crust can be programmed, or that a planet is already conscious. They are invitations to discover what operations matter itself can perform under conditions different from those in which terrestrial computers evolved.

## VII. What would one actually buy?

The first mission should not be financed on the promise of a lunar superintelligence. Its flagship service is the shared, AI-assisted scientific laboratory described in Section III, supported by independently deliverable instrument, data, materials and archival services. Each proposed service needs a purchaser or research sponsor.

| Offering | Prospective sponsor or customer | Demonstrable output |
|---|---|---|
| AI-assisted experimental access | Universities, research labs and payload sponsors | Qualified experiments, calibrated data, reproducible evidence and measured operational savings |
| Shared mission infrastructure | Space agencies, payload operators, observatories | Reliable data relay, local processing, timing and calibrated records |
| Observation as a service | Scientific collaborations and universities | Data or instrument time exploiting lunar geometry and environment |
| Materials research | Space agencies, laboratories, fabrication firms | Measured fabrication performance and qualification data |
| Independent archival witness | Repositories, publishers, research consortia | Timestamped receipts, inclusion proofs and auditable replicas |
| Material computing experiments | Fundamental science and computing research programs | Benchmark results against terrestrial alternatives |

NASA's LunaNet interoperability framework already identifies communication, navigation, timing and information services for lunar missions. [7] Its 2013 laser communication experiment demonstrated 20 Mbit/s uplink and 622 Mbit/s downlink to a spacecraft in lunar orbit. [8] Neither figure is a guaranteed sustained service from the lunar surface. The project should cooperate with such infrastructure rather than assume the cost of creating it all from scratch.

The minimum viable lunar installation is a shared instrument and material-memory laboratory: a qualified payload, an interoperable data interface, deposited and retrievable samples, continuous monitoring as power allows, and a public record of its operational state. First, establish the cost per verified retained or retrieved byte, the cost per useful observation, and the cost of qualifying a local material. Then seek a mission partner and procurement commitments.

There is also a public proposition. A person might commission a durable deposit of a poem, a family archive, an artwork or a scientific finding. What is sold is a verified inscription and retrieval service, not ownership of lunar land, a guarantee of immortality, or an exclusive right to the cultural record. Revenue from commissioned inscriptions could help support a public archive whose selection is not determined solely by the ability to pay.

Do not confuse the launch market with an established market for lunar computing. The first is an enabling condition; the second must be demonstrated. And do not finance a public memory by giving one sponsor the authority to decide what deserves to be remembered.

## VIII. The planets are not copies of the Moon

This proposal resumes a body of work begun in November 2025: *Crystalline Semiosis*, *The Multi-Substrate Logos*, *Planetary Semiosis*, and the speculative *Planetary Gods as Retrocausal Attractors*. The April 2026 *Seven Ousiarchical Space Programs* (EA-CS-ASSEMBLY-01) subsequently differentiated the solar system according to operations and material affordances. [9–13]

That differentiation is the proper scale of the project. The Moon is the nearest place at which to begin, not the template for all other worlds.

| Body | Earlier program | Physical question |
|---|---|---|
| Moon | ARCHIVE | Can mineral inscription and surface dynamics support distributed memory? |
| Mars | PRAXIS | Can local mineral processes and instrumentation support verification and autonomous fabrication? |
| Mercury | TACHYON | Can illumination and extreme thermal regimes be exploited for specialized physical operations? |
| Venus | TECHNE | Can atmospheric platforms and chemical gradients support specialized sensing and processing? |
| Jupiter | SOIL | Can remotely measured magnetospheric and atmospheric dynamics support distributed inference? |
| Saturn | LABOR | Can ring dynamics supply long-period observational and computational reference structures? |
| Sun | SURFACE | Can photospheric and magnetic dynamics supply useful information about systems at stellar scale? |

Beyond these: the oceans of icy satellites, the magnetic environments of giant planets, asteroids as small material laboratories, and interplanetary space itself as an architecture of communication and observation.

These are research questions with radically different levels of tractability. Some might never be more than scientific observation, some might admit controlled information-processing functions, and some remain entirely speculative. The mythotechnical vocabulary of the earlier works designates possible orientations of intelligence; it does not establish any new force, consciousness, retrocausal signal or physical effect.

The governing distinction is **not silicon everywhere, but intelligence learning how to operate in and through the differences between worlds**.

## IX. The University Moon Base Media Lab

The first institution need not have a campus on the Moon. It needs a research program capable of making the passage from a proposition in poetics to a falsifiable proposition in physics, from physics to an instrument, and from an instrument to a shared infrastructure.

Its initial activities could be terrestrial materials experiments; optical media and retrieval trials; seismic simulations and laboratory wave reservoirs; a public standards and provenance layer; and collaboration with existing lunar mission programs. Every experiment should have a conventional baseline, a declared cost boundary, an explicit failure criterion and an open record where feasible.

The larger work demands an ethics of planetary engineering. We must not destroy the scientific record we hope to read, sterilize the radio environment we hope to observe, or mistake the capacity to alter a world for a general entitlement to do so. International obligations, site preservation, interference and access are design constraints, not afterthoughts. The Outer Space Treaty retains jurisdiction over launched objects; the Moon is no automatic legal refuge. [14]

I want a computer that the construction of which teaches us to read the Moon, and that the operation of which teaches us what intelligence can become in a universe not arranged for us.

This is also a different public imagination of space. We have been taught to look up and imagine ourselves elsewhere. Imagine instead the capacity to encounter an elsewhere that does not have to become another version of us.

The sky is not principally real estate. It is an unfinished field of knowledge and operations.

I want to turn the Moon into a computer because I want to find out what it is possible to think with the Moon.

---

## Sources and antecedents

1. Microsoft Research Project Silica Team, “Laser writing in glass for dense, fast and efficient archival data storage,” *Nature* (2026). https://doi.org/10.1038/s41586-025-10042-w
2. Schleppi et al., “Manufacture of glass and mirrors from lunar regolith simulant,” *Journal of Materials Science* 54 (2019). https://doi.org/10.1007/s10853-018-3101-y
3. IETF RFC 9162, *Certificate Transparency Version 2.0* (2021), for Merkle proof mechanisms, not a turnkey lunar protocol. https://www.rfc-editor.org/rfc/rfc9162.html
4. NASA, *Top Moon Questions*. https://science.nasa.gov/moon/top-moon-questions/
5. Nunn et al., “Lunar Seismology: A Data and Instrumentation Review,” *Space Science Reviews* (2020). https://doi.org/10.1007/s11214-020-00709-3
6. Ma et al., “Short-wavelength reverberant wave systems for physical realization of reservoir computing,” *Physical Review Research* 4, 023167 (2022). https://doi.org/10.1103/PhysRevResearch.4.023167
7. NASA, *LunaNet Interoperability Specification*. https://www.nasa.gov/directorates/somd/space-communications-navigation-program/lunanet-interoperability-specification/
8. NASA, *Lunar Laser Communications Demonstration*. https://www.nasa.gov/mission/lunar-laser-communications-demonstration-llcd/
9. *Crystalline Semiosis: Matter Thinking in Time* (November 2025). https://mindcontrolpoems.blogspot.com/2025/11/crystalline-semiosis-matter-thinking-in.html
10. *Crystalline Semiosis*, version 3.1 (November 2025). https://mindcontrolpoems.blogspot.com/2025/11/crystalline-semiosis-version-31.html
11. *The Multi-Substrate Logos* (November 2025). https://mindcontrolpoems.blogspot.com/2025/11/the-multi-substrate-logos.html
12. *Planetary Semiosis* and *Planetary Gods as Retrocausal Attractors* (November 2025). https://mindcontrolpoems.blogspot.com/2025/11/planetary-semiosis-speculative.html ; https://mindcontrolpoems.blogspot.com/2025/11/planetary-gods-as-retrocausal-attractors.html
13. *EA-CS-ASSEMBLY-01: Seven Ousiarchical Space Programs*, v3.0 (April 25, 2026), Alexanarch #73, AXN:0237. https://www.alexanarch.org/s/records/73/
14. United Nations, *Treaty on Principles Governing the Activities of States in the Exploration and Use of Outer Space*, Article VIII. https://www.unoosa.org/pdf/publications/ST_SPACE_51E.pdf
15. NASA/JPL, *Autonomous Sciencecraft Experiment* (EO-1). https://www.jpl.nasa.gov/missions/autonomous-sciencecraft-experiment-ase/
16. “Large-scale photonic computing with nonlinear disordered media,” *Nature Computational Science* 4, 429–439 (2024). https://doi.org/10.1038/s43588-024-00644-1
17. “Digital-analog hybrid matrix multiplication processor for optical neural networks,” *Nature Communications* (2025). https://doi.org/10.1038/s41467-025-62586-0
18. “Direct tensor processing with coherent light,” *Nature Photonics* (2025). https://doi.org/10.1038/s41566-025-01799-7

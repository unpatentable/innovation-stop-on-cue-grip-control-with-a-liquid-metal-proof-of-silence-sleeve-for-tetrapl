# Stop-on-Cue Grip Control with a Liquid-Metal Proof-of-Silence Sleeve for Tetraplegia

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Brain-Computer Interfaces](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=brain-computer-interfaces)

---

### Why We Invented This Technology
About 10.85 million people live with cervical spinal cord injury (a secondary citation in a 2024 medRxiv paper, covering all severities). An unknown share have no useful hand grip, so they depend on others to eat, wash, dress and manage a catheter, and if nothing changes, many will never learn that some of their hand's nerve signals survive. The key discovery is 'Multidimensional motor unit control after paralysing spinal cord injury using non-invasive recordings' (Nature Human Behaviour, 25 November 2026): skin electrodes picked up motor units that people without hand function could still control at will, and the preprint separated these from units firing on their own, possibly from spasticity. This builds on a 2024 study in Brain that found spared, task-related motor units in 8 of 8 people with C5-C6 motor-complete injuries. The evidence is still early: the samples are small, only one participant in the 2026 study was motor complete, and the recordings relied on dense electrode grids and specialist decoding. The best everyday options today are cuffs, wrist-driven splints and carers, with stimulation therapy or surgery for some; these help, but to our knowledge none gives an ordinary clinic or home an affordable way to find surviving hand signals, tell them from spasm and turn them into a dependable grip. Our four searches found no evidence of such a low-cost product, but did not rule one out.

### The Innovation
## Abstract
Muscle-controlled grips normally treat activity as the command, so a spasm can look like intent. This design reverses that. A low-cost forearm sleeve finds faint signals by testing whether they *stop* when the user is cued at an unpredictable moment. The same test, passed twice, authorises a soft pneumatic glove to close. Verified electrical silence then holds the grip, and any effort, spasm, stretch or sleeve fault opens it. Liquid-metal channels embedded in the silicone carry the signals, measure stretch and act as a marine-style kill cord. For spasms with memoryless durations, calculated false closure is at most 2.7% per spasm. Estimated parts cost is about $480, using existing components.

## Background & Prior Work
A [150-electrode sleeve study](https://www.medrxiv.org/content/10.1101/2021.02.24.21250962v1.full) showed voluntary motor-neuron activity without visible hand movement in a person with tetraplegia. A [tetraplegia EMG interface](https://www.researchgate.net/publication/308124783_A_Novel_EMG_Interface_for_Individuals_With_Tetraplegia_to_Pilot_Robot_Hand_Grasping) already uses two thresholds with a hold state between them. [Neurosleeve](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12357196) separates voluntary activity from tremor by frequency. None of the excerpts reviewed describes random stop-cue authentication.

Everyday practice is a utensil cuff or tenodesis splint. The cuff does not grip, and the splint needs wrist extension. The nearest powered incumbent is MyoPro, and this design should cost roughly 46 times less.

**Basis:** MyoPro Motion G's 2025 Medicare fee is [$67,453](https://ir.myomo.com/~/media/Files/M/Myomo-IR/reports-and-presentations/myomo-aug-2025-investor-presentation-v1.pdf); this design is $480 parts × 3 markup = $1,440 (estimate); 67,453 ÷ 1,440 ≈ 47. MyoPro also powers the elbow; this design does not.

## Competitive Landscape & Strategic Edge
Myomo sells powered arm braces, research groups build dense electrode sleeves, and consumer suppliers sell inexpensive pneumatic rehabilitation gloves. These groups rarely meet: the braces are expensive, the sleeves stay in laboratories, and the gloves usually lack intent sensing. The shared blind spot is the assumption that better classification of *activity* will solve spasm. Marine practice suggests another route. An engine-order telegraph requires an answer-back before an order is trusted, and a kill cord stops the engine when the link is lost. Applying both to grip gives a rule with a calculable error ceiling, no training dataset and a release path that does not depend on software.

## Core Concept
**Inverted principle.** A spasm can start like an effort, but it has no reason to end at a randomly chosen instant. The authenticated event is therefore *cessation on request*. Cues use a light and a vibrator at the collarbone, above the injury, because forearm vibration might not be felt and could itself trigger reflexes.

**Sleeve.** A 1.5 mm silicone sleeve (Shore 00-30 to A-10) carries eight bipolar pairs of 10 mm Ag/AgCl or stainless electrodes at 20 mm spacing. Four pairs lie over finger flexors and three over extensors. One guard pair lies over brachioradialis to flag arm-movement crosstalk. Leads are moulded channels filled with EGaIn (75.5% gallium, 24.5% indium), terminated in nickel-plated or stainless pins; aluminium is excluded because gallium embrittles it. Beside the leads, 0.1–0.3 mm away but insulated from skin and electrodes, runs a separate EGaIn **witness loop**. It is 0.4 m long with a 200 × 100 µm cross-section, and it crosses the front of the wrist. Its resistance is 29.4×10⁻⁸ × 0.4 / 2×10⁻⁸ ≈ 5.9 Ω. At constant volume, ΔR/R ≈ 2ε for small strain, so 1 mA gives 5.9 mV at rest and about 118 µV per 1% strain. A 24-bit converter (ADS1220 class) reads this at ≥600 samples/s. A biopotential converter (ADS1299 class) records EMG at 2,000 samples/s, filtered to 20–450 Hz with mains notches. Its 6 nA contact-check tone sits at 500 Hz, outside that band.

**Finder mode (about 5–8 minutes per attempted movement).**
1. Record 60 s of rest to obtain baseline power P₀ for each channel.
2. Run 40 trials: "try to close", then a stop cue after a random delay, then 3 s rest. Add 10 sham stop cues during rest to expose startle responses.
3. For each channel, compute Q = mean[ln P(1 s before stop) − ln P(0.5–1.5 s after stop)].
4. Redraw the stop times 10,000 times from the same random schedule and recompute Q. Accept channels with p < 0.00125 (0.01 ÷ 8 channels) and no sham response.
5. Rank channels by stop time and repeatability, *not* by amplitude. A large signal that will not switch off is rejected.

With 400 Hz effective bandwidth and 40 s in each condition, there are about 32,000 independent samples per condition. The power-ratio standard deviation is √(4/32,000) ≈ 1.1%. Four deviations correspond to 0.42 µV RMS of muscle signal beneath an assumed 2 µV noise floor. This is an ideal stationary-noise limit; a practical target is 1 µV. Finder results may be useful even if no channel is strong enough for live control.

**Grip authorisation.** Live control uses a 0.5 s window. "On" is power above 1.28 P₀ (four deviations, about 1.1 µV) and "off" is below 1.14 P₀. Channels should preferably exceed 2 µV.
1. The user attempts to close. The controller waits a random D, uniform over 0.8–2.4 s, then cues "stop".
2. Activity must persist until the cue and end 0.2–1.2 s after it, corrected for window delay.
3. The glove pre-fills to 10 kPa, a light contact. A "go" cue requires renewed effort within 1.5 s, followed by a second random stop.
4. Success inflates the glove to a user-set 20–60 kPa. Failure vents it.

**Stretch-first veto.** If witness strain rate exceeds 3%/s during the 20–150 ms before EMG onset, the burst is treated as reflexive and the attempt restarts. For signals too weak to time precisely, movement within the preceding 0.5 s triggers the veto. A 30° wrist extension at a 25 mm radius lengthens the path by about 13 mm, so the relevant stretch is readily visible.

**False-closure bound.** For a spasm with memoryless duration and ending rate x, one-round acceptance is e^(−0.2x)(1−e^(−x))(e^(−0.8x)−e^(−2.4x))/(1.6x). Its maximum over *all* x is 0.165. Two independent rounds give at most 0.027, even assuming spasm activity always returns on "go". A single-threshold controller would close on every above-threshold spasm, about 37 times more often. For arbitrary spasm durations the per-round ceiling is 1.0/1.6 = 0.625, or 0.39 over two rounds. Widening the range of D lowers it.

**Silence holds, activity opens.** Once closed, the user relaxes completely, avoiding fatigue of weak motor units. Silence is trusted only when *proven*: the witness loop is intact, every active electrode returns its contact tone, and noise remains above 0.5 P₀. A channel that is too quiet is treated as faulty. Power above 2 P₀ for two successive 100 ms windows eases pressure to 50%; persistence for another 300 ms vents fully. Weaker deliberate effort is detected with the 0.5 s window. A supervised reaching rehearsal sets the final threshold at the larger of the statistical limit or 1.2 times the 99.9th percentile of movement activity. If that exceeds half the user's comfortable effort, use is restricted to tasks with the arm supported.

**Kill-cord hardware.** The glove connects through a *normally open* vent valve that must be energised to hold pressure. A window comparator on the witness loop (open or short) and a watchdog timer directly gate the valve driver. Sleeve removal that breaks the loop, power loss or processor failure therefore opens the grip without software. A magnetic breakaway air connector, pulled by the teeth or other arm, provides manual release. A mechanical relief valve limits pressure to 70 kPa, and elastic cords open the fingers.

**Optional higher-risk embodiment.** One-round authorisation is faster, but its false-closure bound rises to 16.5%. It should be limited to soft, light objects.

## Physics & Logical Feasibility
EGaIn melts near 15.5 °C, so channels stay liquid indoors; cold-stored sleeves need warming. Witness-loop heating is only 5.9 µW. For about 100 mL of glove volume at 60 kPa, a 2 mm vent should remove most grip force in 0.2–0.4 s, with fingers opening in about 1 s (estimates). A 3 L/min pump supplies the roughly 160 mL of free air in 3–5 s. Authorisation plus filling takes about 8 s, which is acceptable once per grasp but not for catching objects.

The critical assumption is that the user can stop muscle activity within 1.2 s. Some people with spinal cord injury cannot, and the finder will exclude those channels. The glove also cannot overpower a strong spasm of the user's own fingers. It only stops adding force.

## Implementation Readiness & Key Constraints
All components exist; integration and human validation do not.
- **Months 0–6:** Mould sleeves; test 10,000 stretch cycles at 30% strain, leakage, washing, vent timing and injected faults.
- **Months 6–15:** Ethics-approved supervised study with 10–12 participants, comparing stop-on-cue with threshold control during natural and clinician-elicited spasms.
- **Months 15–24:** Supervised home pilot and design-file release.

Estimated budget is $245,000: sleeve and electronics $45,000; glove $25,000; safety testing $50,000; human studies $80,000; documentation $30,000; contingency $15,000. This excludes full regulatory clearance and commercial tooling. Main dependencies are clinical partners, battery-isolated electronics and repeatable electrode placement. Printed landmarks at the elbow crease and wrist guide placement, and a two-minute finder check confirms it each day.

## Utility & Purpose
The immediate users are people with cervical spinal cord injury who retain faint forearm control but lack a useful grasp, particularly those without the wrist extension needed for a tenodesis splint. An occupational therapist can use finder mode to document hidden, controllable activity without needles or dense arrays. At home, the same sleeve can operate a glove for holding a spoon, toothbrush, washcloth or grooming tool. Because holding requires relaxation, users need not sustain a tiring contraction throughout a task. Early use should exclude hot drinks, blades and transfers, because safe opening can still mean a dropped object. Wrist tethers retain light utensils.

## Potential Applications & Impact
Stop-on-cue testing could serve as an enabling module for other interfaces. It could gate functional electrical stimulation, powered wheelchairs, communication switches or prosthetic hands wherever involuntary activity causes false commands. Stimulation use would require artefact blanking and separate safety testing. In research, stop-time ranking offers a simple outcome measure for trials seeking to strengthen residual pathways, complementing amplitude and strength scores.

The wider effect could be a change in interface evaluation: reporting the probability that involuntary activity can pass authentication, instead of classifier accuracy alone. Proof-of-silence could also help any biosignal device in which a disconnected sensor resembles a resting user. Open publication would let clinics and small manufacturers build compatible sleeves.

## Market/Adoption Feasibility (If Applicable)
Estimated small-batch parts are: biopotential board $120, processor and strain converter $25, sleeve materials and electrodes $55, pneumatic glove $100, pumps, valves and pressure sensor $80, battery and isolation $60, cues and enclosure $40, totalling $480. A $1,440 price allows for assembly, testing and support, but regulatory costs could raise it. Clinics could share one finder unit and fit home units only to suitable users. Sleeves can be cast in printed moulds and filled by syringe; damaged ones are collected for metal recovery. Adoption barriers include reimbursement, therapist time, donning help and inconsistent consumer-glove quality, so incoming gloves need pressure and leak testing.

## Risk & Counterarguments
The strongest objection is that slow relaxation may exclude many users; prevalence must be measured, not assumed. Reaching may cause nuisance openings, while raised thresholds could make deliberate release harder, hence the independent breakaway release. Clustered spasms may violate the memoryless assumption, making 2.7% too optimistic. Insensate skin can be injured unnoticed: sleeve pressure should stay below 4 kPa, with skin inspection at least every two hours initially. Silicone or EGaIn exposure requires leak checks and replacement. Finder results must not be presented as proof of recovery potential. The device will need medical-device review, electrical-safety testing and private local storage of muscle data.

## Open Questions & Future Research Directions
What proportion of people with clinically complete injuries have channels that stop within 1.2 s, and does practice improve this? Real spasm-duration recordings should replace the memoryless model and optimise the cue-delay range. Researchers should test whether cues themselves alter spasm, whether fatigue slows stopping, and whether extensor channels outperform flexors. Engineering work should compare moulded EGaIn channels with printed liquid-metal composites, whose resistance may change less with strain and suit leads better than witness loops. Other questions include unaided donning, bathing-safe enclosures, children's sizing, and whether three short rounds outperform two longer ones. Trials should report failures, drops and unwanted closures, not only successful grasps.

## Novelty Threshold Justification
**Medium Novelty:** a cross-domain synthesis with a distinct central mechanism. EMG orthoses, liquid-metal electrodes, strain sensing and grip-hold states are individually known and not claimed as new. The closest control art is the [two-threshold tetraplegia interface](https://www.researchgate.net/publication/308124783_A_Novel_EMG_Interface_for_Individuals_With_Tetraplegia_to_Pilot_Robot_Hand_Grasping); [WO2017062755A1](https://patents.google.com/patent/WO2017062755A1/en) addresses assisted hand opening despite involuntary flexion. The new combination is (1) selecting and authorising channels by cessation after randomly timed cues, (2) holding only during verified silence, with activity causing release, and (3) using an embedded liquid-metal loop as both stretch witness and hardware kill cord. Searches covered excerpts, not full claims, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [Forearm sleeve array in tetraplegia, medRxiv 2021](https://www.medrxiv.org/content/10.1101/2021.02.24.21250962v1.full)
- [EMG interface for robot grasping](https://www.researchgate.net/publication/308124783_A_Novel_EMG_Interface_for_Individuals_With_Tetraplegia_to_Pilot_Robot_Hand_Grasping)
- [WO2017062755A1](https://patents.google.com/patent/WO2017062755A1/en)
- [US 12357196, Neurosleeve](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12357196)
- [EGaIn EMG electrodes, Polymers 2023](https://doi.org/10.3390/polym15183692)
- [EGaIn/Ecoflex strain sensor](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9967902/)
- [Myomo investor presentation, August 2025](https://ir.myomo.com/~/media/Files/M/Myomo-IR/reports-and-presentations/myomo-aug-2025-investor-presentation-v1.pdf)

**Prior art searched:**
1. "EMG controlled hand orthosis or neuroprosthesis tetraplegia distinguish voluntary contraction from spasm by requiring user to relax muscle on cue before grip command accepted, patent". Used: tetraplegia interface, WO2017062755A1, Neurosleeve.
2. "liquid metal EGaIn stretchable sleeve simultaneous EMG electrodes and strain sensor detect spasticity reflex versus volitional muscle activity spinal cord injury forearm". Used: medRxiv sleeve, Polymers electrode, PMC9967902.
3. "MyoPro myoelectric orthosis Medicare fee L8701 L8702 payment amount EMG hand grasp spinal cord injury spasticity limitation". Used: Myomo presentation.

Component specifications, marine analogies and conventional-aid descriptions are from model recall.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/stop-on-cue-grip-control-with-a-liquid-metal-proof-of-silence-sleeve-for-tetraplegia)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-stop-on-cue-grip-control-with-a-liquid-metal-proof-of-silence-sleeve-for-tetraplegia)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-stop-on-cue-grip-control-with-a-liquid-metal-proof-of-silence-sleeve-for-tetraplegia)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Stop-on-Cue-Grip-Control-with-a-Liquid-Metal-Proof-of-Silence-Sleeve-for-Tetraplegia.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Stop-on-Cue-Grip-Control-with-a-Liquid-Metal-Proof-of-Silence-Sleeve-f.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Stop-on-Cue-Grip-Control-with-a-Liquid-Metal-Proof-of-Silence-Sleeve.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/sdUwnt6PrQIaUgASRCgAe8yeNZD4Qo6YHB60JowH4-U)
- [View Implementation Guide on Arweave](https://arweave.net/Og3H5JlWR7ybFm0hQJQ7jTTB_H5xdhKa4tQ8IhAcLRI)

**Suggested Citation:**
> Unpatentable.org (2026). *Stop-on-Cue Grip Control with a Liquid-Metal Proof-of-Silence Sleeve for Tetraplegia.* Defensive Publication Series.
> https://unpatentable.org/innovation/stop-on-cue-grip-control-with-a-liquid-metal-proof-of-silence-sleeve-for-tetraplegia

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Brain-Computer Interfaces",
  "published": "2026-12-28",
  "arweave_main_tx": "sdUwnt6PrQIaUgASRCgAe8yeNZD4Qo6YHB60JowH4-U",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Og3H5JlWR7ybFm0hQJQ7jTTB_H5xdhKa4tQ8IhAcLRI",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

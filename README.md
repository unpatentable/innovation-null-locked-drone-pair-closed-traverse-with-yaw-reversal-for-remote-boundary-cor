# Null-Locked Drone-Pair Closed Traverse with Yaw Reversal for Remote Boundary Corner Surveys

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [City Planning Tools](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=city-planning-tools)

---

### Why We Invented This Technology
Docket: open problem #12478 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Two ordinary multirotors each carry a "plumb pod": a pendulum-levelled laser dot, a narrowband camera and a raw-logging GNSS receiver. Each drone null-locks its gravity-defined dot onto a different boundary monument at the same time. Double-differenced carrier phase between the two pods then gives a direct corner-to-corner vector, with no base station or bundle adjustment. Leapfrogging the pair around the parcel produces a closed, braced traverse whose loop misclosure and least-squares statistics demonstrate ALTA/NSPS Relative Positional Precision. Four-heading yaw reversal cancels every body-fixed bias, so pods need no calibration. Output is ordinary GNSS vectors that surveyors adjust in the software they already use. Covered monuments still need a separate exposure step.

## Background & Prior Work
ALTA/NSPS Land Title Surveys require corner precision of 2 cm + 50 ppm at 95% confidence, estimated from a correctly weighted least-squares adjustment. The 2016 and 2021 standards allow photogrammetry and remote sensing under Table A Item 15 only for features "excluding boundaries". RTK/PPK drone photogrammetry reaches centimetre-class accuracy, but it yields block-adjusted coordinates whose formal covariances surveyors distrust.

Hovering an RTK drone over a mark is published. US 11,725,940 B2 centres by downward camera and assigns the drone's coordinates to the landmark. CN-115574789-A discloses a laser device for an RTK drone hovering over a ground target (abstract only seen). US 9,592,912 and US 3,765,770 use an upward beam from the mark. All give single radial positions from a distant base. None found discloses simultaneous two-corner occupation, corner-to-corner double differences, loop closure or yaw reversal.

## Competitive Landscape & Strategic Edge
Incumbents are field crews with robotic total stations and RTK rovers. Drone-mapping vendors and gig-pilot networks sell orthomosaics, not boundaries. Layout robots and drone-staking firms target construction sites. The blind spot is that everyone treats the drone as a camera or as a radial rover tied to a base. ALTA precision is relative, though, and the profession's trusted proof is closure. A drone pair that measures the same corner-to-corner vectors and loop misclosures as a traverse speaks the surveyor's evidentiary language. It needs no new software or training and never touches the monument. It complements monument-recovery tools and does not compete with them.

## Core Concept
**Hardware (all off-the-shelf).** Two multirotors with at least 0.6 kg payload each carry an identical plumb pod.
- **GNSS:** a multi-band receiver (ZED-F9P or mosaic-X5 class) logs raw carrier phase at 10 Hz. Its antenna sits on a mast directly above the pod axis, about 0.3 m up.
- **Laser:** a Class 2, 520 nm plumb-dot module of the kind used in construction lasers. It has an eddy-current-damped pendulum, ±4° range and about ±0.3 mrad accuracy. It hangs in a passive cardan cradle (±25°) so wind tilt never saturates it.
- **Camera:** a 5 MP global-shutter monochrome camera behind a 520 ± 5 nm bandpass filter, giving about 1 mm ground sampling at 5 m. It runs at 20 Hz, with the laser toggled on alternate frames for frame differencing.
- **Timing:** frames are stamped through the receiver's event input.

**Gravity-null occupation.** The remote surveyor clicks the monument's punch mark once in a stacked image, and template tracking follows it afterwards. With antenna position p, tilt lever correction C, hover height H and image offset d (mark minus dot, in local east-north), the mark satisfies, every epoch:

m = p(t) + C(t) − (H/g)·p̈(t) + d(t)

The third term arises because the pendulum follows specific force, not true vertical. Its mean over a window T is H·Δv/(gT), which is small and directly correctable from carrier-phase velocity. An outer loop shifts the hover setpoint every 2 s: r ← r + κ·d̄, with κ ≈ 0.3. Two stability arguments apply:
- **Null loop:** V = ‖d̄‖² satisfies V₍k+1₎ ≤ (1−κ)²·V₍k₎ plus a bounded disturbance, so the mean offset is ultimately bounded at about 2 cm (estimate).
- **Pendulum:** E = ½Jθ̇² + mgℓ(1 − cos θ) has Ė = −cθ̇² ≤ 0, so the dot converges to apparent vertical.

Because the mean offset is nulled, 2% scale error and 2° heading error contribute under 1 mm. Parallax between dot and mark vanishes at coincidence.

**Four-face yaw reversal.** Each occupation is a set of four 60 s faces at headings 0°, 90°, 180° and 270°. Any body-fixed horizontal bias β enters the result as R_z(ψ)·β and sums to zero over the four faces. Such biases include pendulum collimation times H, antenna phase-centre offset, accelerometer-induced tilt bias and camera misalignment. The face residuals also estimate β each set. This gives a built-in health check and removes any calibration or upkeep.

**Simultaneous pair vector.** Drone A null-locks over corner i while drone B null-locks over corner j. Post-processing both raw logs in moving-base mode (RTKLIB supports this) gives the epoch baseline. Adding each pod's C, d and acceleration terms gives the monument-to-monument vector b_ij. Its 3×3 covariance comes from the face scatter, inflated for autocorrelation. The baseline is under 1 km and simultaneous, so atmospheric and orbit errors cancel and no reference station is needed. Orientation and scale are inherited from the satellite frame.

**Leapfrog closure.** A holds while B advances, then B holds while A advances, around the perimeter and back to the start. Diagonals are added so every corner has at least three vectors and is occupied by both pods. The mission certificate is

W = max over pairs of RPP_ij / (0.02 m + 50×10⁻⁶·D_ij)

Each added vector contributes positive-semidefinite information, so W cannot increase. The planner adds the vector that most reduces W. It stops when W ≤ 0.7 and all loop misclosures pass a 95% test.

**Stitching and interface.** The workflow has four steps.
1. One drone flies a standard RTK mapping block at 40–60 m, giving 1–1.5 cm ground sampling.
2. The deed or plat traverse is best-fitted by a four-parameter transform to candidate marks. The surveyor remotely accepts or rejects each one.
3. The pair traverse runs. Its vectors are exported in formats existing adjustment packages import (for example STAR*NET vector records), together with RINEX files and a time-lapse of the dot on each mark.
4. The occupied monuments serve as photo-identified control for the mapping block. Improvements and encroachments are thereby tied to the adjusted boundary.

The surveyor then certifies in the usual way.

**Covered monuments.** Low hover at 1–2 m clears leaf litter by downwash. For soil- or asphalt-covered corners, the pod parks its dot on the record-fit search position. Anyone already at the property can then scrape at the dot without training. Where nobody is present, existing drone magnetometer or exposure tools are required. Otherwise the corner is reported as not recovered.

**Optional embodiment.** One pod rests landed at an open-sky spot as a static reference while the other occupies corners. This is simpler, but it is radial and loses closure, so re-occupations must substitute.

## Physics & Logical Feasibility
All figures below are estimates derived from the stated parameters.
- **Specific-force bias:** with H = 5 m, Δv ≤ 0.2 m/s and T = 60 s, the bias is at most 1.7 mm per face before correction.
- **Per-axis budget for a vector:** the averaged short-baseline double difference contributes about 3 mm. Each end adds roughly 1 mm plumb residual after reversal, 2 mm mark identification and 1.5 mm tilt lever (0.3 m × 0.3°). The total is about 5 mm.
- **Resulting precision:** the 95% semi-major axis is about 2.45 × 5 ≈ 12 mm, against an allowance of 25 mm at 100 m.
- **Dot visibility:** 1 mW in a 4 mm spot gives about 80 W/m². Sunlight through a 10 nm passband gives about 15 W/m², so the dot stands roughly 5:1 above background before frame differencing.

Lyapunov stability guarantees centring and convergence. The 95% certificate is statistical and rests on redundancy and closure. Exposing buried monuments is outside this principle. The method needs a vertical line of sight to the mark and open sky at hover height.

## Implementation Readiness & Key Constraints
The roadmap has four phases.
1. **Months 0–4:** build three pods and a moving-base post-processing pipeline. Bench-test the pendulum and camera.
2. **Months 4–8:** tune the hover-null loop on two open-autopilot airframes. Validate vectors against an NGS calibration baseline and total-station truth.
3. **Months 8–12:** pilot surveys run in parallel with conventional ALTA crews under a licensed surveyor.
4. **Months 12–18:** engage state boards and title insurers.

The estimated budget is about $230k: $60k for hardware, $150k for engineering and $20k for validation. The main dependencies are regulatory and environmental.
- Two aircraft need two remote pilots or a waiver under current FAA rules.
- Fully unattended operation depends on beyond-visual-line-of-sight approvals.
- Wind is limited to about 6 m/s.
- The dot must be detectable on dark or wet surfaces.
- Each state defines "responsible charge" for remote supervision differently.

## Utility & Purpose
Commercial closings wait weeks for crews, and boundary fieldwork drives much of the fee. This method replaces the crew's corner measurements with a one-to-two-hour flight from the public right-of-way or a dock. A licensed surveyor directs it remotely and certifies from raw, independently reprocessable observations. Estimated cost per parcel is $900–1,800 including surveyor review, where monuments are visible or exposed. That estimate is unvalidated. Beneficiaries include buyers, lenders, title insurers, short-staffed survey firms and rural or hazardous sites where mobilisation dominates cost. The method also works over snow, water margins and textureless pavement, where photogrammetric tie points fail.

## Potential Applications & Impact
Beyond ALTA surveys, the same vectors serve several uses.
- Mortgage and subdivision retracements.
- Construction control checks.
- Right-of-way monument inventories.
- Deformation baselines between marks on dams or landslides.
- Photo-control establishment without ground crews.

Each survey leaves a reusable data set: corner-to-corner vectors with covariances and imagery of each mark. Accumulated across neighbourhoods, these could tighten cadastral fabrics and make later retracements cheaper. The reversal-plus-null idea generalises to any hovering metrology task where calibration upkeep blocks adoption. Longer term, closure-certified aerial traverses offer regulators a concrete, testable basis for admitting remote methods to boundary work. That basis is evidence of the same kind boards already accept, not a new statistical claim.

## Market/Adoption Feasibility (If Applicable)
A two-drone kit with pods is estimated at $15–30k. It amortises over hundreds of jobs and can be operated by existing gig-pilot networks. Adoption is designed to be the easy path. Surveyors receive vectors and closures in familiar form, click marks in a browser and keep their own adjustment and drafting tools. Pods self-check at every occupation. The barriers are board and insurer acceptance and the fieldwork language in the standards. Search results indicate the 2026 ALTA/NSPS standards revise the fieldwork and Item 15 wording toward generally accepted professional practice. The exact text was not verified here.

## Risk & Counterarguments
- **Covered monuments.** These are the main gap. Without exposure, the method cannot describe or occupy them.
- **Mark quality.** Leaning or bent pins need the surveyor's judgment about what point is the corner.
- **Obstructions.** Dense canopy or deep urban canyons block the vertical sightline or degrade GNSS.
- **Optical dropout.** Bright or dark surfaces can swamp the dot. US 6,044,567 notes this weakness of laser plummets.
- **Not strictly needed.** Critics may argue PPK photogrammetry already suffices. The answer here is auditability and closure, not raw accuracy.
- **Monument setting.** Where a state requires monuments to be set, a ground action is still needed.
- **Flight safety.** Low hovers near people and traffic require operational mitigations.
- **Responsible charge.** Remote supervision may be contested in some states.

## Open Questions & Future Research Directions
- How do multipath and autocorrelation behave at 3–15 m hover heights, and what covariance inflation makes loop tests honest?
- How far can hover height rise, with telephoto optics and lock-in detection, before plumb and visibility errors dominate?
- Can a single pilot supervise both aircraft safely?
- Can the surveyor's mark click be assisted without weakening responsible charge?
- Could vertical closure support elevation certificates?
- How should vectors be fused with record evidence when monuments conflict?
- Which third aircraft or landed pod layouts speed up large parcels?
- What board-approved validation protocol, on calibration baselines, would generalise acceptance?

## Novelty Threshold Justification
**Medium Novelty.** The single-drone core is published. An RTK drone hovering over a mark with camera or laser centring appears in [US 11,725,940 B2](https://patents.google.com/patent/US11725940B2/en) and [CN-115574789-A](https://www.goveda.com/patent/CN-115574789-A). The concept was therefore narrowed away from the hover itself to three elements:
- simultaneous null-locked occupation of two corners, giving base-free corner-to-corner double-difference vectors;
- leapfrog loop closure with a monotone precision certificate;
- four-face yaw reversal with a specific-force-averaged pendulum estimator.

None of these appeared in the results found. No search targeted drone-pair traverses specifically, so that element rests on recall.

## References & Prior Art Checks
- 2021 ALTA/NSPS Minimum Standard Detail Requirements: https://cdn.ymaws.com/nsps.us.com/resource/resmgr/alta_standards/2021_Standards_20201030_grk.pdf
- 2026 standards summary (IPLSA): https://www.iplsa.org/uploads/1/4/1/2/141294891/2026_alta-nsps_iplsa_20260206.pdf
- US 11,725,940 B2: https://patents.google.com/patent/US11725940B2/en
- CN-115574789-A: https://www.goveda.com/patent/CN-115574789-A
- US 9,592,912: https://patents.justia.com/patent/9592912
- US 3,765,770: https://patents.google.com/patent/US3765770A/en
- Drone tandem paper: https://www.researchgate.net/publication/319413613_MAPPING_GNSS_RESTRICTED_ENVIRONMENTS_WITH_A_DRONE_TANDEM_AND_INDIRECT_POSITION_CONTROL
- US 6,044,567: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6044567
- From recall: RTKLIB moving-base mode; NGS calibration baselines.

**Prior art searched:**
1. "UAV RTK downward laser plummet hover over survey mark measure ground point coordinates without pole patent 'laser' centering unmanned aerial vehicle point measurement". Used: CN-115574789-A, US 11,725,940 B2, US 9,592,912 and US 3,765,770.
2. "drone pendulum self-leveling plumb laser spot nadir camera visual servo GNSS antenna 'survey' point occupation yaw reversal averaging 'flying' rover pole". No direct hit. Used: US 6,044,567 and the drone tandem paper.
3. "remote boundary survey drone property corner monuments RTK photogrammetry accuracy ALTA/NSPS 'relative positional precision' Table A item 15 'excluding boundaries'". Used: the 2021 standards and the IPLSA 2026 document.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/null-locked-drone-pair-closed-traverse-with-yaw-reversal-for-remote-boundary-corner-surveys)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-null-locked-drone-pair-closed-traverse-with-yaw-reversal-for-remote-boundary-corner-surveys)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-null-locked-drone-pair-closed-traverse-with-yaw-reversal-for-remote-boundary-corner-surveys)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Null-Locked-Drone-Pair-Closed-Traverse-with-Yaw-Reversal-for-Remote-Boundary-Corner-Surveys.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Null-Locked-Drone-Pair-Closed-Traverse-with-Yaw-Reversal-for-Remote-Bo.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Null-Locked-Drone-Pair-Closed-Traverse-with-Yaw-Reversal-for-Remote-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Xd-g-G3G_7NKF0COvhy_HoT68pzY1NHsH_67RnauP58)
- [View Implementation Guide on Arweave](https://arweave.net/V5ao4TK_4PhzDDtZnE0iMDNpiwtKm7RgfXceXye7WW4)

**Suggested Citation:**
> Unpatentable.org (2026). *Null-Locked Drone-Pair Closed Traverse with Yaw Reversal for Remote Boundary Corner Surveys.* Defensive Publication Series.
> https://unpatentable.org/innovation/null-locked-drone-pair-closed-traverse-with-yaw-reversal-for-remote-boundary-corner-surveys

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "City Planning Tools",
  "published": "2026-12-13",
  "arweave_main_tx": "Xd-g-G3G_7NKF0COvhy_HoT68pzY1NHsH_67RnauP58",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "V5ao4TK_4PhzDDtZnE0iMDNpiwtKm7RgfXceXye7WW4",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

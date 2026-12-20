# Space Environment

This page covers what the orbit does to a CubeSat once the launch is over: vacuum, the thin atmosphere and the Sun's hold on it, atomic oxygen, radiation and where it comes from, charging, and meteoroids and debris – and how to turn an orbit, a launch date and a lifetime into numbers a design can be checked against. Heat from the Sun and the Earth is on [Thermal](thermal.md), launch loads are on [Structure](structure.md) and [AIT](ait.md), and what the electronics do about radiation is on [OBC](obc.md) and [EPS](eps.md).

A CubeSat team rarely chooses its environment. The launch sets altitude and [inclination](../references/glossary.md#inclination), the schedule sets where in the [solar cycle](../references/glossary.md#solar-cycle) the mission flies, and the mission sets how long it has to last. Those four inputs decide everything on this page, so the first step is to write them down and the second is to revisit this page whenever one of them changes.

## What the Orbit Decides

| Environment | Driven mostly by | What it threatens | Where it is covered |
| --- | --- | --- | --- |
| Vacuum | Being in space at all | Materials, lubricants, cooling | [Structure – Outgassing](structure.md#outgassing) |
| Sunlight, albedo, Earth infrared | [Beta angle](../references/glossary.md#beta-angle), altitude, attitude | Temperatures, power | [Thermal – Thermal Environment in Orbit](thermal.md#thermal-environment-in-orbit) |
| Neutral atmosphere | Altitude, solar activity | Lifetime, pointing, orbit prediction | [Below](#the-atmosphere-and-the-sun) |
| Atomic oxygen | Altitude, which faces look forward | Exposed polymers, composites, coatings | [Below](#atomic-oxygen) |
| Trapped radiation | Altitude, inclination | Electronics, solar cells, detectors | [Below](#radiation) |
| Solar particles and cosmic rays | Inclination, solar cycle | Electronics | [Below](#radiation) |
| Plasma | Inclination | Discharges | [Below](#charging) |
| Meteoroids and debris | Altitude | Collision | [Below](#meteoroids-and-debris) |
| Magnetic field | Altitude, latitude | [Magnetorquer](../references/glossary.md#magnetorquer) authority, magnetometer use | [GNC – Magnetorquers](gnc.md#magnetorquers) |

The two orbits a CubeSat is most often offered sit at opposite ends of several rows. A deployment from the ISS is low and mid-inclination: drag and atomic oxygen are at their strongest, radiation at its mildest, and the mission is short whether the team wants that or not. A rideshare to a [sun-synchronous orbit](../references/glossary.md#sso) at 500–600 km is the reverse: more radiation, auroral plasma on every orbit, and a lifetime long enough to collide with the disposal rules.

## Vacuum

Vacuum is the one environment that does not depend on the orbit, and the site covers its consequences where they bite:

- Non-metallic materials [outgas](../references/glossary.md#outgassing), and the volatiles condense on optics and radiators. Screening limits, exemptions and bakeout are on [Structure – Outgassing](structure.md#outgassing).
- Clean metal surfaces pressed together can [cold weld](../references/glossary.md#cold-welding), which is why rails are hard anodized.
- There is no convection. Every watt leaves by conduction to a radiating surface – see [Thermal](thermal.md).

## The Atmosphere and the Sun

At CubeSat altitudes there is still enough gas to matter. [Atmospheric drag](../references/glossary.md#atmospheric-drag) sets the [orbital lifetime](../references/glossary.md#orbital-lifetime), produces a disturbance torque ([GNC – Disturbances](gnc.md#disturbances-and-space-environment)) and moves the spacecraft away from where last week's [TLE](../references/glossary.md#tle) says it is.

The density at a given altitude is not a constant. It follows the Sun's ultraviolet output, tracked by [F10.7](../references/glossary.md#f107), over the roughly 11-year solar cycle, and it rises sharply for a short time during geomagnetic storms. Three recent events show how large and how unpredictable that is:

- **The cycle itself was misjudged.** Solar Cycle 25 reached its maximum in October 2024 with a smoothed sunspot number of 161. The international prediction panel had expected 105–125.[^sidc-sc25]
- **A minor storm removed a launch.** On 3 February 2022 SpaceX launched 49 Starlink satellites into a very low initial orbit. Geomagnetic storms that NOAA classed as minor raised the density enough that 38 of them were lost.[^starlink-2022]
- **A severe storm was not forecast a day ahead.** The storm of 10–12 May 2024 was the strongest in more than 20 years, and an analysis of the whole LEO catalog found that the geomagnetic index used by density models was poorly predicted in both magnitude and duration even one day in advance.[^gannon]

For satellites that can maneuver, NOAA puts the difference between a quiet and an active Sun at about four reboosts a year against one every two to three weeks.[^swpc-drag] A CubeSat without propulsion simply comes down faster or slower. What follows from that:

- **Run lifetime estimates across solar-activity scenarios, not for one assumed cycle.** The BAC Orbital Lifetime notebook on [Launch – Space debris mitigation](launch.md#space-debris-mitigation) does this, and the tools the regulators accept are listed there.
- **Both ends of the band are a risk.** Near solar maximum a low deployment can end before commissioning is finished. Toward minimum the same orbit lasts several times longer, which is the case to check against the disposal rule. A mission launched in the second half of the 2020s flies into the declining phase of Cycle 25.
- **Expect orbit predictions to degrade during storms.** After the storm of March 1989, hundreds of tracked objects had to be identified again.[^swpc-drag] Pass times drift, and [conjunction](../references/glossary.md#conjunction) screening is less certain until the catalog catches up. See [Mission Operations – Conjunction Warnings](operations.md#conjunction-warnings).

## Atomic Oxygen

Between about 180 and 650 km the most abundant species is not molecular oxygen or nitrogen but single oxygen atoms, split from O₂ by solar ultraviolet light and too far apart to recombine. A spacecraft runs into them at orbital speed, which gives each atom about 4.5 eV on the forward-facing (ram) surfaces – enough to break chemical bonds.[^banks-ao]

- **What erodes:** hydrocarbon polymers and graphite. Kapton loses about 3.0 × 10⁻²⁴ cm³ per incident atom, and polyethylene is in the same range. That covers polyimide tape, most printed plastic parts and the resin and fibers of carbon-fiber panels.
- **What resists:** fluoropolymers such as FEP and PTFE erode far more slowly, and most metals and silicones form oxides that stay on the surface instead of leaving it.[^banks-ao]
- **How much:** thickness lost is the erosion yield times the number of atoms that arrive per unit area (the fluence). The ram face of NASA's Long Duration Exposure Facility collected 9.09 × 10²¹ atoms/cm², which by that arithmetic is about 270 µm of Kapton. The fluence for a given orbit, attitude and launch year comes from the same tools as the radiation numbers below.
- **Protection:** thin oxide coatings. The ISS solar array blankets carry 1300 Å of sputtered SiOx over their Kapton. Erosion then proceeds only at pinholes and scratches, undercutting the coating from each defect.[^banks-ao]

For a CubeSat this is a question about the outside surfaces only. It grows with time in orbit and with falling altitude, so a long mission deployed from the ISS with exposed polyimide on its ram face is the case that deserves the calculation. The same erosion, together with ultraviolet darkening and contamination, changes the optical properties thermal design depends on – see [Thermal – Passive Thermal Control](thermal.md#passive-thermal-control).

## Radiation

### Where it comes from

Three populations of energetic particles reach a spacecraft in [LEO](../references/glossary.md#leo):[^campola-learn]

- **Trapped particles** – protons and electrons held in the Earth's magnetic field, the Van Allen belts. The field is not a centered dipole, so over South America and the southern Atlantic the field is weak and the particle concentration is higher than anywhere else at the same altitude.[^campola-rha] This is the [South Atlantic Anomaly](../references/glossary.md#saa) (SAA). An ISS orbit passes through it and so does a sun-synchronous one, and operators commonly switch off non-essential equipment for the crossing. The region is drifting slowly northwest and its minimum has split into two lobes.[^nasa-saa]
- **Solar particles** – mostly protons from coronal mass ejections and heavy ions from flares. They arrive in discrete events, and their frequency follows the solar cycle.
- **Galactic cosmic rays** – nuclei of every element from hydrogen to uranium at energies around a GeV, arriving steadily from outside the solar system.

The Earth's field attenuates cosmic rays and solar particles at low latitudes and lets them in near the poles.[^campola-rha] That is why inclination matters as much as altitude: one worked example in NASA Goddard's guidance for small satellites puts a one-year low-inclination LEO mission at about 2 krad(Si) and a one-year polar mission at about 6 krad(Si) with an order of magnitude more single-event effects, from the SAA and from particles over the poles.[^campola-learn]

### What it does

- **[Total ionizing dose](../references/glossary.md#tid) (TID)** accumulates. Parameters drift, leakage rises and the part eventually fails. It is counted in krad(Si) and is the number a dose calculation produces.
- **[Displacement damage](../references/glossary.md#displacement-damage)** also accumulates, but from particles knocking atoms out of the crystal lattice instead of ionizing them.[^nasa-soa-avionics] It is counted as particle fluence, and it is what degrades solar cells – the reason their datasheets quote performance against 1 MeV electron fluence ([EPS – Cell technologies and efficiencies](eps.md#cell-technologies-and-efficiencies)). Optoelectronic parts are sensitive to it as well.
- **[Single-event effects](../references/glossary.md#see) (SEE)** are caused by one particle and can happen on the first day. Upsets, transients and functional interrupts corrupt or hang a device without damaging it. Latch-up, burnout and gate rupture destroy it unless the design intervenes. NASA's parts guidance adds that non-destructive does not mean non-disruptive.[^campola-learn] The taxonomy and the mitigations are on [OBC – The Radiation Environment](obc.md#the-radiation-environment-and-why-it-shapes-everything) and [EPS – Power Switching and Protection](eps.md#power-switching-and-protection).

### How much: a worked example

A published calculation for a small-satellite star tracker shows what the numbers look like and where they come from.[^sinclair-dyer] The orbit is 800 km, sun-synchronous, for five years. The environment is built in SPENVIS from the trapped proton model at solar minimum and the trapped electron model at solar maximum – each the worse case for its particle – plus solar protons at 80% confidence, and converted to dose behind aluminum.

| Path into the unit | Share of the view | Aluminum | Dose in 5 years |
| --- | --- | --- | --- |
| Chassis side wall | 53% | 2.5 mm | 9.34 krad |
| Spacecraft body | 25% | 10 mm | 0.64 krad |
| Lens | 22% | 20 mm | 0.39 krad |
| **Total** | | | **10.37 krad** |

Four things in that table carry over to any CubeSat:

- **The thin wall is the whole answer.** Nine tenths of the dose comes through the 2.5 mm side, where electrons still get through. A dose read from a curve at one "typical" thickness misses this.
- **Thickness stops paying.** Above about 4 mm of aluminum trapped protons dominate the dose, and beyond about 5 mm more aluminum has very little marginal benefit.[^sinclair-dyer]
- **Local shielding works where the wall is thin.** A 1 mm tungsten shell around the same unit cut the total to 2.71 krad.
- **The confidence level is a choice.** The authors use 80% for solar protons and note that 95% "may lead to significant radiation overdesign".

Set against that, the same paper's experience with commercial parts is that most tolerate 5 krad, many tolerate 20 krad or more and some fail before 1 krad, and that below a lifetime dose of 30 krad "a solution can probably be realized with commercial parts".[^sinclair-dyer] The PyCubed team's 10 krad(Si) threshold for a 300 km mission sits in the same band.[^pycubed] For a CubeSat flying one to three years in LEO, total dose is therefore a screening question, and single-event effects are the design question: a short mission can have a low dose and still be hit, and shielding does little against the particles that cause them.[^campola-rha]

### Putting numbers on your own mission

1. **Fix the inputs:** orbit, launch year, lifetime. Add a second orbit if the launch is not yet signed.
2. **Run an environment tool.** [SPENVIS](https://www.spenvis.oma.be/) and [OMERE](https://www.trad.fr/en/space/omere-software/) are free. Between them they cover trapped particles, solar particles, cosmic rays, dose behind shielding and atomic oxygen erosion. State the models and the confidence level next to every result.
3. **Read the dose at the shielding you really have,** unit by unit, thin paths first. A board behind a solar panel and a side wall is not the board next to an open aperture.
4. **Apply a margin.** The published "Careful COTS" method irradiates a unit to twice the expected mission dose and expects it to work afterwards.[^sinclair-dyer] ECSS-E-ST-10-12C sets out the European margin policy.
5. **Look for data before testing.** Somebody may already have irradiated the part – see [Radiation data and guidance](#radiation-data-and-guidance).
6. **Decide what to test.** Total dose is tested with gamma rays, displacement damage with protons or neutrons, and single-event effects with heavy ions or protons.[^campola-learn] For LEO, high-energy proton testing alone is typically sufficient, and one campaign covers total dose, displacement damage and some single-event effects. Heavy-ion testing is expensive and hard to book.[^sinclair-dyer]
7. **Design for the events anyway.** Current-limited switchable rails, watchdogs, error correction and a safe mode cost less than any test campaign and work against failures the test did not find.

NASA's guidance for small missions is to tailor this work to the mission's environment, application and lifetime, and to flow radiation requirements only to the functions that are critical or new, instead of either skipping it or applying it to every part.[^campola-rha]

## Charging

A spacecraft collects charge from the plasma around it. Two mechanisms are distinguished: **surface charging** of the exposed skin by electrons up to about 50 keV, and **internal charging**, in which electrons above about 10 keV stop inside cables, boards and isolated metal and build up over hours until something arcs. The second is the more damaging, because the discharge happens next to the circuit.[^nasa-hdbk-4002]

- **Low-inclination LEO is the mild case.** There the main cause of charging is the spacecraft's own solar array, and NASA's standard for it applies to power systems above 55 V at 200–1000 km and latitudes between −50° and +50°.[^nasa-std-4005] A CubeSat bus is far below that.
- **Polar orbits are not.** In the auroral zones, roughly 60–70° geomagnetic latitude, energetic electrons can charge a spacecraft above about 400 km to more than 400–500 V. Levels as high as about −3000 V have been reported, and the ADEOS-II satellite at about 800 km was lost to charging.[^nasa-hdbk-4002] A sun-synchronous CubeSat crosses both auroral zones on every orbit.
- **What to check** is cheap at CubeSat scale and has to happen at the design stage. Give every conductor a defined electrical reference – bonded to structure directly, through a bleed resistor or through a controlled circuit voltage – and leave no metal floating: the handbook treats anything isolated by more than 10⁸ Ω as a possible threat, asks for unused cables and conductors larger than 3 cm² or longer than 25 cm to be ground-referenced, and singles out metalized films coupled to structure only capacitively. On circuit boards and flex circuits it limits open, unused dielectric regions to about 0.3 cm², under its stated shielding assumptions. That figure is for boards, not for exterior insulation, where the handbook prefers conductive or charge-dissipative surfaces with a path to structure.[^nasa-hdbk-4002] [Structure – Non-metals and additive manufacturing](structure.md#non-metals-and-additive-manufacturing) gives the resistivity above which NASA advises against a polymer. The NOAA scale lists surface charging among the effects of geomagnetic storms at G3 and above.[^noaa-scales]

## Meteoroids and Debris

ESA's statistics page, in November 2026, gave about 47,620 objects regularly tracked and catalogued. Its model estimates are 68,450 objects larger than 10 cm, of which about 11,300 are active payloads, about 1.5 million between 1 and 10 cm, and about 230 million between 1 mm and 1 cm.[^esa-debris-stats] Collisions happen at orbital speeds – Iridium 33 and Kosmos 2251 met at 11.7 km/s in 2009 – and the catalog only reaches down to about 5–10 cm in LEO.[^esa-debris-about] Natural meteoroids outnumber debris only at sizes around 0.1–1 mm,[^esa-debris-about] and ECSS-E-ST-10-04C defines the models for both.

A CubeSat has no practical defense against an impact. What it can do is on two other pages:

- **Not add to the problem** – disposal within the required time, passivation and no released parts. See [Launch – Space debris mitigation](launch.md#space-debris-mitigation).
- **Answer when warned** about a tracked object. See [Mission Operations – Conjunction Warnings](operations.md#conjunction-warnings).

## Space Weather During Operations

The environment above is a climate. Operations deal with the weather, and NOAA's Space Weather Prediction Center publishes it on three scales:[^noaa-scales]

| Scale | Measures | Range | Effect on spacecraft, as NOAA lists it |
| --- | --- | --- | --- |
| G – geomagnetic storm | Kp index | G1 (Kp 5) to G5 (Kp 9) | G3: surface charging, increased drag in LEO, orientation corrections. G5: extensive charging, problems with orientation, uplink, downlink and tracking |
| S – solar radiation storm | Flux of protons at 10 MeV and above | S1 (10) to S5 (10⁵) | S3: single-event upsets, noise in imagers, slight loss of solar panel efficiency. S5: loss of control, star trackers unable to find sources, permanent panel damage |
| R – radio blackout | X-ray flux | R1 (M1 flare) to R5 (X20) | HF radio and navigation on the sunlit side of the Earth; no spacecraft effects are listed |

A G1 storm happens about 1,700 times in a solar cycle and a G5 about four times. What an operations team does with this:

- **Log the space weather with every anomaly.** A reset during an S-scale event or over the South Atlantic points to radiation. A reset anywhere else on a quiet day is more likely a bug. Without the position and the storm level in the log, the two cannot be told apart. See [Mission Operations – Anomaly Response](operations.md#anomaly-response).
- **Plot resets and memory errors on a map.** A cluster over the SAA and the poles is the signature of single-event effects, and the rate is a radiation measurement the mission gets for free.
- **Refresh orbital elements more often after a storm**, and expect conjunction data to be less certain.

## Writing It Down

An environment specification for a CubeSat fits on a page, and it belongs with the requirements ([Systems Engineering – Requirements you do not get to write](systems-engineering.md#requirements-you-do-not-get-to-write)). It states:

- the orbit or orbits assumed, the launch window and the design lifetime;
- total dose behind two or three representative shielding thicknesses, with the models, the confidence level and the margin;
- the approach to single-event effects: which functions must survive them and how;
- atomic oxygen fluence on the ram face, if anything erodible is exposed;
- the lifetime band across solar activity, and which end drives which requirement;
- the thermal hot and cold cases, by reference to the thermal analysis;
- the charging rules applied to the mechanical and harness design.

Update it when the launch changes. A slip of two years or a move from 400 km to 600 km changes most of the lines.

## Resources

### Environment models and tools

<!-- CSR-RESOURCES:START dev-space-environment-models-and-tools -->
- **[SPENVIS](https://www.spenvis.oma.be/)** `Link` – ESA's Space Environment Information System, run by the Royal Belgian Institute for Space Aeronomy: a web interface to models of trapped radiation, solar particles, cosmic rays, plasma, the atmosphere, and meteoroids and debris, with dose and single-event calculations. Free, registration required
- **[OMERE](https://www.trad.fr/en/space/omere-software/)** `Link` – Freeware from TRAD, developed with CNES support, for the radiation environment and its effects: particle fluxes, total dose, displacement damage, single-event effects, solar cell degradation and atomic oxygen erosion
- **[IRENE (AE9/AP9/SPM)](https://www.vdl.afrl.af.mil/programs/ae9ap9/)** `Link` – The US Air Force Research Laboratory's current radiation belt and space plasma models, built from 45 satellite data sets and delivered with uncertainty estimates and confidence intervals
- **[CREME-MC](https://creme.isde.vanderbilt.edu/)** `Link` – Vanderbilt University's site for predicting single-event effect rates in microelectronics, the successor to CREME96 and still carrying its modules. Free, registration required
<!-- CSR-RESOURCES:END dev-space-environment-models-and-tools -->

### Standards and handbooks

<!-- CSR-RESOURCES:START dev-space-environment-standards-and-handbooks -->
- **[ECSS-E-ST-10-04C Rev.1 – Space environment](https://ecss.nl/standard/ecss-e-st-10-04c-rev-1-space-environment-15-june-2020/)** `Link` – The European standard that defines the natural environment for all space regimes – atmosphere, plasma, radiation, meteoroids and debris – and the models to use for each, 15 June 2020. Free, registration required
- **[ECSS-E-ST-10-12C – Methods for the calculation of radiation received and its effects, and a policy for design margins](https://ecss.nl/standard/ecss-e-st-10-12c-methods-for-the-calculation-of-radiation-received-and-its-effects-and-a-policy-for-design-margins/)** `Link` – How to calculate what a spacecraft receives and how much margin to hold, 15 November 2008 with a 2017 corrigendum. The companion handbook is ECSS-E-HB-10-12A. Free, registration required
- **[NASA-HDBK-4002B – Mitigating In-Space Charging Effects, A Guideline](https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/2022-06-07-NASA-HDBK-4002B-Approved.pdf)** `PDF` – Surface and internal charging, the orbits where each occurs, including polar LEO, and the design rules against them, June 2022. Free PDF
- **[NASA-STD-4005A – Low Earth Orbit Spacecraft Charging Design Standard](https://standards.nasa.gov/standard/NASA/NASA-STD-4005)** `Link` – Plasma interactions with power systems above 55 V at 200–1000 km and low to middle latitudes. Free PDF
- **[Low Earth Orbital Atomic Oxygen Interactions With Spacecraft Materials](https://ntrs.nasa.gov/citations/20040191331)** `Link` – Bruce Banks, Kim de Groh and Sharon Miller, NASA/TM-2004-213400, 2004. Where atomic oxygen comes from, erosion yields for common polymers, and how protective coatings behave and fail. Free PDF
<!-- CSR-RESOURCES:END dev-space-environment-standards-and-handbooks -->

### Radiation data and guidance

<!-- CSR-RESOURCES:START dev-space-environment-radiation-data-and-guidance -->
- **[Radiation Effects and COTS Parts in SmallSats](https://digitalcommons.usu.edu/smallsat/2013/all2013/69)** `Link` – Doug Sinclair and Jonathan Dyer, Small Satellite Conference, SSC13-IV-3, 2013. The "Careful COTS" method: model the environment, choose parts sensibly, proton-test the assembled unit to twice the mission dose. Includes a worked dose calculation and case studies of commercial parts that failed. Free PDF
- **[Radiation Hardness Assurance: Evolving for NewSpace](https://ntrs.nasa.gov/citations/20190031733)** `Link` – Michael Campola and Jonathan Pellish, NASA Goddard, RADECS 2019 short course. How to scale radiation work to a small mission's environment, application and lifetime without dropping it. Free PDF
- **[GSFC Radiation Data Base](https://nepp.nasa.gov/radhome/RadDatabase/RadDataBase.html)** `Link` – Searchable table of NASA Goddard's radiation test results by part, with the test reports
- **[ESA Radiation Test Database](https://esarad.esa.int/)** `Link` – Total dose, displacement damage and single-event test reports on electronic parts from ESA and its contractors. The listing is public; downloading reports needs an account, offered to organizations in ESA member states
<!-- CSR-RESOURCES:END dev-space-environment-radiation-data-and-guidance -->

### Space weather and the debris population

<!-- CSR-RESOURCES:START dev-space-environment-space-weather-and-debris -->
- **[NOAA Space Weather Scales](https://www.spaceweather.gov/noaa-scales-explanation)** `Link` – The G, S and R scales with their thresholds, frequencies and listed effects on spacecraft, power systems and radio
- **[Satellite Drag](https://www.spaceweather.gov/impacts/satellite-drag)** `Link` – NOAA Space Weather Prediction Center explainer on how solar activity and geomagnetic storms change drag in LEO
- **[Space Environment Statistics](https://sdup.esoc.esa.int/discosweb/statistics/)** `Link` – ESA Space Debris Office: launches, tracked objects, fragmentation events and model estimates of the debris population by size, updated through the year
<!-- CSR-RESOURCES:END dev-space-environment-space-weather-and-debris -->

---

👉 **Please consider [contributing](../contributing.md)!**

[^sidc-sc25]: SIDC/SILSO, Royal Observatory of Belgium, ["Solar Cycle 25 reached its maximum in October 2024"](https://sidc.be/article/solar-cycle-25-reached-its-maximum-october-2024). Open access. Gives the maximum of the 13-month smoothed sunspot number as 161 in October 2024 (159 in September, 157 in November), against the 2019 Solar Cycle Prediction Panel's expected maximum of 105–125 between November 2024 and March 2026.

[^starlink-2022]: NOAA, ["NOAA and satellite industry leaders identify solutions after a geomagnetic storm destroyed 38 Starlink satellites"](https://www.weather.gov/news/111522-starlink), 15 November 2022. Open access. States that 38 of the 49 satellites launched on 3 February 2022 into very low Earth orbit were lost, during storms it describes as minor. The underlying study is Tzu-Wei Fang et al., ["Space Weather Environment During the SpaceX Starlink Satellite Loss in February 2022"](https://repository.library.noaa.gov/view/noaa/53091), *Space Weather* 20(11), 2022.

[^gannon]: William E. Parker and Richard Linares, ["Satellite Drag Analysis During the May 2024 Gannon Geomagnetic Storm"](https://arxiv.org/abs/2406.08617), arXiv:2406.08617, 2024 (published in the *Journal of Spacecraft and Rockets*, DOI 10.2514/1.A36164). Open access preprint. Source for the storm of 10–12 May 2024 being the strongest in over 20 years, for the poor prediction of the ap index in magnitude and duration even one day ahead, and for the use of the TLE history of the whole LEO catalog.

[^swpc-drag]: NOAA Space Weather Prediction Center, [*Satellite Drag*](https://www.spaceweather.gov/impacts/satellite-drag). Open access. Explains the expansion of the upper atmosphere with solar activity and during geomagnetic storms, gives about four orbit boosts a year under a quiet Sun against a maneuver every two to three weeks near solar maximum, and records that hundreds of objects had to be re-identified after the March 1989 storm.

[^banks-ao]: Bruce A. Banks, Kim K. de Groh and Sharon K. Miller, [*Low Earth Orbital Atomic Oxygen Interactions With Spacecraft Materials*](https://ntrs.nasa.gov/citations/20040191331), NASA/TM-2004-213400, November 2004. Free PDF. Source for atomic oxygen as the most abundant species between about 180 and 650 km, its formation by photodissociation of O₂, the ram impact energy of about 4.5 eV, the Kapton H erosion yield of about 3.0 × 10⁻²⁴ cm³/atom, the far lower yields of fluoropolymers, the non-volatile oxides of metals and silicones, the LDEF ram fluence of 9.09 × 10²¹ atoms/cm², the 1300 Å SiOx coating on the ISS array blankets, and undercutting at coating defects. The 270 µm figure is this page's arithmetic from the yield and the LDEF fluence.

[^campola-learn]: Michael Campola, NASA Goddard Space Flight Center, [*Radiation Effects & EEE Parts Selection*](https://www.nasa.gov/wp-content/uploads/2024/11/2024-learn-forum-11-radiation-and-parts-selection.pdf), SmallSat LEARN Forum, November 2024. Free PDF. Source for the three radiation sources and their composition, the example of about 2 krad(Si) for a one-year LEO mission against about 6 krad(Si) and an order of magnitude more single-event effects for a one-year polar mission, the split into destructive and non-destructive single-event effects with the caution that non-destructive does not mean non-disruptive, and the test sources used for total dose, displacement damage and single-event effects.

[^nasa-saa]: NASA, ["NASA Researchers Track Slowly Splitting 'Dent' in Earth's Magnetic Field"](https://www.nasa.gov/missions/icon/nasa-researchers-track-slowly-splitting-dent-in-earths-magnetic-field/), 17 August 2020. Open access. Describes the South Atlantic Anomaly as a weak spot in the field over South America and the southern Atlantic Ocean, the single-event upsets it causes in low Earth orbit, operators shutting down non-essential components during the crossing, the ISS passing through it, the northwesterly drift and the split into two lobes.

[^campola-rha]: Michael J. Campola and Jonathan A. Pellish, NASA Goddard Space Flight Center, ["Radiation Hardness Assurance: Evolving for NewSpace"](https://ntrs.nasa.gov/citations/20190031733), RADECS 2019 Short Course, 2019. Free PDF. Source for the South Atlantic Anomaly as a region of higher particle concentration than elsewhere at similar altitudes, for the Earth's magnetic field attenuating galactic cosmic rays, for short missions having a low total dose while still facing single-event effects, for shielding doing little against them, and for tailoring radiation hardness assurance to the mission environment, application and lifetime and flowing requirements only to critical or new functions.

[^nasa-soa-avionics]: NASA Small Spacecraft Systems Virtual Institute, [*State of the Art in Small Spacecraft Technology*, Chapter 8: Small Spacecraft Avionics](https://www.nasa.gov/wp-content/uploads/2026/05/8-smallsat-avionics-2026-final.pdf) (May 2026 edition, NASA/TP-20260003140). Open access. Section 8.2.1 defines displacement damage dose as non-ionizing damage from particle collisions with the device structure over time, alongside total ionizing dose and single-event effects.

[^sinclair-dyer]: Doug Sinclair and Jonathan Dyer, ["Radiation Effects and COTS Parts in SmallSats"](https://digitalcommons.usu.edu/smallsat/2013/all2013/69), *27th Annual AIAA/USU Conference on Small Satellites*, SSC13-IV-3, 2013. Free PDF. Source for the worked example (800 km dawn-dusk sun-synchronous orbit, five years, SPENVIS with AP-8 at solar minimum, AE-8 at solar maximum, ESP-PSYCHIC solar protons at 80% confidence and SHIELDOSE-2; 10.37 krad in total, split 9.34, 0.64 and 0.39 krad across three shielding sectors, falling to 2.71 krad with a 1 mm tungsten shell), for trapped protons dominating above about 4 mm of aluminum and the small benefit of shielding beyond about 5 mm, for the tolerance of commercial parts ("Most commercial components are radiation tolerant to 5 krad", many to 20 krad or more, some failing before 1 krad), for the 30 krad statement, for testing to twice the expected mission dose, and for proton testing alone being typically sufficient for LEO while heavy-ion testing is expensive with poor availability.

[^pycubed]: Maximillian Holliday et al., ["PyCubed: An Open-Source, Radiation-Tested CubeSat Platform Programmable Entirely in Python"](https://rexlab.ri.cmu.edu/papers/PyCubed-SmallSat.pdf), *33rd Annual AIAA/USU Conference on Small Satellites*, SSC19-WKIII-04, 2019. Free PDF. Establishes a conservative 10 krad(Si) total dose threshold for KickSat-2 at 300 km and reports per-part gamma test results beyond it.

[^nasa-hdbk-4002]: NASA, [*Mitigating In-Space Charging Effects – A Guideline*](https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/2022-06-07-NASA-HDBK-4002B-Approved.pdf), NASA-HDBK-4002B, approved 7 June 2022. Free PDF. Source for the distinction between surface charging (electrons up to about 50 keV) and internal charging (about 10 keV and above, over time scales of hours) and for internal charging being the more severe threat (sections 1 and 4.1.2), for auroral charging above about 400 km exceeding 400–500 V, reports as high as about −3000 V and the loss of ADEOS-II at about 800 km (section 1), for the auroral zone at roughly 60–70° geomagnetic latitude (section 3.2), for metal isolated by more than 10⁸ Ω being a possible internal charging threat (section 4.1.4), for metalized dielectric film with only capacitive coupling to structure charging strongly negative (section 4.4.1), and for the design guidelines in section 5: conductors referenced to a common ground directly, through a bleed resistor or through a controlled circuit voltage (5.2.1.3), unused cables and surface conductors over 3 cm² or 25 cm ground-referenced (5.2.3.2.1), and open unused dielectric regions on circuit boards and flex circuits limited to 0.3 cm² under the stated assumptions (5.2.3.2.6). The handbook does not cover low-inclination LEO and refers to NASA-STD-4005 for it.

[^nasa-std-4005]: NASA, [*Low Earth Orbit Spacecraft Charging Design Standard*](https://standards.nasa.gov/standard/NASA/NASA-STD-4005), NASA-STD-4005A with Change 1, 2016, change dated 17 November 2021. Free PDF. Applies to high-voltage space power systems (above 55 V) in LEO, given as altitudes of 200 to 1000 km and latitudes between −50° and +50°.

[^noaa-scales]: NOAA Space Weather Prediction Center, [*NOAA Space Weather Scales*](https://www.spaceweather.gov/noaa-scales-explanation). Open access. Source for the G scale running from Kp 5 to Kp 9, the S scale from 10 to 10⁵ in flux of particles at 10 MeV and above, the R scale by X-ray flux, the spacecraft effects listed for each level, and the average frequencies of about 1,700 G1 storms and about four G5 storms per solar cycle.

[^esa-debris-stats]: ESA Space Debris Office, [*Space Environment Statistics*](https://sdup.esoc.esa.int/discosweb/statistics/), last updated 17 November 2026. Open access. Source for about 47,620 objects regularly tracked and catalogued, and for the MASTER-8 model estimates (reference population February 2026) of 68,450 objects larger than 10 cm including about 11,300 active payloads, about 1.5 million from 1 cm to 10 cm and about 230 million from 1 mm to 1 cm. The page is updated several times a year, so read the current figures there.

[^esa-debris-about]: ESA, [*About space debris*](https://www.esa.int/Space_Safety/Space_debris/About_space_debris). Open access. Source for the catalog covering objects larger than about 5–10 cm in LEO, for the Iridium 33 and Kosmos 2251 collision of February 2009 at 11.7 km/s, and for natural meteoroids outnumbering human-made debris only near 0.1–1 mm.

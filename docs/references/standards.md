# Standards & Protocols

The standards, specifications and protocols a CubeSat is designed and tested against: the CubeSat Design Specification and the deployer manuals that outrank it, battery and range safety requirements, environmental and materials standards, CCSDS and ECSS protocols, debris mitigation standards, and the regulatory documents.

A practical note: some of these are free, some are paywalled, and the ones that matter most to a CubeSat team – the CDS, GEVS, the ECSS testing standard and the CCSDS Blue Books – are all freely available. Remember that whatever these say, **your launch provider's payload user guide takes precedence**.

## CubeSat specifications

<!-- CSR-RESOURCES:START ref-standards-cubesat-specs -->
- **[CubeSat Design Specification Rev. 14.1](https://static1.squarespace.com/static/5418c831e4b0fa4ecac1bacd/t/62193b7fc9e72e0053f00910/1645820809779/CDS+REV14_1+2022-02-09.pdf)** `PDF` – Cal Poly SLO. The baseline CubeSat specification: envelope and rail geometry, mass and center-of-mass limits, materials and anodizing, deployment switches, inhibits, and the 30-minute deployable and 45-minute RF quiet periods. Free
- **[CubeSat Design Specification Rev. 13](https://static1.squarespace.com/static/5418c831e4b0fa4ecac1bacd/t/56e9b62337013b6c063a655a/1458157095454/cds_rev13_final2.pdf)** `PDF` – The previous revision, still worth knowing because much older material (and some deployer documentation) quotes its figures, notably the 1.33 kg/U mass limit. Free PDF
- **[ISO 17981:2024 – Space systems: Cube satellite (CubeSat) interface](https://www.iso.org/standard/85136.html)** `Link` – International standard for CubeSat internal interfaces – component to component, platform to payload, umbilical connectors and commercial product datasheets. It explicitly does not cover the CubeSat-to-deployer interface, which stays with the CDS. Paywalled
- **[Cal Poly CubeSat Program](https://www.cubesat.org/)** `Link` – The source for current CDS revisions and CubeSat program documentation
<!-- CSR-RESOURCES:END ref-standards-cubesat-specs -->

## Workmanship

The [workmanship standards](glossary.md#workmanship-standard) that define what a soldered joint, a crimp or a [conformal coat](glossary.md#conformal-coating) has to look like to be accepted on flight hardware. NASA maintained its own soldering standards until 2011, then adopted the space applications addendum to IPC J-STD-001 across all programs and published NASA-STD-8739.6 to cover implementation. The NASA documents are free and the IPC ones are not, which makes the cancelled NASA standards the most accessible statement of the criteria even though they no longer govern anything.

There were two of them, and the split matters: **NASA-STD-8739.3 covers through-hole and wire and cable terminations, NASA-STD-8739.2 covers surface mount**. Both were cancelled together on 17 October 2011 when NASA adopted the IPC space addendum.[^nasa-workmanship] Since most CubeSat boards are predominantly surface mount, 8739.3 alone will not tell you what a good joint looks like on the hardware you are actually building.

One trap worth knowing before you specify anything to a contract assembler: **J-STD-001 Class 3 is not the space class**. NASA-STD-8739.6B states outright that Class 3 is not an authorized substitute for the space addendum, and the same goes for cable and harness work – IPC/WHMA-A-620 Class 3 is not a substitute for its own space addendum.[^nasa-workmanship] Class 3 is high-reliability electronics; the space addendum adds what survives launch vibration and orbital thermal cycling on top of it.

A CubeSat flying as a secondary payload is rarely held to either. Read them anyway: they are specific about wetting, fillet shape and disturbed joints in a way no tutorial is, and they are what an inspector at a partner organization will be applying. They also carry requirements that are easy to miss until they bite – the addendum's [red plague](glossary.md#red-plague) control plan for silver-plated copper conductors, for one. Technique itself is covered on [Tools – Soldering and rework](../development/tools.md#soldering-and-rework).

<!-- CSR-RESOURCES:START ref-standards-workmanship -->
- **[NASA-STD-8739.2, Workmanship Standard for Surface Mount Technology](https://standards.nasa.gov/standard/NASA/NASA-STD-87392)** `Link` – The surface mount half of NASA's former soldering pair, covering hand and machine soldering of surface mount connections. The one to read for a CubeSat board, most of which are surface mount. Cancelled 17 October 2011, cleared for public access. Free
- **[NASA-STD-8739.3, Soldered Electrical Connections](https://standards.nasa.gov/standard/NASA/NASA-STD-87393)** `Link` – The through-hole half: hand and wave soldering of discrete wire and cable terminations and through-hole assemblies. Does not cover surface mount, which is 8739.2. Cancelled 17 October 2011 in favor of the IPC space addendum and superseded for any contract citing it, but still the most readable free statement of hand-soldering acceptance criteria. Free
- **[NASA-STD-8739.6B, Implementation Requirements for NASA Approved Workmanship Standards](https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/nasa-std-87396b.pdf)** `PDF` – The document that ties the others together, and the most useful of them for a small team. Names which standard applies to what, then gives concrete numbers: ESD work surface and wrist strap resistances, soldering iron tip-to-ground limit, relative humidity bands, solvent rules, inspection and rework requirements. Approved 2021. Free PDF
- **[IPC J-STD-001JS, Space and Military Applications Electronic Hardware Addendum](https://webstore.ansi.org/standards/ipc/ipcstd001js2025)** `Link` – The document that actually governs soldering. Supplements or replaces identified requirements of the base J-STD-001 for hardware that has to survive launch vibration and orbital thermal cycling, including permitted solder alloys and a red plague control plan for silver-coated copper conductors. Paywalled
- **[IPC-A-610J, Acceptability of Electronic Assemblies](https://webstore.ansi.org/standards/ipc/ipc610j2024)** `Link` – The acceptability counterpart, and the one with the photographs. J-STD-001 tells you the process; IPC-A-610 shows you what the result should look like, across three product classes, with criteria for handling and mechanical workmanship that sit outside J-STD-001's scope. Paywalled
<!-- CSR-RESOURCES:END ref-standards-workmanship -->

## Parts and derating

[Derating](glossary.md#derating) is the practice of running every part below its ratings, and in Europe it is one document. It is written for screened, space-qualified parts, so for a CubeSat built from commercial parts it is guidance rather than a compliance target. What that means in practice, with the connector figures worked through, is on [EPS – Margins and derating](../development/eps.md#margins-and-derating).

<!-- CSR-RESOURCES:START ref-standards-parts-derating -->
- **[ECSS-Q-ST-30-11C Rev.2 – Space product assurance: Derating – EEE components](https://ecss.nl/standard/ecss-q-st-30-11c-rev-2-derating-eee-components-23-june-2021/)** `Link` – Load ratios and limits for electrical, electronic and electromechanical parts, family by family: capacitors, resistors, semiconductors, integrated circuits, relays, fuses, connectors, wire and cable sizing. Also carries layout and handling rules that are not derating at all, such as the 50-cycle connector mating limit. 23 June 2021. Free, registration required
<!-- CSR-RESOURCES:END ref-standards-parts-derating -->

## Batteries and range safety

The battery is the one CubeSat component with two sets of rules before it reaches orbit. Transport rules decide whether the pack can be shipped at all: lithium cells and batteries have to pass the design tests of sub-section 38.3 of the UN Manual of Tests and Criteria, known as [UN 38.3](glossary.md#un-383). The safety requirements of whoever carries the spacecraft come on top, and deployment from the ISS is the strictest case, because the pack spends time inside a crewed vehicle. What both mean for a pack design is on [EPS – Safety and launch requirements](../development/eps.md#safety-and-launch-requirements).

Range safety is the same idea applied to everything else that is hazardous. The [CDS](glossary.md#cds) points propulsion, pyrotechnics and hazardous materials at one US range safety manual, which has since been reissued under a new number.

<!-- CSR-RESOURCES:START ref-standards-batteries-and-range-safety -->
- **[UN Manual of Tests and Criteria, Rev. 8 (2023), sub-section 38.3](https://unece.org/transport/dangerous-goods/rev8-files)** `Link` – The transport tests for lithium cells and batteries: altitude simulation, thermal, vibration, shock, external short circuit, impact or crush, overcharge and forced discharge (T.1–T.8). Free
- **[Lithium Battery Test Summaries (PHMSA)](https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2024-09/Lithium-Battery-Test-Summary-2024.pdf)** `PDF` – US Department of Transportation brochure, revised July 2024, on the UN 38.3 test summary that manufacturers and distributors must make available. A short way into what to ask a cell supplier for. Free PDF
- **[JSC-20793 Rev. D, Crewed Space Vehicle Battery Safety Requirements](https://standards.nasa.gov/standard/JSC/JSC-20793_D)** `Link` – NASA Johnson Space Center's battery safety requirements for hardware intended for crewed spaceflight, with the design provisions and the verification expected. The document behind ISS deployment battery requirements. Free
- **[Nanoracks NR-SRD-139 Rev. E, Test Requirements for Lithium-ion Batteries](https://nanoracks.com/wp-content/uploads/Nanoracks-Test-Requirements-for-Lithium-Ion-Batteries.pdf)** `PDF` – What JSC-20793 becomes for a CubeSat deployed from the ISS: cell screening, a 14-day open-circuit voltage test, over-discharge and external short tests, vibration and vacuum tests, with additional requirements from 80 Wh. Free PDF
- **[SSCMAN 91-710 Volume 3, Range Safety User Requirements Manual](https://static.e-publishing.af.mil/production/1/ssc/publication/sscman91-710v3/sscman91-710v3.pdf)** `PDF` – Space Systems Command manual of 27 December 2022 covering launch vehicles, payloads and ground support systems. Supersedes AFSPCMAN 91-710 Volume 3, the document the CDS cites for propulsion, pyrotechnics and hazardous materials. Free PDF
<!-- CSR-RESOURCES:END ref-standards-batteries-and-range-safety -->

## Deployer manuals and payload user guides

Whatever the CDS says, the document that governs a CubeSat's mechanical and safety design is the deployer manual or payload user guide of the provider it flies with. Four are openly published and make good worked examples of the class. Read at least one before freezing a structure, and note that a manual can be more permissive as well as more restrictive: the XCD guides allow 6.50 kg in a 3U and 13.00 kg in a 6U, above the 2 kg per U the [CDS](glossary.md#cds) specifies.[^xcd-guide]

<!-- CSR-RESOURCES:START ref-standards-deployer-manuals -->
- **[Exolaunch EXOpod Nova User Manual, Rev. 1.2](https://exolaunch.com/documents/EXOpod_Nova_User_Manual_June_2024.pdf)** `PDF` – Deployer manual covering 1U–16U, with mass and center-of-mass allowances, rail dimensions and protrusion limits; states that where it conflicts with the CDS, the manual takes priority. Free PDF
- **[NanoRacks CubeSat Deployer (NRCSD) Interface Definition Document](https://s3vi.ndc.nasa.gov/ssri-kb/static/resources/Nanoracks-CubeSat-Deployer-NRCSD-IDD.pdf)** `PDF` – ISS deployer interface document, and a worked example of a provider layering its own inhibit and timer requirements on top of the CDS. Free PDF
- **[XTERRA XCD-3U/6U Hybrid User's Guide, Rev. 1.3.3](https://www.xterra.space/_files/ugd/e66575_0a86422b84984e24be0a5bcb6030cd92.pdf)** `PDF` – The most detailed openly published CubeSat dispenser manual of the four: per-format mass and length allowances, rail and access panel requirements, center-of-gravity offset limits by axis, activation switch placement and minimum travel, preload approach, deployment velocity against payload mass, tip-off, and the electrical interface. Carries a full revision history back to January 2023. Free PDF
- **[XTERRA XCD-12U/16U Hybrid User's Guide, Rev. 1.2.2](https://www.xterra.space/_files/ugd/e66575_eb1c86f8b441485e8cb994fcd05d640c.pdf)** `PDF` – The same document family for the larger form factors, covering satellites from 227 mm to 454 mm in length. Free PDF
<!-- CSR-RESOURCES:END ref-standards-deployer-manuals -->

## Testing and environmental verification

<!-- CSR-RESOURCES:START ref-standards-testing -->
- **[ECSS-E-ST-10-03C Rev.1 – Space engineering: Testing](https://ecss.nl/wp-content/uploads/2022/05/ECSS-E-ST-10-03-Rev.1(31May2022).pdf)** `PDF` – Defines qualification, acceptance and protoflight approaches, environmental test types and the test sequence. Free PDF
- **[NASA GEVS (GSFC-STD-7000)](https://standards.nasa.gov/standard/gsfc/gsfc-std-7000)** `Link` – General Environmental Verification Standard. The default environmental envelope for CubeSat campaigns without a specific launcher manifest; source of the widely quoted 14.1 Grms qualification level. Free
- **[ISO 19683:2026 – Design qualification and acceptance tests of small spacecraft and units](https://www.iso.org/standard/86540.html)** `Link` – International standard specifically covering small spacecraft qualification and acceptance testing. Paywalled
- **[NASA Goddard Outgassing Database](https://etd.gsfc.nasa.gov/capabilities/outgassing-database/)** `Link` – ASTM E595 total mass loss and collected volatile condensable material data for thousands of materials. The first place to check before selecting an adhesive, tape or printed part
- **[NASA-HDBK-7004C – Force Limited Vibration Testing](https://experiorlabs.com/wp-content/uploads/2019/10/NASA-HDBK-7004C-Force-Limited-Vibration-Testing.pdf)** `PDF` – The reference on why unnotched base-drive vibration testing overtests at resonance, and how force limits and notches are derived. Free PDF
- **[NASA-STD-6016C – Standard Materials and Processes Requirements for Spacecraft](https://standards.nasa.gov/standard/nasa/nasa-std-6016)** `Link` – NASA's materials requirements, including the thermal vacuum stability criteria applied to ASTM E595 outgassing data. Binding where NASA or ISS requirements flow down, reference practice elsewhere. Free
<!-- CSR-RESOURCES:END ref-standards-testing -->

## Communication protocols and data formats

<!-- CSR-RESOURCES:START ref-standards-communication -->
- **[CCSDS Blue Books](https://ccsds.org/publications/bluebooks/)** `Link` – The full set of freely available recommended standards for space data systems
- **[TM Space Data Link Protocol (CCSDS 132.0-B)](https://ccsds.org/Pubs/132x0b3.pdf)** `PDF` – Telemetry space data link protocol. Free PDF
- **[TC Space Data Link Protocol (CCSDS 232.0-B)](https://ccsds.org/Pubs/232x0b4e1c1.pdf)** `PDF` – Telecommand space data link protocol. Free PDF
- **[CCSDS 122.0-B-2 – Image Data Compression](https://ccsds.org/Pubs/122x0b2e1.pdf)** `PDF` – Lossy and lossless compression of two-dimensional single-band imagery, frame-based or push-broom. The one that applies to an ordinary CubeSat camera. Free PDF
- **[CCSDS 123.0-B-2 – Low-Complexity Lossless and Near-Lossless Multispectral and Hyperspectral Image Compression](https://ccsds.org/Pubs/123x0b2e2c3.pdf)** `PDF` – Image compression standard designed for the exact problem CubeSat imaging payloads face. Free PDF
- **[ECSS-E-ST-70-41C – Telemetry and telecommand packet utilization (PUS)](https://ecss.nl/standard/ecss-e-st-70-41c-rev-1-dir1-telecommand-and-telemetry-packet-utilization-review-12-december-2024-28-february-2025/)** `Link` – The European service-based standard for spacecraft telemetry and telecommand. Free, registration required
- **[Cubesat Space Protocol (libcsp)](https://libcsp.github.io/libcsp/)** `Link` – The de facto CubeSat onboard networking protocol. Open source (MIT)
- **[SpaceCAN (LibreCube)](https://librecube.gitlab.io/standards/spacecan/)** `Link` – Simplified redundant CAN bus standard for small spacecraft, derived from ECSS-E-ST-50-15C
<!-- CSR-RESOURCES:END ref-standards-communication -->

## Systems engineering and project standards

<!-- CSR-RESOURCES:START ref-standards-systems-engineering -->
- **[NASA Systems Engineering Handbook (NASA/SP-2016-6105 Rev 2)](https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf)** `PDF` – Requirements, verification and validation, and the Pre-Phase A to Phase F life cycle. Free
- **[ECSS standards](https://ecss.nl/)** `Link` – The European Cooperation for Space Standardization's full standard set, covering engineering, product assurance and management. Many are freely downloadable
- **[ECSS-E-ST-70-11C Rev.1 – Space segment operability](https://ecss.nl/standard/ecss-e-st-70-11c-rev-1-space-segment-operability-15-october-2025/)** `Link` – Requirements for the onboard functions an unmanned spacecraft needs in order to be operable in flight, covering nominal and predefined contingency situations. The standard behind much of what modes, safe mode and FDIR design assumes. Free, registration required
- **[NASA Technical Standards](https://standards.nasa.gov/)** `Link` – Searchable index of NASA's technical standards
- **[ECSS-M-ST-10C Rev.1 – Project planning and implementation](https://ecss.nl/standard/ecss-m-st-10c-rev-1-project-planning-and-implementation/)** `Link` – The source of the Phase 0 to Phase F project structure and its reviews. Free, registration required
- **[GSFC-STD-1000 Rev H – Rules for the Design, Development, Verification, and Operation of Flight Systems](https://standards.nasa.gov/sites/default/files/standards/GSFC/H/0/GSFC-STD-1000RevH_Approved.pdf)** `PDF` – Goddard's design rules, including the table that sets separate mass, power, propellant and link margins per project phase. Free PDF
<!-- CSR-RESOURCES:END ref-standards-systems-engineering -->

## Space environment

What the orbit exposes a spacecraft to, and how to calculate it. How these apply to a CubeSat is on [Space Environment](../development/space-environment.md).

<!-- CSR-RESOURCES:START ref-standards-space-environment -->
- **[ECSS-E-ST-10-04C Rev.1 – Space environment](https://ecss.nl/standard/ecss-e-st-10-04c-rev-1-space-environment-15-june-2020/)** `Link` – The European standard that defines the natural environment for all space regimes – atmosphere, plasma, radiation, meteoroids and debris – and the models to use for each, 15 June 2020. Free, registration required
- **[ECSS-E-ST-10-12C – Methods for the calculation of radiation received and its effects, and a policy for design margins](https://ecss.nl/standard/ecss-e-st-10-12c-methods-for-the-calculation-of-radiation-received-and-its-effects-and-a-policy-for-design-margins/)** `Link` – How to calculate what a spacecraft receives and how much margin to hold, 15 November 2008 with a 2017 corrigendum. The companion handbook is ECSS-E-HB-10-12A. Free, registration required
- **[NASA-HDBK-4002B – Mitigating In-Space Charging Effects, A Guideline](https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/2022-06-07-NASA-HDBK-4002B-Approved.pdf)** `PDF` – Surface and internal charging, the orbits where each occurs, including polar LEO, and the design rules against them, June 2022. Free PDF
- **[NASA-STD-4005A – Low Earth Orbit Spacecraft Charging Design Standard](https://standards.nasa.gov/standard/NASA/NASA-STD-4005)** `Link` – Plasma interactions with power systems above 55 V at 200–1000 km and low to middle latitudes. Free PDF
<!-- CSR-RESOURCES:END ref-standards-space-environment -->

## Space debris mitigation

Disposal rules now reach into CubeSat design, and they come in layers: international guidelines, the standards that turn them into requirements, and the national or agency rules that bind a particular mission. Which of them applies to you depends on who licenses and who procures the mission – see [Qualification and Launch – Space debris mitigation](../development/launch.md#space-debris-mitigation).

<!-- CSR-RESOURCES:START ref-standards-debris-mitigation -->
- **[IADC Space Debris Mitigation Guidelines (IADC-02-01)](https://iadc-home.org/documents_public/view/id/172)** `Link` – The guidelines of the Inter-Agency Space Debris Coordination Committee, first adopted in 2002 and revised since. The common starting point for the documents below. Free
- **[ISO 24113:2023 – Space systems: Space debris mitigation requirements](https://www.iso.org/standard/83494.html)** `Link` – The top-level international standard defining the primary debris mitigation requirements for unmanned systems; fourth edition, under revision. Paywalled
- **[NASA-STD-8719.14C – Process for Limiting Orbital Debris](https://standards.nasa.gov/standard/nasa/nasa-std-871914)** `Link` – NASA's technical requirements for limiting orbital debris, companion to NPR 8715.6 and the standard behind NASA's Debris Assessment Software. Free
- **[U.S. Government Orbital Debris Mitigation Standard Practices](https://orbitaldebris.jsc.nasa.gov/library/usg_orbital_debris_mitigation_standard_practices_november_2019.pdf)** `PDF` – The US government-wide practices, established in 2001 and updated in November 2019. Free PDF
- **[ESA Space Debris Mitigation Policy and Requirements (ESSB-ST-U-007)](https://esoc.esa.int/new-space-debris-mitigation-policy-and-requirements-effect)** `Link` – ESA's announcement of the policy and requirements in effect since November 2023, cutting the LEO disposal phase to five years. Binds missions procured and operated by ESA. Free
<!-- CSR-RESOURCES:END ref-standards-debris-mitigation -->

## Regulatory and spectrum

<!-- CSR-RESOURCES:START ref-standards-regulatory -->
- **[ITU Small Satellites Support](https://www.itu.int/en/ITU-R/space/support/smallsat/Pages/default.aspx)** `Link` – ITU guidance on small satellite spectrum and filing matters
- **[IARU Satellite Frequency Coordination](https://www.iaru.org/reference/satellites/)** `Link` – The coordination process, the current request form, and the panel's meeting schedule. Requests are submitted through your national member society
- **[FCC 5-Year Rule for Deorbiting Satellites](https://www.fcc.gov/document/fcc-adopts-new-5-year-rule-deorbiting-satellites-0)** `Link` – FCC Report and Order requiring LEO satellite disposal within five years of mission completion
<!-- CSR-RESOURCES:END ref-standards-regulatory -->

---

Know a standard that belongs here? Please [contribute](../contributing.md).

[^nasa-workmanship]: NASA Office of Safety and Mission Assurance, [*NASA-STD-8739.6B, Implementation Requirements for NASA Approved Workmanship Standards*](https://standards.nasa.gov/sites/default/files/standards/NASA/B/0/nasa-std-87396b.pdf), approved 4 February 2021. Free PDF. Section 9.1 names IPC J-STD-001GS as the baseline soldering standard for mission hardware and notes that IPC J-STD-001 Class 3 is not an authorized substitute; Section 10.1.2 makes the equivalent point for IPC/WHMA-A-620C Class 3. Section 9.3 records that NASA-STD-8739.2 and 8739.3 were cancelled in October 2011 and may be used without waiver only by programs whose assurance baseline predates that; NASA's adoption of IPC J-STD-001ES took effect on 17 October 2011, the same date. 8739.2 covered surface mount and 8739.3 covered through-hole and wire and cable terminations, which is why both were needed and both were replaced at once. Table 1 lists the full set of workmanship documents. Note that 8739.6B implements the G revision of the IPC documents while later revisions have since been published.

[^xcd-guide]: XTERRA, *XCD-3U/6U Hybrid User's Guide*, document XTD-100084 Revision 1.3.3, 21 January 2026. Free PDF. Section 4.1 gives maximum satellite masses of 2.17 kg for 1U, 6.50 kg for 3U and 13.00 kg for 6U, against maximum lengths, rail end to rail end, of 113.5 mm for 1U, 227 mm for 2U and 4U, and 366 mm for 3U and 6U – roughly 2.17 kg per U, above the 2 kg per U of CDS 14.1. Section 4.4 gives center-of-gravity offset limits of ±20 mm on all axes for 1U, ±20/±20/±70 mm for 3U and ±20/±45/±70 mm for 6U. Section 4.5 asks for at least 0.75 mm of activation travel on Z-axis switches and at least 1.5 mm on X or Y axis switches. Section 5.1 gives empty dispenser masses of 7.25 kg in the 3U configuration and 6.50 kg in the 6U. Section 5.11 gives deployment velocities of roughly 0.8–1.15 m/s depending on payload mass, with tip-off typically at or below 5 deg/s.

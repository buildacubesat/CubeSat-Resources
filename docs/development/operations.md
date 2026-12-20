# Mission Operations

This page covers the part of the mission that starts when the deployer door opens: preparing to operate before launch, the first hours and days in orbit, commissioning, routine operations, anomaly response, conjunction warnings, the duties that come with a transmitter in orbit, and shutting the spacecraft down at the end. The ground hardware and software are on [Ground Segment](ground-segment.md); the onboard side of commands, modes and fault handling is on [Flight Software](flight-software.md).

Operations is the phase teams plan least. By the time it starts the spacecraft is finished, the launch has happened and the people who built it are graduating. What remains is a small group, a few minutes of contact a day and a machine nobody can touch. Almost everything that helps at that point – procedures, rehearsals, registrations, a log – has to exist before launch.

```mermaid
flowchart LR
  P["Preparation before launch"] --> L["Launch and early orbit"]
  L --> C["Commissioning"]
  C --> R["Routine operations"]
  R --> E["End-of-life operations"]
  L -.-> A["Anomaly response"]
  C -.-> A
  R -.-> A
  A -.-> R
```

The phases this page walks through. Anomaly response can interrupt any phase after deployment, and recovery re-enters the sequence at whatever point the spacecraft has fallen back to.

## Preparing to Operate

### Start from the operations concept

The [CONOPS](../references/glossary.md#conops) written at the start of the project says what the spacecraft does in each phase. Operations planning turns it into who does what, with which tool, during which [pass](../references/glossary.md#pass). Work through it early enough to feed back into the design – see [Systems Engineering](systems-engineering.md). The questions that change hardware and software are few:

- **How much contact do you get?** Count the passes your station sees and the minutes in each. Everything else is sized by that number. See [Ground Segment – Scheduling](ground-segment.md#scheduling).
- **What must the spacecraft do alone?** Everything that cannot wait for the next pass. See [Flight Software – Autonomy](flight-software.md#autonomy).
- **What do operators need to see?** Telemetry that answers "is it healthy, and if not, why" within one pass. See [Flight Software – Telemetry](flight-software.md#telemetry).
- **What can go wrong that only the ground can fix?** Each answer becomes a contingency procedure.

### The operations manual

An operations manual is a set of step-by-step procedures: nominal ones (take a pass, download a file, update the schedule), contingency ones (no signal, [safe mode](../references/glossary.md#safe-mode) on contact, low battery) and the diagnostic trees that lead from a symptom to a procedure. Three habits make it usable:

- **Write each procedure as numbered steps with expected results.** "Request EPS housekeeping; expect a battery voltage above the safe-mode exit threshold; if not, go to procedure C-3." A step without an expected result cannot fail, so it cannot warn you.
- **Have someone else run it.** The EIRSAT-1 team validated every procedure in operations development tests, in which a team member who did not write the procedure follows it under a simulated in-flight scenario, and the feedback goes back into the manual.[^eirsat-ops] A procedure only its author can follow is a note, not a procedure.
- **Rehearse at mission timescales.** EIRSAT-1 also ran a 27-day mission test on its engineering qualification model, with contact limited to realistic pass windows and power cycled through simulated sunlight and eclipse. It simulated 19 scenarios and verified 41 mission requirements, five of which rely on mission testing alone.[^eirsat-mission-test] See [AIT – Mission Simulation](ait.md#mission-simulation) for the test itself.

### People and roles

- **Name an operations lead before launch**, with the authority to say no to a command.
- **Put two people on every commanding pass during early operations**: one sends, one checks each command against the procedure and keeps the log. The second person is there to catch the mistakes that fatigue and haste produce.
- **Build a rota that survives exams and holidays.** [LEOP](../references/glossary.md#leop) passes fall at whatever hour the orbit dictates, for days on end.
- **Train the next operators before the current ones leave.** University teams turn over completely every few years – see [Ground Segment – Automation and Operations](ground-segment.md#automation-and-operations).

### Registrations that must exist before launch

- **Space surveillance.** Get an account on [Space-Track](https://www.space-track.org/auth/login) and register the satellite and a point of contact, so that conjunction warnings have somewhere to go. Details are under [Conjunction Warnings](#conjunction-warnings) below.
- **Tracking networks.** Register the satellite with [SatNOGS](../references/glossary.md#satnogs) and publish the [beacon](../references/glossary.md#beacon) format – see [Ground Segment – Register with SatNOGS before launch](ground-segment.md#register-with-satnogs-before-launch).
- **Frequency coordination and licenses** are covered on [Qualification and Launch – Regulatory Requirements](launch.md#regulatory-requirements). Operations needs the outcome on paper: who is licensed to transmit, from where, on which frequencies.

## Launch and Early Orbit

LEOP runs from deployment to the point where the spacecraft is found, identified, power-positive and answering commands. It is short, and it is when contact is most likely to be lost for good. The run-up to it is on [Qualification and Launch – Preparing for LEOP](launch.md#preparing-for-leop).

### What happens, in order

1. **Deployment.** On a shared launch the spacecraft are released one after another, typically 5 to 15 minutes apart depending on separation velocity, so that they drift apart.[^nasa-ca]
2. **Silence.** The spacecraft waits out its deployment and transmission timers. See [Flight Software – The first boot in orbit](flight-software.md#the-first-boot-in-orbit).
3. **First beacon.** Antennas deploy and the beacon starts. Somebody hears it – your station, or a SatNOGS station on another continent.
4. **Identification.** New objects can take a week or more to appear in the public catalog,[^nasa-soa-ground] and the objects of a rideshare cluster take longer to be told apart. Until then you track on the launch provider's predicted orbit and on candidate [TLEs](../references/glossary.md#tle). See [Ground Segment – Orbital data](ground-segment.md#orbital-data).
5. **First two-way contact.** One harmless command, acknowledged.
6. **Health check.** Battery trend over several orbits, temperatures, reset count and body rates.

### The first passes

- **Listen before you transmit.** A beacon decoded over two or three passes tells you the battery state, the mode and the reset count without risking anything.
- **Record everything.** Keep the raw recording of every early pass, including the ones that look empty. They are what you re-examine when something later makes no sense.
- **Command the minimum.** The first commands are read-only: a ping, a housekeeping request. Nothing changes state until the power trend is understood.
- **Do not improvise.** If the spacecraft is in a state the procedures do not cover, the pass ends without a command and the team thinks on the ground.

### If you hear nothing

No signal on the first pass does not mean a dead spacecraft. Work through the causes from the ground outward before concluding anything about the spacecraft:

1. **Is the station working?** Receive another satellite on the same band in the same session.
2. **Are you pointing at the right object?** Try every candidate TLE from the deployment, and widen the receiver bandwidth to catch a frequency offset you did not expect.
3. **Has anyone else heard it?** Check SatNOGS observations, and ask. The amateur community follows new deployments closely.
4. **Is the spacecraft still waiting?** Timers, a battery recovering from a deep discharge, or an antenna that deploys on a later retry all look like silence at first.
5. **Only then start blind commanding**, following the contingency procedure written before launch: which command, how often, and when to stop.

## Commissioning

[Commissioning](../references/glossary.md#commissioning) takes the spacecraft from "alive" to "ready for the mission", one subsystem at a time. NASA's small spacecraft survey calls it "a critical time in the life of a spacecraft" and notes that extra time and support staff are normally scheduled for it.[^nasa-soa-ground]

A workable order, each step building on the last:

1. **Power and thermal.** Confirm the spacecraft is power-positive over a full orbit and that temperatures stay inside limits in sunlight and in eclipse. Compare against the budget – see [EPS – Using power telemetry](eps.md#using-power-telemetry).
2. **Communications.** Reliable two-way contact first, then the measured margin against the [link budget](../references/glossary.md#link-budget), then higher data rates.
3. **Onboard computer and time.** Clock set and drift measured, storage healthy, one file transferred end to end.
4. **Attitude determination, then control.** Sensors before actuators, and each actuator's polarity checked on its own. See [GNC – On-orbit commissioning](gnc.md#on-orbit-commissioning).
5. **Remaining deployables.** Panels, booms and anything else not needed for first contact.
6. **Payload.** First data, then characterization against the ground calibration. See [Payload](payload.md).
7. **Software update path.** Prove the uplink of a harmless patch before you need it for a serious one. See [Flight Software – In-flight updates](flight-software.md#in-flight-updates).

Rules that keep commissioning from creating its own anomalies:

- **One change per pass**, and wait to see its effect before the next.
- **Define the exit criterion for each step before starting it.** "[ADCS](../references/glossary.md#adcs) commissioned" should mean a list of measured values.
- **Leave a way back.** Every step that enables something has a tested command that disables it.
- **Close with a review.** Write down what was measured, what differs from the pre-launch models and which procedures changed. That record is the baseline every later anomaly is compared against.

## Routine Operations

### The contact budget

A LEO CubeSat gives a single mid-latitude station roughly four to six usable passes a day of 5–12 minutes each – see [Pass](../references/glossary.md#pass). What fits into that is simple arithmetic, and worth doing before promising anyone data. As an illustration, a 9,600 bit/s downlink over an 8-minute pass carries 9,600 × 480 = 4.6 Mbit, or about 576 kB, before any overhead. If half to two thirds of that survives acquisition at the start of the pass, framing, error correction and retransmissions, four such passes a day return on the order of 1–1.5 MB.

- **Plan each pass before it starts**: which commands, in which order, what is downlinked first and what is dropped if the pass is poor. Health telemetry comes first, every time.
- **Put bulk downlink on the high passes** and housekeeping on the low ones.
- **Add stations if the budget does not close** – a second station of your own, a partner university, SatNOGS for downlink, or a commercial network. See [Ground Segment – Ground Station Architectures](ground-segment.md#ground-station-architectures).

### Commanding discipline

The uplink rules are on [Ground Segment – Command Uplink](ground-segment.md#command-uplink) and the onboard checks on [Flight Software – Commands](flight-software.md#commands). On console they come down to a few habits:

- **Every command comes from a procedure or a reviewed pass plan.** Nothing is typed from memory.
- **Run new command sequences on the [flatsat](../references/glossary.md#flatsat) first**, with the same ground software that will send them.
- **Prefer uplinked schedules to live commanding** for routine work. A schedule that is uplinked, read back and verified is safer than a sequence sent command by command through a fading link.
- **Log before and after**: what was sent, when, by whom, and what came back.
- **Keep the transmitter-off command to hand**, and tested – see [Duties That Come With a Transmitter](#duties-that-come-with-a-transmitter).

### Watching the trends

Limit checks catch what breaks suddenly; trends catch what wears out. Review battery capacity, temperatures, reset counts, pointing error and link margin over weeks rather than passes, and again after every change to the spacecraft's configuration. Automated alerting and dashboards are covered on [Ground Segment – Automation and Operations](ground-segment.md#automation-and-operations).

- **Watch the orbit too.** Orbital decay speeds up as altitude drops, and tracking data goes stale sooner. The BEESAT operators found that, close to re-entry, published TLEs went out of date quickly enough to make tracking harder.[^beesat-eol]
- **Hold a weekly review**, however short: what changed, what is drifting, what is planned.

### The operations log

Keep one shared log that every operator writes to, pass by pass: what was planned, what was sent, what was seen, what is open. It is the first thing read during an anomaly and the only place a new operator can learn the spacecraft's history. A text file under version control is enough. What matters is that there is only one.

## Anomaly Response

Every mission has anomalies. MOVE-II, a student-built 1U from the Technical University of Munich, spent its first months dealing with power shortages, watchdog resets and a spin rate that climbed from 200°/s to more than 500°/s before the team brought it down with the attitude actuators – and it was still operating more than three years later.[^move-ii] How an anomaly ends often depends on what the operators do in the first few passes after it.

1. **Stop commanding.** Safe mode exists so that the spacecraft can wait. Unless power or temperature is heading for a limit, there is time.
2. **Capture the evidence.** Save raw recordings, telemetry and the command log from before and after. Note exactly what was sent last.
3. **Write down what is known**, separately from what is assumed.
4. **Reproduce it on the ground.** Put the flatsat into the same state, with the same software version and command history.
5. **Form hypotheses and rank them** by likelihood and by how cheaply each can be tested from telemetry alone.
6. **Change one thing at a time**, least invasive action first, and wait for the result.
7. **Recover in steps**, re-running the relevant commissioning checks instead of jumping back to nominal.
8. **Write it up** – cause, evidence, fix, and the procedure or software change that prevents a repeat – and add the scenario to the manual.

The design decides how much time the operators get. A survey of CubeSat developers by The Aerospace Corporation concluded that safe modes, reprogrammability and periodic resets "will keep a satellite alive long enough for operators to find and correct issues".[^aerospace-success] See [Flight Software – FDIR](flight-software.md#fault-detection-isolation-and-recovery-fdir).

Loss of contact gets its own procedure, written before launch: how long to wait, when to start blind commanding, which commands to send (a reset, a transmitter enable, a fallback to the [golden image](../references/glossary.md#golden-image)), and what the spacecraft does by itself after hearing nothing from the ground for a set time.

## Conjunction Warnings

A [conjunction](../references/glossary.md#conjunction) is a predicted close approach between your spacecraft and another object. A CubeSat with no propulsion cannot move out of the way, but it is still expected to be reachable when one is predicted, because the other object may be able to.

### Who screens, and how to sign up

- **Space-Track (US Space Force).** Screens the catalog and sends Conjunction Data Messages ([CDMs](../references/glossary.md#cdm)) to registered owner/operators. Register for an account, submit the satellite registration form a few weeks before launch and keep the point of contact current.[^sfs-handbook]
- **TraCSS (US Office of Space Commerce).** The civil system intended to take over routine spaceflight safety services from the military. It is free, has accepted operator registrations since early 2026 and listed 94 pilot organizations as of December 2026. It is still a pilot and runs in parallel with the military service, and Space-Track itself is not being switched off.[^tracss]
- **EU SST.** The European Union's Space Surveillance and Tracking partnership provides a collision avoidance service free of charge, on request. Registering on its portal is followed by approval, a session with its Front Desk and a Service Configuration Document that fixes the operational interfaces and alert criteria; allow up to two weeks for a new operator.[^eusst-faq] It reports more than 400 organizations receiving its services and more than 700 satellites covered.[^eusst]

This area is changing quickly. Check the current state of all three before launch.

### What a warning contains

A CDM gives the time of closest approach, the predicted miss distance and, where the data allow, a probability of collision. For LEO, the basic criteria in the Space-Track handbook are a CDM when closest approach is within three days, the miss distance within 1 km and the probability of collision at least 1 in 10 million, and an emergency email notification in addition when the probability reaches 1 in 10,000.[^sfs-handbook] There is no automatic phone call any more, so the email contacts on the registration have to be ones that someone reads. These thresholds decide who is told, not whether anyone should maneuver. NASA's own practice is to pursue mitigation when the probability exceeds 1 in 10,000.[^nasa-ca]

### What you can do without propulsion

- **Be reachable.** NASA's handbook asks for a point of contact who can be reached at any time.[^nasa-ca] For a student team that means a monitored shared address and a phone number that someone answers.
- **Keep the record honest.** Mark the spacecraft as maneuverable or not and as active or dead, and report a failure early, so that others stop expecting coordination from it.[^nasa-ca]
- **Share better orbit data if you have it.** An ephemeris from the operator, for example from onboard [GNSS](../references/glossary.md#gnss), is often more reliable than the catalog.[^nasa-ca]
- **Answer other operators.** If the other object can maneuver, its operator may only need confirmation that you cannot.
- **Know whether you can change your drag.** A spacecraft with attitude control can sometimes shift the time of closest approach by flying a high-drag or low-drag attitude for a few orbits. Decide before launch whether you would do this, and write the procedure if so.
- **Stay trackable.** NASA's guidance is at least 10 cm in each major dimension for orbits with a perigee below 2,000 km, and third-party tracking or an aid such as an independently powered beacon for anything smaller.[^nasa-ca] A 1U meets that with nothing to spare; a [PocketQube](../references/glossary.md#pocketqube) does not.

## Duties That Come With a Transmitter

A license to transmit from orbit carries obligations that last as long as the spacecraft does.

- **You must be able to switch it off.** The [ITU](../references/glossary.md#itu) Radio Regulations state that space stations "shall be fitted with devices to ensure immediate cessation of their radio emissions by telecommand" (No. 22.1) and, for the amateur-satellite service, that enough command stations are established before launch to do it (No. 25.11).[^iaru-control]
- **"Immediate" depends on who is being interfered with.** The [IARU](../references/glossary.md#iaru) reads it as a few minutes for a safety service and a few hours for other services, and recommends command stations far enough apart that one local problem cannot take them all out.[^iaru-control]
- **Test the off command and its inverse** before launch and again early in commissioning, and keep the procedure where any operator can find it.
- **Keep licenses and operator authorizations current** for as long as the spacecraft transmits. See [Ground Segment – Regulatory and Operational Considerations](ground-segment.md#regulatory-and-operational-considerations).

## End-of-Life Operations

The design side of disposal is on [Qualification and Launch – End of Life](launch.md#end-of-life). Operations is where it is carried out, usually by a smaller team than the one that launched.

- **Decide the triggers in advance**: a date, a battery capacity, a staffing or funding limit, or an altitude. A mission that ends by neglect ends without passivation.
- **Bring down what matters first.** Final payload data, a last full telemetry dump, and the software and configuration as flown.
- **[Passivate](../references/glossary.md#passivation) by procedure**, in an order that keeps the command link until last: payload off, attitude actuators off, battery discharged or isolated from charging, transmitter disabled.
- **Tell the people who track it.** Mark the object as inactive on Space-Track,[^nasa-ca] and tell your regulator and frequency coordinator that transmissions have ended.
- **Or operate to the end.** A decaying spacecraft is a rare source of data, if the license allows it. Student operators at TU Berlin flew four BEESAT 1U CubeSats through their re-entries within nine months, added SatNOGS stations to raise the data budget, and by the fourth had a plan that returned telemetry until minutes before the spacecraft broke up.[^beesat-eol]
- **Archive and publish.** See [Ground Segment – Data Handling and Archiving](ground-segment.md#data-handling-and-archiving).

## Mission Control Software

A mission control system takes decoded frames from the ground station, turns them into named telemetry with limits and history, and builds, checks and logs the commands going the other way. A small mission can start with scripts and a database. A full system earns its place once several operators share the spacecraft or procedures need to run as scripts. Whichever you choose, use the same one for flatsat testing and for flight, so that every test is also operator training.

<!-- CSR-RESOURCES:START dev-operations-mission-control-software -->
- **[Yamcs](https://yamcs.org/)** `Link` – Mission control framework in Java from Space Applications Services, with commanding, displays and a web interface. Mission databases are written in XTCE, and CCSDS space packets, data link protocols and file delivery (CFDP) are supported. Open source (AGPL-3.0)
- **[OpenC3 COSMOS](https://github.com/OpenC3/cosmos)** `Link` – Command and control system for embedded targets, with tools for sending commands, running scripted procedures, monitoring limits, building telemetry screens, graphing and extracting data. Source on GitHub under OpenC3's own license; read the terms before building a mission on it
- **[Open MCT](https://nasa.github.io/openmct)** `Link` – NASA's web-based framework for mission displays and telemetry visualization, on desktop and mobile. It is a display layer that plugs into an existing ground system; Yamcs names it as one of its display options. Open source
<!-- CSR-RESOURCES:END dev-operations-mission-control-software -->

## Resources

### Conjunction assessment and space traffic coordination

<!-- CSR-RESOURCES:START dev-operations-conjunction-assessment -->
- **[Spaceflight Safety Handbook for Satellite Operators](https://www.space-track.org/documents/SFS_Handbook_For_Operators_V1.7.pdf)** `PDF` – 18th and 19th Space Defense Squadrons, version 1.7, April 2023. How Space-Track's conjunction screening works: registration, screening volumes and schedules, CDM and notification criteria, and what to send for early-orbit support. Free PDF
- **[NASA Spacecraft Conjunction Assessment and Collision Avoidance Best Practices Handbook, Volume 1](https://ntrs.nasa.gov/citations/20260000453)** `Link` – NASA/SP-20205011318 Rev. 2, August 2026. Best practices by mission phase, from orbit selection and trackability through deployment and ephemeris sharing to risk thresholds. Written for NASA missions and useful to any operator. Free PDF
- **[Traffic Coordination System for Space (TraCSS)](https://space.commerce.gov/traffic-coordination-system-for-space-tracss/)** `Link` – The US Office of Space Commerce's civil spaceflight safety service: status, registration instructions and the University Spacecraft Operators Forum. Free, registration required
- **[EU SST services](https://www.eusst.eu/services)** `Link` – Collision avoidance and related services from the EU Space Surveillance and Tracking partnership, provided on request through its portal. Free, registration required
<!-- CSR-RESOURCES:END dev-operations-conjunction-assessment -->

### Operations procedures and lessons learned

<!-- CSR-RESOURCES:START dev-operations-procedures-and-lessons -->
- **[Development and Validation of the Operations Procedures and Manual for a 2U CubeSat, EIRSAT-1, with Three Novel Payloads](https://researchrepository.ucd.ie/entities/publication/c9c90bfc-fa24-4273-b935-681ec3ecc2d6)** `Link` – Rachel Dunwoody, Maeve Doyle, David Murphy et al., 16th International Conference on Space Operations, 2021. How a student team wrote its operations manual and validated every procedure by having someone other than the author run it. Open access
- **[Mission Test Campaign for the EIRSAT-1 Engineering Qualification Model](https://www.mdpi.com/2226-4310/9/2/100)** `Link` – Maeve Doyle, Rachel Dunwoody, Gabriel Finneran et al., *Aerospace* 9(2), 100, 2022. A 27-day rehearsal of the mission on the qualification model: the scenarios, the setup and what it found. Open access
- **[First Flight Results of the MOVE-II CubeSat](https://digitalcommons.usu.edu/smallsat/2019/all2019/49)** `Link` – Sebastian Rueckerl, David Meßmann, Nicolas Appel et al., Small Satellite Conference, 2019. The first eight months in orbit of a student-built 1U, including a negative power budget, watchdog resets and an unexpected spin-up, and how each was handled. Free PDF
- **[New Results and Lessons Learned from the MOVE-II and MOVE-IIb CubeSats](https://digitalcommons.usu.edu/smallsat/2022/all2022/224)** `Link` – Lucien Volk, Rosalinde Borrek, Nicolas Zischka et al., Small Satellite Conference, 2022. Three more years of operations: where the pre-launch thermal, power and attitude models were wrong, and how mission control training was organized. Free PDF
- **[Aalto-1, multi-payload CubeSat: In-orbit results and lessons learned](https://arxiv.org/abs/2101.07722)** `Link` – M. R. Mughal, J. Praks, R. Vainio et al., arXiv:2101.07722, 2021 (published in *Acta Astronautica*). Commissioning and operating a 3U with three payloads when attitude control only partly works. Open access preprint
- **[Lessons Learned from Executing End-of-Life Operations with 4 CubeSats](https://www.nasa.gov/smallsat-institute/community-of-practice/lessons-learned-from-executing-end-of-life-operations-with-4-cubesats/)** `Link` – NASA Small Spacecraft Community of Practice webinar by TU Berlin's student operations team, November 2024, on operating BEESAT-2, -3, -4 and -9 down to re-entry. Free
- **[Controlling Space Station Transmitters](https://www.iaru.org/wp-content/uploads/2019/12/controllingsatellites_v27.pdf)** `PDF` – IARU Satellite Advisor, Rev. 27, 2010. The obligation to be able to switch off a satellite's transmitter by telecommand, and how to arrange command stations to meet it. Free PDF
<!-- CSR-RESOURCES:END dev-operations-procedures-and-lessons -->

---

👉 **Please consider [contributing](../contributing.md)!**

[^eirsat-ops]: Rachel Dunwoody, Maeve Doyle, David Murphy et al., ["Development and Validation of the Operations Procedures and Manual for a 2U CubeSat, EIRSAT-1, with Three Novel Payloads"](https://researchrepository.ucd.ie/entities/publication/c9c90bfc-fa24-4273-b935-681ec3ecc2d6), 16th International Conference on Space Operations, Cape Town, 3–5 May 2021. Open access. Describes the operations manual of a student-led 2U CubeSat from University College Dublin and the operations development tests in which a team member who did not write a procedure follows it under a simulated in-flight scenario, with the feedback driving revisions.

[^eirsat-mission-test]: Maeve Doyle, Rachel Dunwoody, Gabriel Finneran et al., ["Mission Test Campaign for the EIRSAT-1 Engineering Qualification Model"](https://www.mdpi.com/2226-4310/9/2/100), *Aerospace* 9(2), 100, 2022. Open access. The test began on 3 August 2021 and lasted 27 days, with limited two-way communication passes and a power cycle of roughly 45 minutes of sunlight and 45 minutes of eclipse. 19 scenarios were simulated, two of which were not executed, and 41 mission requirements were verified, 5 of which rely solely on mission testing.

[^nasa-ca]: NASA, [*NASA Spacecraft Conjunction Assessment and Collision Avoidance Best Practices Handbook, Volume 1*](https://ntrs.nasa.gov/citations/20260000453), NASA/SP-20205011318 Rev. 2, August 2026. Free PDF. Source for the deployment spacing of roughly 5–15 minutes based on separation velocity (section 5.1), the trackability guidance of at least 10 cm in each major dimension for perigees below 2,000 km, with third-party tracking or a detectability aid such as an autonomously powered beacon otherwise (section 4.5), the Space-Track account, satellite registration and a point of contact reachable around the clock (sections 3.1 and 5.2), setting the active/dead and maneuverable flags and reporting failures early (sections 5.3 and 6.1), operator ephemerides being often more reliable than catalog data (section 6.1), and pursuing mitigation when the probability of collision exceeds 1E-4 (section 6).

[^nasa-soa-ground]: NASA Small Spacecraft Systems Virtual Institute, [*State of the Art in Small Spacecraft Technology*, Chapter 11: Ground Data Systems and Mission Operations](https://www.nasa.gov/smallsat-institute/sst-soa/ground-data-systems-and-mission-operations/) (revision dated May 2026). Open access. Source for new objects taking a week or more to appear with TLEs, and for commissioning as "a critical time in the life of a spacecraft" for which additional time and support personnel are typically scheduled.

[^beesat-eol]: Anton Große Siestrup and Julian Harbeck (TU Berlin), ["Lessons Learned from Executing End-of-Life Operations with 4 CubeSats until their Consecutive Re-Entries"](https://www.nasa.gov/smallsat-institute/community-of-practice/lessons-learned-from-executing-end-of-life-operations-with-4-cubesats/), NASA Small Spacecraft Community of Practice webinar, 13 November 2024. Free. BEESAT-2, -3, -4 and -9 were launched between 2013 and 2019 and re-entered within nine months of each other. The abstract reports that rising atmospheric density strained attitude control and made tracking harder because TLEs went out of date quickly, that SatNOGS stations were added to increase the data budget, and that by the fourth re-entry the operations plan "retrieved telemetry from the satellite until minutes before disintegration".

[^move-ii]: Sebastian Rueckerl, David Meßmann, Nicolas Appel et al., ["First Flight Results of the MOVE-II CubeSat"](https://digitalcommons.usu.edu/smallsat/2019/all2019/49), Small Satellite Conference, 2019. Free PDF. Source for the power shortages, watchdog resets and the spin rate that rose from 200°/s to over 500°/s in the first eight months after the December 2018 launch. The follow-up paper, Lucien Volk et al., ["New Results and Lessons Learned from the MOVE-II and MOVE-IIb CubeSats"](https://digitalcommons.usu.edu/smallsat/2022/all2022/224), Small Satellite Conference, 2022, reports the satellite as still active.

[^aerospace-success]: Catherine C. Venturini et al. (The Aerospace Corporation), ["Improving Mission Success of CubeSats"](https://s3vi.ndc.nasa.gov/ssri-kb/static/resources/Improving%20Mission%20Success%20of%20CubeSats.pdf), Small Satellite Conference, SSC18-IV-02, 2018. Free PDF. Recommendation 4 is the source of the quotation; recommendation 7 puts day-in-the-life testing and a ground station link test with the flight ground station among the four tests to perform first.

[^sfs-handbook]: 18th and 19th Space Defense Squadrons, [*Spaceflight Safety Handbook for Satellite Operators*](https://www.space-track.org/documents/SFS_Handbook_For_Operators_V1.7.pdf), version 1.7, April 2023, linked from [Space-Track's documentation page](https://www.space-track.org/documentation). Free PDF. Source for the registration steps (Space-Track account, satellite registration form, contact a few weeks before launch) and for the basic LEO criteria in Table 5: a CDM when the time of closest approach is within 3 days, the overall miss distance within 1 km and the probability of collision 1E-7 or higher, and a close approach notification by email as well at 1E-4 or higher. The revision history records that version 1.6 removed the phone-call criteria from Tables 5 and 6. The handbook predates TraCSS, so check the current criteria on Space-Track.

[^tracss]: US Office of Space Commerce, [*Traffic Coordination System for Space (TraCSS)*](https://space.commerce.gov/traffic-coordination-system-for-space-tracss/) and its [frequently asked questions](https://space.commerce.gov/traffic-coordination-system-for-space-tracss/tracss-frequently-asked-questions/), read December 2026. Open access. Source for registration being open to satellite operators since early 2026, the aim of a service free of charge worldwide, 94 pilot user organizations with over 15,635 satellites as of December 2026, TraCSS initially running in parallel with the military service, the military's intention to eventually stop routinely providing the services TraCSS offers, and Space-Track not being turned off.

[^eusst]: EU Space Surveillance and Tracking, [*Services*](https://www.eusst.eu/services), read December 2026. Open access. Services are provided on request and free of charge to EU member states and institutions, spacecraft owners and operators and other public and private entities, after registration on the SST portal. The page reports more than 400 organizations receiving the services and more than 700 satellites covered.

[^eusst-faq]: EU Space Surveillance and Tracking, [*FAQ*](https://www.eusst.eu/about-us/faq), read December 2026. Open access. Describes onboarding: portal registration and acceptance of the terms, verification by the Front Desk, a session of about two hours on the Service Configuration Document, which defines the operational and technical interfaces of the collision avoidance service, access to the US 18th/19th Space Defense Squadron CDMs, and regular ephemeris uploads from operators with orbit determination. Approval takes up to about two weeks for a new operator and about four working days for a new spacecraft of a registered operator.

[^iaru-control]: IARU Satellite Advisor and Satellite Frequency Advisory Panel, [*Controlling Space Station Transmitters*](https://www.iaru.org/wp-content/uploads/2019/12/controllingsatellites_v27.pdf), Rev. 27, adopted 2008 and revised August 2010. Free PDF. Quotes No. 22.1 and No. 25.11 of the ITU Radio Regulations, reads "immediate" as a few minutes for interference to a safety service and a few hours for other services, and recommends widely separated command stations. Where a separate command receiver cannot be fitted, it describes a transmitter time-out that needs a ground command to re-enable, subject to the administration's agreement.

# Books

Books, handbooks and technical references for CubeSat development: the foundational texts on spacecraft design and systems engineering, subsystem references, and the handful of open-access books worth reading first.

Most of the classics are expensive. Before buying, check your university library, and check the open-access section below – several good texts cost nothing.

## CubeSat-specific

<!-- CSR-RESOURCES:START ref-books-cubesat-specific -->
- **[CubeSat Handbook: From Mission Design to Operations](https://shop.elsevier.com/books/cubesat-handbook/cappelletti/978-0-12-817884-3)** `Link` – Chantal Cappelletti, Simone Battistini and Benjamin K. Malphrus (eds.), Academic Press/Elsevier, 2021. The most complete single volume dedicated to CubeSats, covering mission design, subsystems, testing, launch and operations. The natural starting reference if you buy one CubeSat book
- **[Nanosatellites: Space and Ground Technologies, Operations and Economics](https://www.wiley-vch.de/en/areas-interest/engineering/nanosatellites-978-1-119-04203-7)** `Link` – Rogerio Atem de Carvalho, Jaime Estela and Martin Langer (eds.), Wiley, 2020. A 700-page edited volume that runs from the history of nanosatellites through subsystem technologies and payloads to ground operations, regulation and economics. Covers the non-engineering side of a mission too, which most engineering texts skip
- **[CubeSat Antenna Design](https://www.wiley-vch.de/en/areas-interest/engineering/cubesat-antenna-design-978-1-119-69258-4)** `Link` – Nacer Chahat (ed.), Wiley-IEEE Press, 2021. The antennas NASA JPL built for its CubeSats, design by design: the Mars Cube One (MarCO) reflectarray, RainCube's deployable Ka-band radar antenna, mesh reflectors, inflatables, patch arrays and metasurface antennas. Reach for it when a [link budget](../development/comms.md) needs more gain than a patch or a dipole can give
<!-- CSR-RESOURCES:END ref-books-cubesat-specific -->

## Space mission and systems engineering

<!-- CSR-RESOURCES:START ref-books-systems-engineering -->
- **[Space Mission Engineering: The New SMAD](https://search.worldcat.org/oclc/747731146)** `Link` – James R. Wertz, David F. Everett and Jeffery J. Puschell (eds.), Microcosm Press, 2011 (Space Technology Library Vol. 28). The standard reference for space mission design, universally known as "SMAD". Broad rather than deep, and the book most often cited when someone needs a first-order estimate for anything. The link is the WorldCat record, which shows the nearest library that holds a copy
- **[Spacecraft Systems Engineering, 4th Edition](https://www.wiley.com/en-be/Spacecraft+Systems+Engineering,+4th+Edition-p-9780470750124)** `Link` – Peter Fortescue, Graham Swinerd and John Stark (eds.), Wiley, 2011. A subsystem-by-subsystem treatment with more engineering depth than SMAD in several areas. Widely used as a university textbook
<!-- CSR-RESOURCES:END ref-books-systems-engineering -->

## Subsystem references

<!-- CSR-RESOURCES:START ref-books-subsystem-references -->
- **[Fundamentals of Spacecraft Attitude Determination and Control](https://link.springer.com/book/10.1007/978-1-4939-0802-8)** `Link` – F. Landis Markley and John L. Crassidis, Springer, 2014. The definitive modern text on [ADCS](../development/gnc.md): attitude representations, estimation, sensors, actuators and control. Mathematically serious, and the reference to reach for when a CubeSat ADCS problem goes beyond B-dot
- **[Spacecraft Thermal Control Handbook, Volume I: Fundamental Technologies](https://arc.aiaa.org/doi/book/10.2514/4.989117)** `Link` – David G. Gilmore (ed.), The Aerospace Press. The standard reference for spacecraft [thermal design](../development/thermal.md), covering environments, analysis methods, coatings, insulation and hardware
- **[Orbital Mechanics for Engineering Students](https://shop.elsevier.com/books/catalog/isbn/9780443290152)** `Link` – Howard D. Curtis, Elsevier, 5th edition, 2026. The most approachable orbital mechanics textbook for engineers, with worked examples and accompanying MATLAB code. A good route into the material behind [orbits and TLEs](../development/gnc.md#orbit-representation-tles)
- **[Fundamentals of Astrodynamics and Applications](https://celestrak.org/software/vallado-sw.php)** `Link` – David A. Vallado, Microcosm Press, 5th edition, 2022. The practitioner's astrodynamics reference, notable for treating the algorithms and reference frames in enough detail to implement them – including SGP4, which matters if you are writing your own propagation. The link is the book's page on CelesTrak, with where to buy it, the errata for every edition and the companion source code
<!-- CSR-RESOURCES:END ref-books-subsystem-references -->

## Security

<!-- CSR-RESOURCES:START ref-books-security -->
- **[The Spacecraft Hacker's Handbook: Exploiting Ground Stations, Flight Software, and Satellite Terminals](https://nostarch.com/spacecraft-hackers-handbook)** `Link` – Andrzej Olchawa and Milenko Starcik, No Starch Press, 2026. A hands-on guide to spacecraft cybersecurity, organized into foundations, the ground segment, the space segment and the user segment. Labs cover flight software such as NASA's [F Prime](../development/flight-software.md) and cFS, CCSDS communications, mission control tools such as Yamcs and OpenC3 COSMOS, SATCOM terminals and GNSS attacks. Needs only a laptop with Docker, no radio hardware. Print edition includes a free ebook. A useful companion when threat-modeling your own [flight software](../development/flight-software.md) and [ground segment](../development/ground-segment.md)
<!-- CSR-RESOURCES:END ref-books-security -->

## Open-access books and long-form guides

These cost nothing and are worth reading.

<!-- CSR-RESOURCES:START ref-books-open-access -->
- **[A Guide to CubeSat Mission and Bus Design](https://pressbooks-dev.oer.hawaii.edu/epet302/)** `Link` – Frances Zhu, University of Hawaiʻi. Open textbook (CC BY 4.0) covering mission design, subsystems, power budgeting and ADCS, built around the Artemis CubeSat Kit, with worked examples and companion spreadsheets
- **[NASA CubeSat 101: Basic Concepts and Processes for First-Time CubeSat Developers](https://www.nasa.gov/wp-content/uploads/2017/03/nasa_csli_cubesat_101_508.pdf)** `PDF` – The standard beginner's guide, focused on the programmatic and regulatory path as much as the engineering. Free
- **[NASA Systems Engineering Handbook (NASA/SP-2016-6105 Rev 2)](https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf)** `PDF` – The reference on requirements, verification, validation and project life cycle. Written for much larger programs, but the concepts scale down cleanly. Free
- **[NASA State of the Art in Small Spacecraft Technology](https://www.nasa.gov/smallsat-institute/sst-soa)** `Link` – Not a book exactly, but a comprehensive, annually updated survey of every smallsat subsystem with current vendor hardware and performance figures. Cited throughout the [development](../development/index.md) pages of this site. Free
<!-- CSR-RESOURCES:END ref-books-open-access -->

---

Know a book that belongs here? Please [contribute](../contributing.md).

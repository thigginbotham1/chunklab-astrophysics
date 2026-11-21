# Astrophysics ChunkLab

Offline, browser-based interactive astrophysics lessons, organized conceptually around Carroll & Ostlie's *An Introduction to Modern Astrophysics*.

## Initial course package
- **A01** — Celestial Sphere
- **A02** — Earth's Rotation and Diurnal Motion
- **A03** — Celestial Coordinate Systems (accepted Nov 5, 2026; interactive horizontal/equatorial coordinates, altitude derivation, one adaptive prior-module review)
- **A04** — Star Visibility: Rising, Setting and Circumpolar Motion (accepted Nov 5, 2026, as-is; interactive altitude diagram, geometric horizon derivation, adaptive one-module review)
- **A05** — Sidereal Time, Solar Time, and Earth’s Orbit (accepted Nov 6, 2026 after defining all derivation variables; orbital geometry, angular-rate derivation, daily transit drift, adaptive one-module review)
- **A06** — The Ecliptic, Earth’s Axial Tilt, and Seasons (accepted Nov 7, 2026; synchronized solar declination, noon altitude and daylight graphs, vector derivation, adaptive single-module review)
- **A07** — Precession, Reference Epochs, and Changing Celestial Coordinates (accepted Nov 9, 2026; 3D pole precession, Earth observer view, motion distinctions, one-module adaptive review)
- **A08** — Stellar Parallax: Measuring Distance by Changing Viewpoint (accepted Nov 9, 2026; synchronized orbit and sky views, interactive trigonometric derivation, five graphical representations, local manipulatives, one-module adaptive review)
- **A09** — Stellar Proper Motion and Tangential Velocity (draft Nov 10, 2026; interactive star tracks, geometry, vector velocity, five representations, assessment and A08 retrieval)
- `index.html` — course launcher
- `Launch_Astrophysics_ChunkLab.bat` — Windows launch helper

Lessons use the browser's local storage to save responses, competence and review history. Keep the lesson file paths and progress-storage keys stable across upgrades. Do not store personal progress data in GitHub.

## Approved A02 correction (Nov 2, 2026)
Replace the misleading rotation drawing in the first section with interactive oblique and north-polar perspectives, and correct the repeated schematic in the representations section. Preserve sliders, quarter-turn control, questions and saved learning records.

## Working process
Commit the original lesson files to this repository as the canonical source. Make future course updates here, and distribute a Windows ZIP for offline use.

## Celestial mechanics sequence (Nov 16, 2026)
- **A09 — Elliptical Orbits: ACCEPTED.** Canonical lesson file: `A09-elliptical-review.html` (filename retained to preserve existing links). Interactive Kepler-law modes, live geometry, derivations, Mars example, conic trajectories.
- **A10 — Newtonian Mechanics:** planned.
- **A11 — Kepler's Laws Derived:** planned.
- **A12 — The Virial Theorem:** planned.
- Existing A09–A11 files are legacy lessons and must be renumbered without losing content or saved progress; the new A09 lesson uses a distinct filename and storage key to avoid collisions.


## Course index reconciliation — November 21, 2026

The course index follows the **proposed** numbering in `CURRICULUM.md`, while retaining all existing lesson files and saved-progress identifiers.

- A09: Proper Motion and Tangential Velocity — draft (`A09.html`).
- A10: Elliptical Orbits — accepted (`A09-elliptical-review.html`; original filename retained).
- A11 in the revised sequence: Kepler's first and second laws — not yet created.
- A12: Newtonian Mechanics — draft (`A10-newtonian-review.html`; original filename retained).
- The previous `A10.html` Flux/Luminosity/Magnitudes lesson remains accepted, and `A11.html` Thermal Radiation/Color/Temperature remains draft. Both are flagged as **earlier-sequence, awaiting migration** because their subject matter spans several future lessons (A19–A26). Do not overwrite or rename them without handling saved progress, links, and content migration.
- No lesson simulations or storage keys were modified in this reconciliation.

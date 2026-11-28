# Astrophysics lesson status reconciliation

Updated 2026-11-28. Source: lesson links and status labels in current `index.html`, supplemented by documented user review decisions. **Status labels in the homepage are not independently verified acceptance records.** No existing lesson files were edited or renamed.

## Current linked lessons

| Filename (stable) | Homepage code | Title | Homepage label | Reconciled interpretation |
|---|---|---|---|---|
| `A01.html` | A01 | The Celestial Sphere | Accepted | Accepted |
| `A02.html` | A02 | Earth's Rotation and Diurnal Motion | Existing lesson | Previously reviewed and revised; homepage says Existing lesson, acceptance unverified |
| `A03.html` | A03 | Celestial Coordinate Systems | Accepted | Accepted |
| `A04.html` | A04 | Star Visibility: Rising, Setting and Circumpolar Motion | Accepted | Accepted |
| `A05.html` | A05 | Sidereal Time, Solar Time and Earth's Orbit | Accepted | Accepted |
| `A06.html` | A06 | The Ecliptic, Axial Tilt and Seasons | Accepted | Accepted |
| `A07.html` | A07 | Precession, Reference Epochs and Celestial Coordinates | Accepted | Accepted |
| `A08.html` | A08 | Stellar Parallax: Measuring Distance | Accepted | Accepted |
| `A09.html` | A09 legacy | Stellar Proper Motion and Tangential Velocity | Draft · earlier sequence | Earlier-sequence draft; do not confuse with accepted elliptical-orbits review |
| `A10.html` | A10 legacy | Stellar Flux, Luminosity and Magnitudes | Accepted · awaiting migration | Homepage accepted/awaiting migration; distinguish from Newtonian draft |
| `A11.html` | A11 legacy | Thermal Radiation, Stellar Color and Temperature | Draft · awaiting migration | Draft; explanations/derivations require review |
| `A09-elliptical-review.html` | A10 curriculum | Elliptical Orbits | Accepted · retained filename | Accepted elliptical-orbits review; retained filename |
| `A10-newtonian-review.html` | A12 curriculum | Newtonian Mechanics | Draft · retained filename | Draft Newtonian review; retained filename |

## Reconciliation decisions

- **Filenames are immutable identifiers for existing links** unless a separate migration is explicitly approved. A09 and A10 each occur in multiple conceptual sequences; do not infer one canonical lesson solely from a display code.
- The current `index.html` labels are preserved as-is; this record documents ambiguities instead of silently rewriting acceptance history.
- User review history confirms acceptance of the elliptical-orbits lesson and earlier celestial/measurement lessons, but does not establish acceptance of the Newtonian draft or A11.
- The homepage label `Accepted · awaiting migration` means acceptance and curriculum placement are separate questions.
- Existing lesson status is not evidence that all related textbook sections or mathematical derivations have been covered.

## Next checks before developing or migrating lessons

1. Verify that each linked HTML file exists and opens correctly in the laptop-to-GitHub workflow.
2. Audit the mathematical explanations and interactive behavior of the Newtonian review and A11 before considering them accepted.
3. Map each existing lesson to one or more permanent curriculum topic IDs without changing its URL.
4. Only after that, update homepage labels to reflect confirmed status and record explicit user acceptance decisions.
5. For each new lesson, link its curriculum ID, source textbook sections, derivations, interactive checks, and acceptance date.

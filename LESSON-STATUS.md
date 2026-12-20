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
| `A10.html` | A10 legacy | Stellar Flux, Luminosity and Magnitudes | **Accepted 2026-12-19** | User explicitly approved this lesson; separate from Newtonian Mechanics draft. Hierarchical link at I.2.1.4. |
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

## Hierarchical homepage migration (2026-11-29)

The homepage now links each original file inside its relevant curriculum topic; the old separate Existing Lessons blocks and student-facing A-codes were removed. All 13 original files were checked for existence; no lesson content or filename was changed. Placement is a navigation crosswalk, not an assertion that all associated topic competencies have been taught.

| Curriculum topic | Linked files |
|---|---|
| I.1.1.2 Celestial sphere and coordinates | `A01.html`, `A03.html` |
| I.1.1.3 Apparent and real motion | `A02.html`, `A04.html`, `A06.html`, `A09.html` |
| I.1.1.4 Time and reference frames | `A05.html`, `A07.html` |
| I.1.3.3 Parallax and distance | `A08.html` |
| I.2.1.3 Blackbody radiation | `A11.html` |
| I.2.1.4 Flux intensity and luminosity | `A10.html` |
| I.3.1.2 Newton's laws | `A10-newtonian-review.html` |
| I.3.2.1 Elliptical orbits | `A09-elliptical-review.html` |

**Outstanding:** browser-based visual/interaction regression testing and deeper mathematical/coverage review. The homepage links were verified in source; no browser rendering test has been performed.

## Explicit acceptance update — 2026-12-19

The user confirmed acceptance of **A10 — Stellar Flux, Luminosity and Magnitudes** (`A10.html`), supported by a screenshot identifying the exact lesson. The HTML header and curriculum homepage status were updated accordingly. This acceptance does **not** apply to `A10-newtonian-review.html` (Newtonian Mechanics), which remains a draft. Existing lesson behavior and filenames were preserved.

## Canonical hierarchical lesson IDs — 2026-12-19

The curriculum position is the canonical student-facing lesson identifier. Original HTML filenames remain stable for backwards compatibility; old A-numbers are legacy implementation names only. Where multiple lessons occupy one topic, an additional decimal segment distinguishes them. Existing lesson headings, document titles, and homepage link labels were updated; instructional text and interaction code were not intentionally changed.

| Canonical ID | Original file |
|---|---|
| I.1.1.2.1 | `A01.html` |
| I.1.1.2.2 | `A03.html` |
| I.1.1.3.1 | `A02.html` |
| I.1.1.3.2 | `A04.html` |
| I.1.1.3.3 | `A06.html` |
| I.1.1.3.4 | `A09.html` |
| I.1.1.4.1 | `A05.html` |
| I.1.1.4.2 | `A07.html` |
| I.1.3.3.1 | `A08.html` |
| I.2.1.3.1 | `A11.html` |
| I.2.1.4.1 | `A10.html` |
| I.3.1.2.1 | `A10-newtonian-review.html` |
| I.3.2.1.1 | `A09-elliptical-review.html` |

Status: I.2.1.4.1 (Stellar Flux, Luminosity and Magnitudes) explicitly accepted 2026-12-19. Newtonian Mechanics remains a draft. Browser cache may temporarily show previous headings; reload the page.

## Explicit acceptance — 2026-12-19

**I.1.2.1.1 — Reflection and Refraction** (`I.1.2.1.1-reflection-refraction.html`) was explicitly accepted by the user. Lesson and homepage status labels updated to Accepted. Mathematical explanations, interactive behavior, and original filename remain unchanged. This acceptance does not extend to other lessons in Physical Optics.

## New Physical Optics draft — 2026-12-19

**I.1.2.1.2 — Lenses and Mirrors** (`I.1.2.1.2-lenses-mirrors.html`) created as a **draft for user review**. Four interactive sections: converging lenses and thin-lens equation; diverging lenses and virtual images; concave mirror focal geometry; thin lensmaker's equation. Includes student-adjustable graphics, numerical values, optional derivations, and paraxial/sign-convention qualifications. Not accepted. Original I.1.2.1.1 remains accepted and unchanged.

## Diagram correction — 2026-12-20

**I.1.2.1.2 — Lenses and Mirrors** remains **Draft for review**. After user raised concerns about the diagrams, the lesson was revised: lens image displays now adapt their scale to calculated image positions and distinguish virtual backward extensions; spherical-mirror reflections are computed from local surface normals instead of forcing rays to a nominal focus; the mirror readout distinguishes exact ray-axis crossing from paraxial R/2; lensmaker focal graphics use calculated focal length with adaptive scale. Source inspection confirmed updated geometry code, but browser-based interaction/visual regression testing remains outstanding. User acceptance is still required.

# Shifter Wiki

## M1 deliverables

| Deliverable | Where |
|---|---|
| Figma (wireframes, mockups, linked screens) | [Figma, version "M1"](FIGMA_M1_VERSION_LINK) |
| Architecture diagram | [[Architecture]] |
| Product Backlog and Sprint Backlog (S3) | [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) |
| CI, Sonar and tests | [GitHub Actions](https://github.com/Shifter-Swent/shifter/actions) · [SonarCloud](https://sonarcloud.io/project/overview?id=Shifter-Swent_shifter) |
| M1 APK | [Build APK run](https://github.com/Shifter-Swent/shifter/actions/runs/38812072155), in its **Artifacts** section |

## Main user flow in M1

1. **Sign in** with Google.
2. **Organizer:** switch to the organizer view, **create an event**, and get its join code.
3. **Volunteer:** **join the event** with the code, **pick one team**, and apply.
4. **Organizer:** in **People → Requests**, accept or reject the request. An accepted volunteer then shows in **People → Participants**, under their team.
5. **Organizer:** on the event's **Overview**, see its missions by team and **add a mission**, with an optional location shown on the **Map**.
6. **Volunteer:** see the event in **My Events**, and withdraw the request while it is still pending.

## Technical

- [[Architecture]]: layers, screens, view models and repositories, kept in step with `main`.
- [Firestore schema](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md): collections, fields and security rules.
- [[Naming conventions]]: how we name branches, commits, classes, functions, tests and test tags.
- [`AGENTS.md`](https://github.com/Shifter-Swent/shifter/blob/main/AGENTS.md): rules for every contributor, human or AI (MVVM, definition of done, PRs).

## Scrum roles

Each Sprint has one Product Owner (PO) and one Scrum Master (SM), in a fixed rotation.

| Sprint | Product Owner | Scrum Master |
|---|---|---|
| S1 | Thibaud | Mehdi |
| S2 | Mattia | Sefa |
| **S3** | **Mehdi** (swapped with Liam) | **Luigi** (swapped with Yuael) |
| S4 | **Liam** (swapped with Mehdi) | **Yuael** (swapped with Luigi) |
| S5 | Sefa | Thibaud |
| S6 | Yuael | Mattia |
| S7 | Luigi | Liam |
| S8 | Thibaud | Mehdi |
| S9 | Mattia | Sefa |
| S10 | Liam | Yuael |

**Swap in S3 and S4:** Liam and Yuael cannot attend the M1 Sprint Review because of personal emergencies, which were discussed beforehand. Mehdi therefore swaps with Liam, and Luigi with Yuael. The rotation goes back to normal after S4.
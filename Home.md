# Shifter Wiki

## Design

- [Figma (M2, kept up to date)](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design): the wireframes, mockups and test tags of every screen on `main`. Each PR that changes a screen updates it.

## M2 deliverables

| Deliverable | Where |
|---|---|
| Figma (wireframes, mockups, linked screens) | [Figma, version "M2"](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design?version-id=2421146843725470710&node-id=110-2&p=f&t=bocHd1vnNeeB5sox-0) |
| Architecture diagram | [[Architecture]] |
| Product Backlog and Sprint Backlog (S6) | [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) |
| CI, Sonar and tests | [GitHub Actions](https://github.com/Shifter-Swent/shifter/actions) · [SonarCloud](https://sonarcloud.io/project/overview?id=Shifter-Swent_shifter) |
| M2 APK | [Build APK run](https://github.com/Shifter-Swent/shifter/actions/runs/43343673899), [Download](https://github.com/Shifter-Swent/shifter/actions/runs/43343673899/artifacts/14000148361) |

## Main user flow in M2

1. **Sign in** with Google, on a single sign-in screen. A new account chooses **Volunteer or Organizer** once; the mode can be changed later in **Settings**.
2. **Organizer:** **create an event** with its start and end dates, **set up its teams**, and share the join code, which can be copied from the event's **Overview**.
3. **Volunteer:** **join the event** with the code, **pick one team**, and apply.
4. **Organizer:** in **People → Requests**, accept or reject the request. In **People → Participants**, **make a volunteer the manager** of their team, or **move a volunteer** to another team.
5. **Organizer or manager:** on the **Overview**, **add or edit a mission**, with its location **picked on the map**, and assign volunteers to it.
6. **Volunteer:** on the event day, see their missions in the **Planning** and get **checked in automatically** by GPS at the mission's location. Location sharing is turned on or off in **Settings**, and an icon in the top bar shows its state.
7. **Manager:** follow the attendance on the **Overview** and **check a missing volunteer in by hand**, even offline (synced once back online), and see the team's volunteers live on the **Map**.
8. **Everyone:** chat in **Discussions**, in the team's channel and the event's general channel (plus the admin channel for the organizer and managers). The manager **announces** in the team's channel, the organizer in the general and admin channels.

## M1 deliverables

| Deliverable | Where |
|---|---|
| Figma (wireframes, mockups, linked screens) | [Figma, version "M1"](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design?version-id=2410751550764725669&node-id=110-2&p=f&t=ffdGPASH0EvBrYbe-0) |
| Architecture diagram | [[Architecture]] |
| Product Backlog and Sprint Backlog (S3) | [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) |
| CI, Sonar and tests | [GitHub Actions](https://github.com/Shifter-Swent/shifter/actions) · [SonarCloud](https://sonarcloud.io/project/overview?id=Shifter-Swent_shifter) |
| M1 APK | [Build APK run](https://github.com/Shifter-Swent/shifter/actions/runs/38846417983), [Download](https://github.com/Shifter-Swent/shifter/actions/runs/38846417983/artifacts/12023835309) |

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

## Risk planning

Risks ahead for the features still to build, and how we plan to handle them. Reviewed at each
Sprint Retrospective.

| Risk | Likelihood | Impact | Plan |
|---|---|---|---|
| **GPS check-in is unreliable**: poor accuracy indoors, permission refused, battery drain | High | High | Location behind an interface, tested with fakes. Generous check-in zones. The manager can always check a volunteer in by hand (#165). Foreground location only (#167) |
| **Offline check-ins get lost**: a queued write the rules deny is silently rolled back on sync | High | High | Store manager check-ins locally first (Room), then sync with retries. Test every check-in path offline, against the emulator rules |
| **Firebase free plan**: no Cloud Functions, so no push notifications, cascading deletes or server-side sync | High | Medium | Design without server code: atomic batches checked by the rules, soft delete for events, in-app announcements instead of push. Decide as a team before adopting the Blaze plan |
| **Manager permissions in the rules**: managers must write their team's missions and check-ins without seeing other teams' data | Medium | High | Extend the rules feature by feature, each with emulator tests for every role (#160, #170) |
| **Camera and QR scanning** for staff arrival | Medium | Medium | CameraX and ML Kit scanning on device, free. Camera behind an interface so the flow is testable without a camera. Manual check-in as fallback |
| **Location picker on the map** (#202) | Medium | Medium | Reusable map component, location stays optional on missions, coordinates typed by hand until the picker is ready |
| **Volunteers' privacy**: live location and team membership visible to others | Medium | High | Location sharing stays opt-in and limited to the event. Members moved out of the team document so only the organizer and the team see them (#170) |

# Shifter Wiki

## Design

- [Figma (M3, kept up to date)](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design): the wireframes, mockups and test tags of every screen on `main`. Each PR that changes a screen updates it.

## Association

- [[Account deletion requests]]: who handles a request to delete an account sent by email, and how.

## Users

- [[User tests]]: who tested Shifter, what they found, and the stories and tasks it led to. Each Sprint Retrospective links it.

## BOTA deliverables

| Deliverable | Where |
|---|---|
| Figma (wireframes, mockups, linked screens) | [Figma, version "BOTA"](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design?version-id=2434116940584175859&node-id=6133-46207&p=f) |
| Architecture diagram | [[Architecture]] |
| CI, Sonar and tests | [GitHub Actions](https://github.com/Shifter-Swent/shifter/actions) · [SonarCloud](https://sonarcloud.io/project/overview?id=Shifter-Swent_shifter) |
| BOTA APK | [Build APK run](https://github.com/Shifter-Swent/shifter/actions/runs/50248863015), [Download](https://github.com/Shifter-Swent/shifter/actions/runs/50248863015/artifacts/17204609306) |

## Main user flow after S10

1. **Sign in** with Google, **accept the terms**, and choose **Volunteer or Organizer**. A short **tutorial** introduces the mode the first time; **Settings** replays it and holds the **theme**, the location sharing, the notifications and the people they have blocked.
2. **Organizer:** **create an event** in steps — details, location, dates, **teams**, then the **2 h slots** volunteers pick on the grid of the event's days. A **Review** reopens any step before **Create** writes the event, its teams and its slots, and shows the **join code**; the **Share** tab shows it again with a **QR code**. Teams are optional: **Manage teams** adds them later.
3. **Volunteer:** **scan the QR code** (or type the code), then apply in steps: the event's **details**, a **team**, and the **shifts** they can work, when the event has any. An event with no team takes the application all the same. Leaving an application that has not been sent asks for a confirmation; from **My Events** they **change their shifts** while the request is pending, and **withdraw** whether it is pending or accepted.
4. **Organizer:** **notified of each new application**, they accept or reject it in **People → Requests**, which shows the shifts the volunteer chose and filters the list by team or by **No team**; the rejection of a request that still has its team can be **undone** right afterwards. In **People → Participants**, they make a volunteer the **manager** of their team, move a volunteer from one team to another, or **add to a team** someone who applied without one.
5. **Organizer or manager:** on the **Overview**, **add the missions** — a manager only those of the teams they manage — each with its hours and, when it has a place, its **address**, alone or with a point picked under the pin on the map.
6. **Organizer:** **generate the schedule**: the app proposes who goes on each mission from the shifts chosen, and it is accepted in one tap, which needs a connection. The spots it leaves open are **assigned by hand** on the **Overview**, where listing who is free needs a connection too, and a save the backend has not confirmed yet leaves the mission marked **Not synced yet**.
7. **Volunteer:** **notified when they are assigned**. On the event day, the **Now card** on their **Overview** shows their current or next mission; on one that has a point on the map, they are **checked in automatically** by GPS, even offline. A mission kept by its **address alone** is not on the map, so they are checked in by hand instead — by their manager, or by the organizer when it has no team — and once the volunteer is late, the card offers to **contact** that person.
8. **Manager:** assigned to missions themselves, they are **checked in automatically** too, from their own **Overview**, where the team's **Now card** shows who is missing. **Notified of a missed check-in** in their team, they **check the volunteer in by hand**, even offline, as the organizer can for any team.
9. **Everyone:** the **Map** shows the missions that have a point, and the people who share their position: a volunteer sees their team; a manager their volunteers, the event's other managers and its organizer; the organizer the staff of every team. A tap on someone opens their card — their role, how far away they are and how old their position is — and **Contact** reaches them in their team's channel, or in the event's admin channel.
10. **Everyone:** chat in the **Chat** tab, where each channel shows its last message and unread count. A channel opens at the **divider** above the messages left unread since the last visit, a button scrolls back down to the latest messages, and the latest **announcement** is pinned at the top once it has scrolled out of sight. A long press on a message **reports** it or **blocks** its author; the organizer handles the reports in **People → Reports**.
11. **Offline:** **My Events** and an event's **Overview**, the volunteer's **Planning** included, open from the phone and say when they **last synced**, while a pill over the tabs says **waiting to sync**, then **synced**. A change kept on the phone that the backend refuses later is said in a Snackbar: a mission created or completed, a team, a closed slot, or a check-in made by hand. What needs a connection instead — deciding on a request, saving a schedule, deleting anything — says so.
12. **After the event:** the organizer can **delete the event**: a slow deletion goes on in the background, and one that was cut short is finished by hand. Anyone can **delete their account** from **Settings** once they no longer organize any event (if they unfortunately don't plan to use Shifter ever again).

## M3 deliverables

| Deliverable | Where |
|---|---|
| Figma (wireframes, mockups, linked screens) | [Figma, version "M3"](https://www.figma.com/design/mO0rO29TWFRdEhGfm0NPDT/Shifter-Design?version-id=2431524910761803614&node-id=6133-46207&p=f) |
| Architecture diagram | [[Architecture]] |
| Product Backlog and Sprint Backlog (S10) | [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) |
| CI, Sonar and tests | [GitHub Actions](https://github.com/Shifter-Swent/shifter/actions) · [SonarCloud](https://sonarcloud.io/project/overview?id=Shifter-Swent_shifter) |
| M3 APK | [Build APK run](https://github.com/Shifter-Swent/shifter/actions/runs/48678741022), [Download](https://github.com/Shifter-Swent/shifter/actions/runs/48678741022/artifacts/16470597627) |

## Main user flow in M3

1. **Sign in** with Google, **accept the terms**, and choose **Volunteer or Organizer**. A short **tutorial** introduces the mode the first time, and can be replayed in **Settings**.
2. **Organizer:** **create an event** with a cover photo, its location and dates, **set up its teams**, and draw its **shifts** on the week grid. The **Share** tab shows the join code and its **QR code**, to copy or send.
3. **Volunteer:** **scan the QR code** (or type the code), **pick a team and the shifts** they can do, and apply. While the request is pending, they can **change their shifts** from **My Events**.
4. **Organizer:** **notified of each new application**, they accept or reject it in **People → Requests**, which shows the shifts it chose. In **People → Participants**, they make a volunteer the **manager** of their team, or move them to another team.
5. **Organizer or manager:** on the **Overview**, **add the missions**, then **generate the schedule**: the app proposes who goes on each mission from the shifts chosen, and it is accepted in one tap. Each mission's card shows who is on it and how many spots are open.
6. **Volunteer:** **notified when they are assigned**. On the event day, the **Now card** on top of the **Planning** shows their current or next mission, and they are **checked in automatically** by GPS, even offline.
7. **Manager:** the team's **Now card** on the **Overview** shows who is there. **Notified of a missed check-in**, they **check the volunteer in by hand**, even offline, and follow their team live on the **Map**.
8. **Everyone:** chat in the **Chat** tab, where each channel shows its last message and unread count. A long press on a message **reports** it or **blocks** its author; the organizer handles the reports in **People → Reports**.
9. **After the event:** the organizer can **delete the event**, and anyone can **delete their account** from **Settings** (if they unfortunately don't plan to use Shifter ever again).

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
8. **Everyone:** chat in the **Chat** tab, in the team's channel and the event's general channel (plus the admin channel for the organizer and managers). The manager **announces** in the team's channel, the organizer in the general and admin channels.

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
- [[Hard parts]]: the short version of what is hard to get right (offline writes, the GPS check-in, the live location, the schedule proposal, the deletions, the notifications, the packages), with where to read more. New here? Start with [Your first contribution](https://github.com/Shifter-Swent/shifter#your-first-contribution) in the README.
- [Firestore schema](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md): collections, fields and security rules.
- [The board](#the-board): how the closed issues move on the Scrum board.
- [[Play Console]]: how to build a signed release bundle, the secrets and who holds the upload key (#687).
- [[Naming conventions]]: how we name branches, commits, classes, functions, tests and test tags.
- [[Sprint Dependencies]]: who waits for whom in each sprint, with its goal, the lanes and the hours.
- [[AI-assisted development]]: how we work with AI agents, from reading the issue to the merge, and who owns the result.
- [`AGENTS.md`](https://github.com/Shifter-Swent/shifter/blob/main/AGENTS.md): rules for every contributor, human or AI (MVVM, definition of done, PRs).

## The board

How the [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) moves the closed issues by itself (#714):

| When | What happens | Done by |
|---|---|---|
| A user story is moved to **Implemented User stories**, once its acceptance criteria are checked | It is closed and stays in that column | The board's workflow **"Auto-close issue"**, set on that column |
| A user story is closed by hand | It goes to **Implemented User stories** | [`board.yml`](https://github.com/Shifter-Swent/shifter/blob/main/.github/workflows/board.yml) |
| Any other issue is closed, e.g. a task by its PR's `Closes #N` | It goes to the current sprint's **Done in N**, the one with the highest N | `board.yml` |

- **"Item closed" is off.** That built-in workflow sent every closed issue to the sprint's Done column: with "Auto-close issue", a story moved to Implemented User stories was closed, then moved away. `board.yml` treats a story and a task differently, so nothing loops.
- **A user story is an issue of type `Feature`**, which the user story template sets. A story without it goes to Done like a task.
- **A new sprint** only needs its column, "Done in N": `board.yml` takes it as soon as it is on the board. So add it when that sprint starts, not before: the tasks still closed in the current sprint would go to the next one. Renaming "Implemented User stories" or the `Status` field makes the runs fail until `board.yml` is updated.
- **The token**: `GITHUB_TOKEN` cannot reach the board, so `board.yml` uses the secret `PROJECT_TOKEN`, a classic token of **Mehdi (Dimspronos)** with only the `project` scope, which **expires on 22 February 2027**. Until it is renewed, closed issues stay where they are and the runs fail in Actions. To renew it: create a new classic token with only the `project` scope, then replace the value of `PROJECT_TOKEN` in the repo's Settings → Secrets and variables → Actions, and update the owner and date here.
- **Trying it**: Actions → "Board - Move closed issues" → Run workflow, with an issue number and "dry run" on, says where the issue would go without moving it. An issue that is open, or was reopened since, is never moved.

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
| **Offline check-ins get lost**: a queued write the rules deny is silently rolled back on sync | High | High | A check-in is an idempotent document keyed by uid (`checkIns/{uid}`), so a replayed write lands in the same place; Firestore's own persisted queue carries it until it is confirmed, so no store of ours was needed and Room was not adopted. Test every check-in path offline, against the emulator rules |
| **Firebase free plan**: no Cloud Functions, so no push notifications, cascading deletes or server-side sync | High | Medium | Design without server code: atomic batches checked by the rules, soft delete for events, in-app announcements instead of push. Decide as a team before adopting the Blaze plan |
| **Manager permissions in the rules**: managers must write their team's missions and check-ins without seeing other teams' data | Medium | High | Extend the rules feature by feature, each with emulator tests for every role (#160, #170) |
| **Camera and QR scanning** for staff arrival | Medium | Medium | CameraX and ML Kit scanning on device, free. Camera behind an interface so the flow is testable without a camera. Manual check-in as fallback |
| **Volunteers' privacy**: live location and team membership visible to others | Medium | High | Location sharing stays opt-in and limited to the event. Members moved out of the team document so only the organizer and the team see them (#170) |

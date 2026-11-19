<!-- Co-authored-by: OpenAI Codex <noreply@openai.com> -->
<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

Who waits for whom, sprint by sprint, issue by issue. The issues and their fields are on the
[Scrum board](https://github.com/orgs/Shifter-Swent/projects/2).

- [Sprint 7](#sprint-7)
- [Sprint 6](#sprint-6)

# Sprint 7

Who waits for whom in sprint 7, issue by issue.

![Sprint 7 dependencies](images/sprint-7-dependencies.png)

## Sprint goal

**"Organizers set their shifts, Shifter proposes the schedule, and everyone hears about it."**

- **Shifts** ([#585](https://github.com/Shifter-Swent/shifter/issues/585), [#502](https://github.com/Shifter-Swent/shifter/issues/502)): the organizer creates the shifts of every day in one go (2 h each), and volunteers pick theirs, day by day, when they apply.
- **Schedule** ([#18](https://github.com/Shifter-Swent/shifter/issues/18)): one tap proposes who works when, from the shifts, the teams and the hours already worked; the Overview shows who is on each mission, day by day.
- **Notifications** ([#29](https://github.com/Shifter-Swent/shifter/issues/29), [#586](https://github.com/Shifter-Swent/shifter/issues/586), [#33](https://github.com/Shifter-Swent/shifter/issues/33), [#587](https://github.com/Shifter-Swent/shifter/issues/587), [#588](https://github.com/Shifter-Swent/shifter/issues/588), [#589](https://github.com/Shifter-Swent/shifter/issues/589)): real Android notifications through an inbox in Firestore, without a server, and a switch per kind in Settings.
- **Google Play** ([#590](https://github.com/Shifter-Swent/shifter/issues/590)): only the Play Console account this sprint, because Google's identity check takes days; the rest is planned for sprint 8.

## How to read it

- One lane per person, grouped by the area they mostly work on: shifts, schedule, notifications. A notification task sits in the lane of whoever owns the code that triggers it.
- Columns go from the first day (left) to the tasks that wait for a teammate (right).
- A **solid arrow** links two issues of the same person, done in order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a teammate, to plug into Firestore or to rebase on it. Until then, it is written against the contract given in its description.
- A **blue pill** ([#592](https://github.com/Shifter-Swent/shifter/issues/592), [#604](https://github.com/Shifter-Swent/shifter/issues/604), [#613](https://github.com/Shifter-Swent/shifter/issues/613)) means the task codes against that contract from the first minute, with its fakes. The 13 notification tasks all need [#613](https://github.com/Shifter-Swent/shifter/issues/613): their arrows are not drawn, the pill says it.
- An **amber "Day 1" pill** marks the pull requests and setup of the first day.
- Box colors and priority pills are the ones of sprint 6: **grey** Sprint Backlog, **green** In Development or In Review, **purple** Done in 7; **P0 red**, **P1 orange**, **P2 grey**. Completed issues stay in purple, with their incoming and outgoing arrows removed.

Status snapshot from the Scrum board on **19 November 2026**, before the sprint starts:

| Status | Issues |
|---|---|
| Sprint Backlog | [#592](https://github.com/Shifter-Swent/shifter/issues/592) to [#620](https://github.com/Shifter-Swent/shifter/issues/620) (29 tasks) |
| Product Backlog, planned for sprint 8 | [#621](https://github.com/Shifter-Swent/shifter/issues/621), [#622](https://github.com/Shifter-Swent/shifter/issues/622), [#623](https://github.com/Shifter-Swent/shifter/issues/623), [#624](https://github.com/Shifter-Swent/shifter/issues/624) |

## Merge first

- **Day one:** the three contracts [#592](https://github.com/Shifter-Swent/shifter/issues/592) (shifts, Thibaud), [#604](https://github.com/Shifter-Swent/shifter/issues/604) (schedule, Yuael) and [#613](https://github.com/Shifter-Swent/shifter/issues/613) (notifications, Luigi), reviewed within 2 h by the ones who depend on them; and the Play Console account [#609](https://github.com/Shifter-Swent/shifter/issues/609) (Mehdi).
- **[#594](https://github.com/Shifter-Swent/shifter/issues/594) before [#595](https://github.com/Shifter-Swent/shifter/issues/595), [#599](https://github.com/Shifter-Swent/shifter/issues/599) and [#603](https://github.com/Shifter-Swent/shifter/issues/603):** four tasks change `MembershipRequestRepositoryFirestore`. Thibaud's [#594](https://github.com/Shifter-Swent/shifter/issues/594) goes first; the others add a few lines and rebase on it.
- **[#593](https://github.com/Shifter-Swent/shifter/issues/593)** before the Shifts screen [#597](https://github.com/Shifter-Swent/shifter/issues/597) (and the automatic shifts [#598](https://github.com/Shifter-Swent/shifter/issues/598) in it) plugs into Firestore; **[#594](https://github.com/Shifter-Swent/shifter/issues/594)** before Change my shifts [#601](https://github.com/Shifter-Swent/shifter/issues/601), and before [#600](https://github.com/Shifter-Swent/shifter/issues/600) really records the shifts.
- **[#607](https://github.com/Shifter-Swent/shifter/issues/607)** before the proposal screen [#610](https://github.com/Shifter-Swent/shifter/issues/610) plugs into the data.
- **[#616](https://github.com/Shifter-Swent/shifter/issues/616) and [#614](https://github.com/Shifter-Swent/shifter/issues/614):** notifications reach the phone once the inbox and the engine are both merged; [#612](https://github.com/Shifter-Swent/shifter/issues/612) then opens the right screen on tap.
- **`OrganizerOverviewScreen.kt`** is changed by [#597](https://github.com/Shifter-Swent/shifter/issues/597) (Shifts button), [#610](https://github.com/Shifter-Swent/shifter/issues/610) (Generate schedule button, and moving `AssignDialog` out of it) and [#615](https://github.com/Shifter-Swent/shifter/issues/615) (missions by day, team menu): Mehdi and Luigi agree on who moves `AssignDialog` first.

Outside the sprint, in the Product Backlog: [#621](https://github.com/Shifter-Swent/shifter/issues/621) (signed build), [#622](https://github.com/Shifter-Swent/shifter/issues/622) (release workflow), [#623](https://github.com/Shifter-Swent/shifter/issues/623) (Play sign-in and map) and [#624](https://github.com/Shifter-Swent/shifter/issues/624) (store page) need [#609](https://github.com/Shifter-Swent/shifter/issues/609).

The plan assumes sprint 6 is finished. If it is not, take out story 9 first ([#619](https://github.com/Shifter-Swent/shifter/issues/619), [#620](https://github.com/Shifter-Swent/shifter/issues/620)), then story 8 ([#595](https://github.com/Shifter-Swent/shifter/issues/595), [#608](https://github.com/Shifter-Swent/shifter/issues/608)), then story 7 ([#599](https://github.com/Shifter-Swent/shifter/issues/599), [#611](https://github.com/Shifter-Swent/shifter/issues/611)).

## Who does what

| Person | Piece | Issues | Hours |
|---|---|---|---|
| Thibaud | Shift data and rules (critical path), new application notification | [#592](https://github.com/Shifter-Swent/shifter/issues/592), [#593](https://github.com/Shifter-Swent/shifter/issues/593), [#594](https://github.com/Shifter-Swent/shifter/issues/594), [#595](https://github.com/Shifter-Swent/shifter/issues/595) | 11 |
| Sefa | Shifts screen, shifts created automatically, team change notification | [#596](https://github.com/Shifter-Swent/shifter/issues/596), [#597](https://github.com/Shifter-Swent/shifter/issues/597), [#598](https://github.com/Shifter-Swent/shifter/issues/598), [#599](https://github.com/Shifter-Swent/shifter/issues/599) | 11.5 |
| Mattia | Shifts on the volunteer side, application decided notification | [#600](https://github.com/Shifter-Swent/shifter/issues/600), [#601](https://github.com/Shifter-Swent/shifter/issues/601), [#602](https://github.com/Shifter-Swent/shifter/issues/602), [#603](https://github.com/Shifter-Swent/shifter/issues/603) | 11.5 |
| Yuael | Schedule contract and algorithm, one-batch assignment, open spots notification | [#604](https://github.com/Shifter-Swent/shifter/issues/604), [#605](https://github.com/Shifter-Swent/shifter/issues/605), [#606](https://github.com/Shifter-Swent/shifter/issues/606), [#607](https://github.com/Shifter-Swent/shifter/issues/607), [#608](https://github.com/Shifter-Swent/shifter/issues/608) | 11.5 |
| Mehdi | Play Console, proposed schedule screen, missed check-in notification, notification taps | [#609](https://github.com/Shifter-Swent/shifter/issues/609), [#610](https://github.com/Shifter-Swent/shifter/issues/610), [#611](https://github.com/Shifter-Swent/shifter/issues/611), [#612](https://github.com/Shifter-Swent/shifter/issues/612) | 12 |
| Luigi (PO) | Notification contract and engine, Overview missions by day | [#613](https://github.com/Shifter-Swent/shifter/issues/613), [#614](https://github.com/Shifter-Swent/shifter/issues/614), [#615](https://github.com/Shifter-Swent/shifter/issues/615) | 10.5 |
| Liam (SM) | Notification inbox, mission and announcement notifications, notification settings | [#616](https://github.com/Shifter-Swent/shifter/issues/616), [#617](https://github.com/Shifter-Swent/shifter/issues/617), [#618](https://github.com/Shifter-Swent/shifter/issues/618), [#619](https://github.com/Shifter-Swent/shifter/issues/619), [#620](https://github.com/Shifter-Swent/shifter/issues/620) | 11.5 |

79.5 h in all, against about 82 h finished in sprint 6 and the course's 11 h of implementation per person and week after M2.

## Updating the diagram

The PNG embeds its Excalidraw scene, like the sprint 6 one.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-7-dependencies.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-7-dependencies.png` with it, then commit and push.

# Sprint 6

Who waits for whom in sprint 6, issue by issue.

![Sprint 6 dependencies](images/sprint-6-dependencies-p2.png)

## Sprint goal

- **"I scan and I join"** ([#501](https://github.com/Shifter-Swent/shifter/issues/501)): the organizer shares the event as a QR code, and the volunteer
  scans it to apply.
- **"I open the app and I know where to go"** ([#499](https://github.com/Shifter-Swent/shifter/issues/499), [#500](https://github.com/Shifter-Swent/shifter/issues/500)), in the event's Overview: the now card,
  for the volunteer and the manager, and missions by day.

## How to read it

- One lane per person. Inside a lane, a **solid arrow** links two issues of the same person, done in
  order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a
  teammate. Until then, it is written against the contract given in its description.
- Box colors show the issue's status on the Scrum board:
  - **Grey:** Sprint Backlog.
  - **Green:** In Development, In Review.
  - **Purple:** Done in 6.
- Small colored pills show the priority independently of the box color: **P0 red**, **P1 orange**,
  **P2 grey**.
- Completed issues stay visible in purple, with **all incoming and outgoing dependency arrows
  removed**. The remaining arrows show outstanding dependencies only.

Status snapshot from the Scrum board on **18 November 2026**:

| Status | Issues |
|---|---|
| Sprint Backlog | #399, #504, #506, #513, #520, #530, #531, #532 |
| In Development | #529 |
| In Review | #276, #398, #408, #509, #510, #521, #525, #527 |
| Done in 6 | #160, #320, #442, #507, #508, #511, #512, #514, #515, #516, #517, #518, #519, #526, #528, #534, #539, #543 |

**Merge first:** [#510](https://github.com/Shifter-Swent/shifter/issues/510) (then #509 and #513), [#529](https://github.com/Shifter-Swent/shifter/issues/529) and [#530](https://github.com/Shifter-Swent/shifter/issues/530) (then #531) and [#525](https://github.com/Shifter-Swent/shifter/issues/525)
(then #532). The rest of the sprint waits on them.

Outside the sprint, in the Product Backlog: [#556](https://github.com/Shifter-Swent/shifter/issues/556) (swipe between days in the Planning) needs #525.

## Who does what

| Person | Piece | Issues |
|---|---|---|
| Thibaud | Share the event from a new tab; delete teams | [#504](https://github.com/Shifter-Swent/shifter/issues/504), [#398](https://github.com/Shifter-Swent/shifter/issues/398), [#399](https://github.com/Shifter-Swent/shifter/issues/399), [#506](https://github.com/Shifter-Swent/shifter/issues/506) |
| Mehdi | Make and read QR codes | [#507](https://github.com/Shifter-Swent/shifter/issues/507), [#508](https://github.com/Shifter-Swent/shifter/issues/508), [#509](https://github.com/Shifter-Swent/shifter/issues/509), [#521](https://github.com/Shifter-Swent/shifter/issues/521) |
| Liam | Join an event by scanning; audit security rules | [#510](https://github.com/Shifter-Swent/shifter/issues/510), [#511](https://github.com/Shifter-Swent/shifter/issues/511), [#512](https://github.com/Shifter-Swent/shifter/issues/512), [#513](https://github.com/Shifter-Swent/shifter/issues/513), [#160](https://github.com/Shifter-Swent/shifter/issues/160) |
| Yuael | Design the now card; share date formats and refresh | [#514](https://github.com/Shifter-Swent/shifter/issues/514), [#515](https://github.com/Shifter-Swent/shifter/issues/515), [#516](https://github.com/Shifter-Swent/shifter/issues/516), [#320](https://github.com/Shifter-Swent/shifter/issues/320), [#526](https://github.com/Shifter-Swent/shifter/issues/526), [#543](https://github.com/Shifter-Swent/shifter/issues/543) |
| Mattia | Bring the now card to life; raise the coverage gate | [#518](https://github.com/Shifter-Swent/shifter/issues/518), [#517](https://github.com/Shifter-Swent/shifter/issues/517), [#519](https://github.com/Shifter-Swent/shifter/issues/519), [#520](https://github.com/Shifter-Swent/shifter/issues/520), [#539](https://github.com/Shifter-Swent/shifter/issues/539) |
| Luigi | A smaller check-in zone, missions by day; fix the map's GPS | [#534](https://github.com/Shifter-Swent/shifter/issues/534), [#525](https://github.com/Shifter-Swent/shifter/issues/525), [#276](https://github.com/Shifter-Swent/shifter/issues/276), [#532](https://github.com/Shifter-Swent/shifter/issues/532), [#527](https://github.com/Shifter-Swent/shifter/issues/527), [#442](https://github.com/Shifter-Swent/shifter/issues/442) |
| Sefa | Give managers their now card; pick the event location | [#528](https://github.com/Shifter-Swent/shifter/issues/528), [#529](https://github.com/Shifter-Swent/shifter/issues/529), [#530](https://github.com/Shifter-Swent/shifter/issues/530), [#531](https://github.com/Shifter-Swent/shifter/issues/531), [#408](https://github.com/Shifter-Swent/shifter/issues/408) |

## Updating the diagram

The PNG embeds its Excalidraw scene, as the [[Architecture]] diagram does.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-6-dependencies-p2.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their
   incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-6-dependencies-p2.png` with it, then commit and push.

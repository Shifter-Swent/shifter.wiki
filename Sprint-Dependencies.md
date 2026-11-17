<!-- Co-authored-by: OpenAI Codex <noreply@openai.com> -->

Who waits for whom in sprint 6, issue by issue. The issues and their fields are on the
[Scrum board](https://github.com/orgs/Shifter-Swent/projects/2).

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
  - **Green:** In Review.
  - **Purple:** Done in 6 (completed, including work delivered by a merged PR).
  - **Grey:** all other statuses.
- All issue boxes have **solid borders**.
- Small colored pills show the priority independently of the box color: **P0 red**, **P1 orange**,
  **P2 grey**.
- Completed issues stay visible in purple, with **all incoming and outgoing dependency arrows
  removed**. The remaining arrows show outstanding dependencies only.

Status snapshot from the Scrum board on **16 November 2026**, with #525 (PR #563), #276
(PR #562) and #527 (PR #575) moved to In Review on 17 November:

| Status | Issues |
|---|---|
| In Review | #160, #276, #398, #408, #442, #519, #525, #526, #527, #543 |
| In Development | #508 |
| Done in 6 | #320, #507, #514, #515, #516, #517, #518, #528, #534, #539 |

The Scrum status is the reference for this snapshot: opening a PR alone does not turn its issue
green until the board says In Review. So #511 (PR #551) and #512 (PR #557) stay grey until their
issues are moved to In Review.

Since the last snapshot, these arrows were removed with their completed issues: #507 → #504;
#514 and #515 → #516, #529 and #530; #528 → #529 and #530; #518 → #517 and #531; #517 → #516
and #519; #516 → #520.

**Merge first:** [#519](https://github.com/Shifter-Swent/shifter/issues/519) (state in the Planning, then #520), [#508](https://github.com/Shifter-Swent/shifter/issues/508) (the camera scanner) and
[#510](https://github.com/Shifter-Swent/shifter/issues/510) (the scan screen, then #509 and #513), [#529](https://github.com/Shifter-Swent/shifter/issues/529) and [#530](https://github.com/Shifter-Swent/shifter/issues/530) (then #531), [#525](https://github.com/Shifter-Swent/shifter/issues/525)
(then #532) and [#526](https://github.com/Shifter-Swent/shifter/issues/526) (then #527). The rest of the sprint waits on them.

The clock and state chain is nearly done: #518 and #517 are merged, #519 is in review, and #520
only waits for it (#516 and #320 are merged). The manager card (#531) now waits only on #529 and
#530: #528, #514, #515 and #518 are merged.

#508 is split in two PRs: the `QrScanner` interface and its fake are merged (PR #546), so #510
can be built against the real interface; the camera implementation will complete #508.

#526 (pull to refresh) was planned to land after #512, #531 and #532; it lands first instead,
because #527 waits on its `RefreshableList`, and they will rebase on its one-line change.

New in Sprint 6 since the last snapshot: #320 (keep why the volunteer is not checked in, merged;
used by #516 and #520), #543 (shared date formats, follows #541 and #515, both merged) and #442
(keep following the GPS after a map failure). None of them blocks or waits for another issue.

Outside the sprint, in the Product Backlog: today's missions ([#522](https://github.com/Shifter-Swent/shifter/issues/522), [#523](https://github.com/Shifter-Swent/shifter/issues/523)) need #517 and
#518, both merged now; [#556](https://github.com/Shifter-Swent/shifter/issues/556) (swipe between days in the Planning) needs #525.

[#539](https://github.com/Shifter-Swent/shifter/issues/539) raises the SonarCloud line coverage
gate from 90% to 95%. It is an independent Sprint 6 task in Mattia's lane, under Project foundations.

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

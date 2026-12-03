<!-- Co-authored-by: OpenAI Codex <noreply@openai.com> -->
<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

Who waits for whom, sprint by sprint, issue by issue. The issues and their fields are on the
[Scrum board](https://github.com/orgs/Shifter-Swent/projects/2).

- [Sprint 9](#sprint-9)
- [Sprint 8](#sprint-8)
- [Sprint 7](#sprint-7)
- [Sprint 6](#sprint-6)

# Sprint 9

> **Live view:** [Shifter · Sprint 9](https://sefaav.github.io/shifter-sprint9/) shows these dependencies and each person's queue (what to do first, what waits for a merge), and the ranked list of *Additional tasks* below. It is the sprint 8 page with sprint 9's data: it reads the [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) each time it opens, so when an issue moves to *Done in 9*, the tasks waiting for it become *Prête* (ready).
>
> The first time, click **Connecter le board** and paste a [GitHub token (classic)](https://github.com/settings/tokens/new?scopes=read:project&description=Shifter%20Sprint%209) with only the `read:project` scope. It stays in your browser. Without one, the page reads the public API and the snapshot a scheduled Action refreshes every three hours.

Who waits for whom in sprint 9, issue by issue.

```mermaid
flowchart LR
  subgraph liam["Liam · Moderation and event covers"]
    direction LR
    n693["#693 Report and block from the chat"]:::P0
    n694["#694 The organizer's reports"]:::P0
    n918["#918 Default cover on My Events"]:::P2
    n919["#919 The cover in the form"]:::P2
  end
  subgraph mattia["Mattia · Chat, unread counts, requests"]
    direction LR
    n577["#577 The Discussions screens restyled"]:::P2
    n702["#702 Pin the latest announcement"]:::P2
    n705["#705 Mark read only once seen"]:::P2
    n706["#706 A channel's last message and unread"]:::P2
    n707["#707 Load every channel's unread count"]:::P2
    n715["#715 Where the unread messages start"]:::P2
    n716["#716 Back down to the new messages"]:::P2
    n733["#733 Break a group after a gap"]:::P2
    n822["#822 The requests list redesigned"]:::P1
    n825["#825 Shared shift picking rules"]:::P1
    n901["#901 Who reads a manager's position"]:::P2
  end
  subgraph luigi["Luigi · First screens, documentation, teams"]
    direction LR
    n748["#748 Introduce the app at first launch"]:::P1
    n749["#749 Confirm the mode chosen"]:::P1
    n924["#924 README: architecture and setup"]:::P0
    n927["#927 E2E test, offline check-in"]:::P1
    n929["#929 Team creation and management redesigned"]:::P1
  end
  subgraph sefa["Sefa · Account deletion and privacy"]
    direction LR
    n690["#690 Delete an account from Settings"]:::P0
    n817["#817 Administrative cleanup"]:::P1
    n902["#902 Hide a position from a blocked teammate"]:::P1
  end
  subgraph thibaud["Thibaud · PO · Event deletion and forms"]
    direction LR
    n801["#801 Delete an event from the app"]:::P0
    n802["#802 Tell the members their event is gone"]:::P2
    n904["#904 Event dates by picker only"]:::P1
  end
  subgraph yuael["Yuael · Event day, the map, offline"]
    direction LR
    n341["#341 The check-in's own time"]:::P1
    n490["#490 Say when positions cannot be read"]:::P2
    n740["#740 The pin disappears, the map sticks"]:::P1
    n860["#860 A queued message refused"]:::P1
  end
  subgraph mehdi["Mehdi · SM · Offline mode and end-to-end tests"]
    direction LR
    n181["#181 Offline writes no longer hang"]:::P0
    n506["#506 Share the QR code as an image"]:::P2
    n926["#926 E2E test, scheduling and assignment"]:::P1
  end
  subgraph flight["In review, outside the sprint"]
    direction LR
    n689(["#689 · PR #932"]):::flight
    n800(["#800 · PR #912"]):::flight
    n703(["#703 · in review"]):::flight
  end
  n740 -.-> n490
  n689 --> n690
  n706 --> n707
  n703 --> n707
  n705 --> n715
  n705 --> n716
  n749 --> n748
  n800 --> n801
  n801 --> n802
  n689 --> n817
  n918 --> n919
  n926 -.-> n927
  classDef P0 stroke:#f2555a,stroke-width:2px;
  classDef P1 stroke:#f2994a,stroke-width:2px;
  classDef P2 stroke:#7c8699,stroke-width:1px;
  classDef flight stroke:#6ea8fe,stroke-width:2px,stroke-dasharray:4 3;
```

## Sprint goal

**"The app is reliable, consistent and documented enough for M3, and what Google Play requires is finished."**

- **Mandatory for M3**: offline writes that no longer hang, with a visible state ([#181](https://github.com/Shifter-Swent/shifter/issues/181)), the two end-to-end tests M3 asks for ([#926](https://github.com/Shifter-Swent/shifter/issues/926), [#927](https://github.com/Shifter-Swent/shifter/issues/927), which bring the suite to four and cover both epics), and the README with the architecture, the setup and the contribution guidelines ([#924](https://github.com/Shifter-Swent/shifter/issues/924)). The Sonar gate was cleared by [PR #853](https://github.com/Shifter-Swent/shifter/pull/853) ([#833](https://github.com/Shifter-Swent/shifter/issues/833), closed).
- **Finish what Google Play requires**: deleting an account from Settings ([#690](https://github.com/Shifter-Swent/shifter/issues/690)) and the administrative cleanup behind it ([#817](https://github.com/Shifter-Swent/shifter/issues/817)), both waiting on [#689](https://github.com/Shifter-Swent/shifter/issues/689) ([PR #932](https://github.com/Shifter-Swent/shifter/pull/932)); reporting and blocking from the chat ([#693](https://github.com/Shifter-Swent/shifter/issues/693), [#694](https://github.com/Shifter-Swent/shifter/issues/694)), after [#692](https://github.com/Shifter-Swent/shifter/issues/692).
- **The coaches' feedback of [#839](https://github.com/Shifter-Swent/shifter/issues/839)**: the team screens repeated since M2 ([#929](https://github.com/Shifter-Swent/shifter/issues/929), rows 10, 11 and 34), the event date pickers ([#904](https://github.com/Shifter-Swent/shifter/issues/904), row 1), the map that gets stuck ([#740](https://github.com/Shifter-Swent/shifter/issues/740), row 15), the members told their event was deleted ([#801](https://github.com/Shifter-Swent/shifter/issues/801), [#802](https://github.com/Shifter-Swent/shifter/issues/802)), the requests list ([#822](https://github.com/Shifter-Swent/shifter/issues/822)) and the export button that does nothing ([#506](https://github.com/Shifter-Swent/shifter/issues/506), row 14, named at both M1 and M2).
- **Carried from sprint 7 and 8**: the chat's unread counts and its restyle ([#705](https://github.com/Shifter-Swent/shifter/issues/705), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#577](https://github.com/Shifter-Swent/shifter/issues/577)), the first screens ([#749](https://github.com/Shifter-Swent/shifter/issues/749), [#748](https://github.com/Shifter-Swent/shifter/issues/748)), the check-in's own time ([#341](https://github.com/Shifter-Swent/shifter/issues/341)) and the event-day map ([#490](https://github.com/Shifter-Swent/shifter/issues/490)).

## How to read it

- One lane per person, grouped as the live view groups them: each person works mostly on one subject, so everyone knows whom to ask for a review.
- A **solid arrow** links two issues done in order: the one at the tip needs the one at the tail merged.
- A **dotted arrow** is a merge order, not a need: the same file, so whoever merges second rebases.
- The **dashed blue boxes** are the three issues in review outside the sprint that tasks here wait for: [#689](https://github.com/Shifter-Swent/shifter/issues/689) ([PR #932](https://github.com/Shifter-Swent/shifter/pull/932)), [#800](https://github.com/Shifter-Swent/shifter/issues/800) ([PR #912](https://github.com/Shifter-Swent/shifter/pull/912)) and [#703](https://github.com/Shifter-Swent/shifter/issues/703).
- Box outlines carry the priority: **P0 red**, **P1 orange**, **P2 grey**. In the live view, box colours are the Scrum statuses — **grey** Sprint Backlog, **green** In Development or In Review, **purple** Done in 9 — and a completed issue keeps its place, dimmed, with its arrows removed.
- An **amber "jour 1" pill** in the live view marks what to start on the first day: [#181](https://github.com/Shifter-Swent/shifter/issues/181), [#705](https://github.com/Shifter-Swent/shifter/issues/705), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#740](https://github.com/Shifter-Swent/shifter/issues/740), [#749](https://github.com/Shifter-Swent/shifter/issues/749), [#825](https://github.com/Shifter-Swent/shifter/issues/825), [#918](https://github.com/Shifter-Swent/shifter/issues/918), [#924](https://github.com/Shifter-Swent/shifter/issues/924), [#926](https://github.com/Shifter-Swent/shifter/issues/926).
- Hours are the board's estimates, which are in minutes.

Status snapshot from the Scrum board on **4 December 2026**:

| Status | Issues |
|---|---|
| Sprint Backlog, Sprint 9 | the 33 assigned tasks of the diagram, and 40 with nobody |
| Estimated | 82.17 h assigned, 91.5 h unassigned |
| In review behind them | [#689](https://github.com/Shifter-Swent/shifter/issues/689) ([PR #932](https://github.com/Shifter-Swent/shifter/pull/932)), [#800](https://github.com/Shifter-Swent/shifter/issues/800) ([PR #912](https://github.com/Shifter-Swent/shifter/pull/912)), [#703](https://github.com/Shifter-Swent/shifter/issues/703) |

[#833](https://github.com/Shifter-Swent/shifter/issues/833) (Sonar) closed and [#881](https://github.com/Shifter-Swent/shifter/issues/881) (the map audience) left the backlog after the dependency audit of 3 December, which is why the sprint holds 73 tasks rather than the 75 that audit counted.

## Merge first

- **Day one:** [#825](https://github.com/Shifter-Swent/shifter/issues/825) (Mattia, 1 h) shares the shift picking rules that [#925](https://github.com/Shifter-Swent/shifter/issues/925) needs — the only cross-person gate inside the sprint, and what the coaches' row 4 waits for; [#926](https://github.com/Shifter-Swent/shifter/issues/926) (Mehdi) extends `EndToEndDriver`, which [#927](https://github.com/Shifter-Swent/shifter/issues/927) (Luigi) builds its offline step on; [#918](https://github.com/Shifter-Swent/shifter/issues/918) (Liam) creates the `EventCover` that [#919](https://github.com/Shifter-Swent/shifter/issues/919) draws; [#706](https://github.com/Shifter-Swent/shifter/issues/706) before [#707](https://github.com/Shifter-Swent/shifter/issues/707), and [#749](https://github.com/Shifter-Swent/shifter/issues/749) before [#748](https://github.com/Shifter-Swent/shifter/issues/748).
- **[#689](https://github.com/Shifter-Swent/shifter/issues/689)** ([PR #932](https://github.com/Shifter-Swent/shifter/pull/932), in review) before [#690](https://github.com/Shifter-Swent/shifter/issues/690) and [#817](https://github.com/Shifter-Swent/shifter/issues/817) (Sefa): the repositories must delete the account's data before Settings offers it and before the cleanup script has anything to verify.
- **[#800](https://github.com/Shifter-Swent/shifter/issues/800)** ([PR #912](https://github.com/Shifter-Swent/shifter/pull/912), in review) before [#801](https://github.com/Shifter-Swent/shifter/issues/801), and [#801](https://github.com/Shifter-Swent/shifter/issues/801) before [#802](https://github.com/Shifter-Swent/shifter/issues/802) (Thibaud): the repository, then the organizer's screen, then what its members see.
- **[#703](https://github.com/Shifter-Swent/shifter/issues/703)** (in review) before [#707](https://github.com/Shifter-Swent/shifter/issues/707) (Mattia), which reads the `latest` it observes.
- **[#705](https://github.com/Shifter-Swent/shifter/issues/705)** before [#715](https://github.com/Shifter-Swent/shifter/issues/715) and [#716](https://github.com/Shifter-Swent/shifter/issues/716) (Mattia): they both read its `readUpTo`.
- **[#901](https://github.com/Shifter-Swent/shifter/issues/901)** and [#902](https://github.com/Shifter-Swent/shifter/issues/902) before [#882](https://github.com/Shifter-Swent/shifter/issues/882) and [#883](https://github.com/Shifter-Swent/shifter/issues/883): the consent text must ship before the readers. Both tails are unassigned, so they only matter if the sprint reaches them.
- **Files several people touch:** `EndToEndDriver.kt` ([#926](https://github.com/Shifter-Swent/shifter/issues/926), then [#927](https://github.com/Shifter-Swent/shifter/issues/927)), the form ViewModels ([#181](https://github.com/Shifter-Swent/shifter/issues/181) against [#904](https://github.com/Shifter-Swent/shifter/issues/904)), `firestore.rules` ([#902](https://github.com/Shifter-Swent/shifter/issues/902) and [#689](https://github.com/Shifter-Swent/shifter/issues/689)), `TeamChatViewModel` ([#705](https://github.com/Shifter-Swent/shifter/issues/705), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#860](https://github.com/Shifter-Swent/shifter/issues/860), [#693](https://github.com/Shifter-Swent/shifter/issues/693)), `ChatMessageList.kt` ([#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733)) and `MapViewModel` ([#740](https://github.com/Shifter-Swent/shifter/issues/740) then [#490](https://github.com/Shifter-Swent/shifter/issues/490), the same person on purpose). Whoever merges last rebases.

## Who does what

| Person | Team | Issues | Hours |
|---|---|---|---|
| Liam | Moderation and event covers | [#693](https://github.com/Shifter-Swent/shifter/issues/693), [#694](https://github.com/Shifter-Swent/shifter/issues/694), [#918](https://github.com/Shifter-Swent/shifter/issues/918), [#919](https://github.com/Shifter-Swent/shifter/issues/919) | 10 |
| Mattia | Chat, unread counts, requests | [#577](https://github.com/Shifter-Swent/shifter/issues/577), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#705](https://github.com/Shifter-Swent/shifter/issues/705), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733), [#822](https://github.com/Shifter-Swent/shifter/issues/822), [#825](https://github.com/Shifter-Swent/shifter/issues/825), [#901](https://github.com/Shifter-Swent/shifter/issues/901) | 19.08 |
| Luigi | First screens, documentation, teams | [#748](https://github.com/Shifter-Swent/shifter/issues/748), [#749](https://github.com/Shifter-Swent/shifter/issues/749), [#924](https://github.com/Shifter-Swent/shifter/issues/924), [#927](https://github.com/Shifter-Swent/shifter/issues/927), [#929](https://github.com/Shifter-Swent/shifter/issues/929) | 13 |
| Sefa | Account deletion and privacy | [#690](https://github.com/Shifter-Swent/shifter/issues/690), [#817](https://github.com/Shifter-Swent/shifter/issues/817), [#902](https://github.com/Shifter-Swent/shifter/issues/902) | 10 |
| Thibaud | PO · Event deletion and forms | [#801](https://github.com/Shifter-Swent/shifter/issues/801), [#802](https://github.com/Shifter-Swent/shifter/issues/802), [#904](https://github.com/Shifter-Swent/shifter/issues/904) | 10.08 |
| Yuael | Event day, the map, offline | [#341](https://github.com/Shifter-Swent/shifter/issues/341), [#490](https://github.com/Shifter-Swent/shifter/issues/490), [#740](https://github.com/Shifter-Swent/shifter/issues/740), [#860](https://github.com/Shifter-Swent/shifter/issues/860) | 10 |
| Mehdi | SM · Offline mode and end-to-end tests | [#181](https://github.com/Shifter-Swent/shifter/issues/181), [#506](https://github.com/Shifter-Swent/shifter/issues/506), [#926](https://github.com/Shifter-Swent/shifter/issues/926) | 10 |

82.17 h in all, for 7 people × 10 h. Mattia carries 19.08 h, of which the Discussions restyle and its family ([#577](https://github.com/Shifter-Swent/shifter/issues/577), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733)) answer no M3 criterion and no row of [#839](https://github.com/Shifter-Swent/shifter/issues/839): that is what slips if something must. The hours count the work on each issue, code or not; reviews come on top.

## Additional tasks — if time permits

40 tasks of the Sprint 9 backlog have nobody, 91.5 h in all — more than the sprint again. Nobody has capacity for them: the seven lanes above already hold 82.17 h against 70 h. They are ranked by what M3 is graded on, then the coaches' feedback of [#839](https://github.com/Shifter-Swent/shifter/issues/839), then how much each one unblocks. Take them from the top when something frees up; the same ranking is in the live view, under *S'il reste du temps*.

The first seven, and why:

- **1. [#925](https://github.com/Shifter-Swent/shifter/issues/925)** — Coaches' row 4, and M3 Functionality: an organizer can assign a volunteer outside every shift they chose. Waits only on #825, an hour on day one.
- **2. [#296](https://github.com/Shifter-Swent/shifter/issues/296)** — Row 18: a rejected application disappears without a word. P0, and the volunteer side of #200.
- **3. [#739](https://github.com/Shifter-Swent/shifter/issues/739)** — Row 5: My events loads once, so an accepted volunteer still reads "pending".
- **4. [#928](https://github.com/Shifter-Swent/shifter/issues/928)** — Row 7: People loads once. The last screen of a family whose shape is already settled elsewhere.
- **5. [#747](https://github.com/Shifter-Swent/shifter/issues/747)** — Row 2: the forms still show raw coordinates. #746 is merged, so it is free.
- **6. [#200](https://github.com/Shifter-Swent/shifter/issues/200)** — Row 17: a rejection is final. P0, and what #296 shows the volunteer.
- **7. [#823](https://github.com/Shifter-Swent/shifter/issues/823)** — M3 offline: an announcement sent offline is never posted. Needs the stand-up decision in the issue.

**Pull in first — mandatory for M3, and the coaches' feedback**

| # | Issue | Title | Priority | Estimate | Waits for |
|---|---|---|---|---|---|
| 1 | [#925](https://github.com/Shifter-Swent/shifter/issues/925) | Refuse assignments outside a volunteer's shifts | P1 | 180 min | [#825](https://github.com/Shifter-Swent/shifter/issues/825) |
| 2 | [#296](https://github.com/Shifter-Swent/shifter/issues/296) | Show the volunteer the status of their application | P0 | 150 min | — |
| 3 | [#739](https://github.com/Shifter-Swent/shifter/issues/739) | Follow the volunteer's application status live | P1 | 150 min | — |
| 4 | [#928](https://github.com/Shifter-Swent/shifter/issues/928) | Follow People live | P1 | 150 min | — |
| 5 | [#747](https://github.com/Shifter-Swent/shifter/issues/747) | Remove the coordinate fields from the forms | P1 | 90 min | — |
| 6 | [#200](https://github.com/Shifter-Swent/shifter/issues/200) | Make membership decisions reversible and allow reapplying. | P0 | 240 min | — |
| 7 | [#823](https://github.com/Shifter-Swent/shifter/issues/823) | Handle an announcement sent offline | P1 | 120 min | — |
**Correctness, security and reliability**

| # | Issue | Title | Priority | Estimate | Waits for |
|---|---|---|---|---|---|
| 8 | [#337](https://github.com/Shifter-Swent/shifter/issues/337) | Stop volunteers who left an event from reading its missions and check-ins | P1 | 150 min | — |
| 9 | [#753](https://github.com/Shifter-Swent/shifter/issues/753) | Check the organizer's assignments in the rules | P1 | 150 min | — |
| 10 | [#784](https://github.com/Shifter-Swent/shifter/issues/784) | Refuse overlapping missions when saving a schedule | P1 | 150 min | — |
| 11 | [#850](https://github.com/Shifter-Swent/shifter/issues/850) | Say when location sharing only has the approximate location | P2 | 90 min | — |
| 12 | [#474](https://github.com/Shifter-Swent/shifter/issues/474) | Hide the teams' members from candidates | P2 | 60 min | — |
**Experience and consistency**

| # | Issue | Title | Priority | Estimate | Waits for |
|---|---|---|---|---|---|
| 13 | [#930](https://github.com/Shifter-Swent/shifter/issues/930) | Guide the organizer through the event setup with a checklist | P2 | 240 min | — |
| 14 | [#907](https://github.com/Shifter-Swent/shifter/issues/907) | Harmonize the mission cards of the three roles | P2 | 240 min | — |
| 15 | [#765](https://github.com/Shifter-Swent/shifter/issues/765) | Call the join code by one name | P2 | 30 min | — |
| 16 | [#595](https://github.com/Shifter-Swent/shifter/issues/595) | Notify organizers of new applications | P2 | 90 min | — |
| 17 | [#915](https://github.com/Shifter-Swent/shifter/issues/915) | Show the pull to refresh as a floating bubble | P2 | 150 min | — |
**The design families — cosmetic, large, and mostly waiting on each other**

| # | Issue | Title | Priority | Estimate | Waits for |
|---|---|---|---|---|---|
| 18 | [#894](https://github.com/Shifter-Swent/shifter/issues/894) | Float the top bar as bubbles | P2 | 150 min | — |
| 19 | [#914](https://github.com/Shifter-Swent/shifter/issues/914) | Swipe between the tabs of an event | P2 | 240 min | [#894](https://github.com/Shifter-Swent/shifter/issues/894) |
| 20 | [#916](https://github.com/Shifter-Swent/shifter/issues/916) | Swipe from an event back to My events | P2 | 180 min | [#914](https://github.com/Shifter-Swent/shifter/issues/914) |
| 21 | [#895](https://github.com/Shifter-Swent/shifter/issues/895) | Switch events from the title of the top bar | P2 | 150 min | [#894](https://github.com/Shifter-Swent/shifter/issues/894), [#914](https://github.com/Shifter-Swent/shifter/issues/914) |
| 22 | [#893](https://github.com/Shifter-Swent/shifter/issues/893) | Run the map behind the top bar | P2 | 60 min | [#894](https://github.com/Shifter-Swent/shifter/issues/894) |
| 23 | [#920](https://github.com/Shifter-Swent/shifter/issues/920) | Store event cover photos in Firebase Storage | P2 | 240 min | — |
| 24 | [#921](https://github.com/Shifter-Swent/shifter/issues/921) | Choose a cover photo when creating an event | P2 | 240 min | [#919](https://github.com/Shifter-Swent/shifter/issues/919), [#920](https://github.com/Shifter-Swent/shifter/issues/920) |
| 25 | [#922](https://github.com/Shifter-Swent/shifter/issues/922) | Show the organizer's photo on the event covers | P2 | 150 min | [#918](https://github.com/Shifter-Swent/shifter/issues/918) |
| 26 | [#923](https://github.com/Shifter-Swent/shifter/issues/923) | Delete an event's cover photo when the event or the account is deleted | P1 | 150 min | [#920](https://github.com/Shifter-Swent/shifter/issues/920), [#921](https://github.com/Shifter-Swent/shifter/issues/921) |
| 27 | [#873](https://github.com/Shifter-Swent/shifter/issues/873) | Redesign the live map | P2 | — | — |
| 28 | [#875](https://github.com/Shifter-Swent/shifter/issues/875) | Redesign the mission pins | P2 | 150 min | [#874](https://github.com/Shifter-Swent/shifter/issues/874) |
| 29 | [#877](https://github.com/Shifter-Swent/shifter/issues/877) | Raise a mission card on tap | P2 | 180 min | [#874](https://github.com/Shifter-Swent/shifter/issues/874) |
| 30 | [#884](https://github.com/Shifter-Swent/shifter/issues/884) | Show each role its missions | P2 | 90 min | [#874](https://github.com/Shifter-Swent/shifter/issues/874), [#881](https://github.com/Shifter-Swent/shifter/issues/881) |
| 31 | [#885](https://github.com/Shifter-Swent/shifter/issues/885) | Filter the map by role | P2 | 90 min | [#881](https://github.com/Shifter-Swent/shifter/issues/881) |
| 32 | [#889](https://github.com/Shifter-Swent/shifter/issues/889) | Share the organizer's position | P2 | 150 min | [#655](https://github.com/Shifter-Swent/shifter/issues/655), [#888](https://github.com/Shifter-Swent/shifter/issues/888) |
| 33 | [#876](https://github.com/Shifter-Swent/shifter/issues/876) | Merge the missions sharing a place | P2 | 90 min | [#875](https://github.com/Shifter-Swent/shifter/issues/875) |
| 34 | [#878](https://github.com/Shifter-Swent/shifter/issues/878) | Swipe between missions in the card | P2 | 120 min | [#877](https://github.com/Shifter-Swent/shifter/issues/877) |
| 35 | [#879](https://github.com/Shifter-Swent/shifter/issues/879) | Open the route to a mission | P2 | 60 min | [#877](https://github.com/Shifter-Swent/shifter/issues/877) |
| 36 | [#880](https://github.com/Shifter-Swent/shifter/issues/880) | Fold the mission card | P2 | 150 min | [#877](https://github.com/Shifter-Swent/shifter/issues/877) |
| 37 | [#886](https://github.com/Shifter-Swent/shifter/issues/886) | Open a person's card | P2 | 180 min | [#877](https://github.com/Shifter-Swent/shifter/issues/877), [#881](https://github.com/Shifter-Swent/shifter/issues/881) |
| 38 | [#887](https://github.com/Shifter-Swent/shifter/issues/887) | Contact a person from the map | P2 | 60 min | [#886](https://github.com/Shifter-Swent/shifter/issues/886) |
| 39 | [#882](https://github.com/Shifter-Swent/shifter/issues/882) | Show a volunteer their team and manager | P2 | 90 min | [#881](https://github.com/Shifter-Swent/shifter/issues/881), [#890](https://github.com/Shifter-Swent/shifter/issues/890), [#901](https://github.com/Shifter-Swent/shifter/issues/901), [#902](https://github.com/Shifter-Swent/shifter/issues/902) |
| 40 | [#883](https://github.com/Shifter-Swent/shifter/issues/883) | Show a manager the staff | P2 | 90 min | [#881](https://github.com/Shifter-Swent/shifter/issues/881), [#888](https://github.com/Shifter-Swent/shifter/issues/888), [#889](https://github.com/Shifter-Swent/shifter/issues/889), [#901](https://github.com/Shifter-Swent/shifter/issues/901) |

## Updating the diagram

The diagram above is a Mermaid block, so it is edited as text in this page: one `subgraph` per person,
a solid arrow for a need, a dotted one for a merge order, and the `classDef` lines at the end carry
the priority colours. The live view draws the same graph from the same data.

To replace it with an Excalidraw PNG, as sprints 6 to 8 have:

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-8-dependencies.png` into https://excalidraw.com: that diagram opens, editable,
   and the lanes can be renamed and refilled from the table above.
3. Keep the sprint 8 legend: **grey** Sprint Backlog, **green** In Development or In Review,
   **purple** Done in 9; **P0 red**, **P1 orange**, **P2 grey**; a dashed border for an issue carried
   from sprint 8. Completed boxes stay purple, with their arrows removed.
4. Export as PNG with **Embed scene** checked, save it as `images/sprint-9-dependencies.png`, replace
   the Mermaid block with `![Sprint 9 dependencies](images/sprint-9-dependencies.png)`, then commit
   and push.

# Sprint 8

> **Live view:** [Shifter · Sprint 8](https://dimspronos.github.io/shifter-sprint8/) shows these dependencies and each person's queue (what to do first, what waits for a merge). It reads the [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) each time it opens: when an issue moves to *Done in 8*, the tasks waiting for it become *Prête* (ready).
>
> The first time, click **Connecter le board** and paste a [GitHub token (classic)](https://github.com/settings/tokens/new?scopes=read:project&description=Shifter%20Sprint%208) with only the `read:project` scope. It stays in your browser.

Who waits for whom in sprint 8, issue by issue.

![Sprint 8 dependencies](images/sprint-8-dependencies.png)

## Sprint goal

**"Shifter is ready for Google Play's closed testing, and the M2 feedback is applied."**

- **Finish sprint 7**: the shifts left ([#601](https://github.com/Shifter-Swent/shifter/issues/601), [#602](https://github.com/Shifter-Swent/shifter/issues/602), [#603](https://github.com/Shifter-Swent/shifter/issues/603)), the Overview by day ([#615](https://github.com/Shifter-Swent/shifter/issues/615)), the notifications of [#595](https://github.com/Shifter-Swent/shifter/issues/595) and [#599](https://github.com/Shifter-Swent/shifter/issues/599), the last tap of [#612](https://github.com/Shifter-Swent/shifter/issues/612), and the unread counts of the channel list ([#703](https://github.com/Shifter-Swent/shifter/issues/703), [#704](https://github.com/Shifter-Swent/shifter/issues/704), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#733](https://github.com/Shifter-Swent/shifter/issues/733)).
- **Google Play** ([#590](https://github.com/Shifter-Swent/shifter/issues/590), [#685](https://github.com/Shifter-Swent/shifter/issues/685), [#686](https://github.com/Shifter-Swent/shifter/issues/686)): a signed build installed from internal testing ([#683](https://github.com/Shifter-Swent/shifter/issues/683), [#687](https://github.com/Shifter-Swent/shifter/issues/687)), with what Google requires of an app with accounts (deleting an account: [#688](https://github.com/Shifter-Swent/shifter/issues/688) to [#691](https://github.com/Shifter-Swent/shifter/issues/691)) and of an app where users talk to each other (report and block: [#692](https://github.com/Shifter-Swent/shifter/issues/692) to [#694](https://github.com/Shifter-Swent/shifter/issues/694); the terms accepted: [#682](https://github.com/Shifter-Swent/shifter/issues/682), [#684](https://github.com/Shifter-Swent/shifter/issues/684)). Publishing on the closed track and the store page wait for the association's D-U-N-S number ([#777](https://github.com/Shifter-Swent/shifter/issues/777)).
- **M2 feedback**: the points the coaches named, fixed at once: Sonar's complexity limit ([#741](https://github.com/Shifter-Swent/shifter/issues/741), [#742](https://github.com/Shifter-Swent/shifter/issues/742), [#743](https://github.com/Shifter-Swent/shifter/issues/743)) and the quality gate ([#744](https://github.com/Shifter-Swent/shifter/issues/744)), live requests and statuses ([#738](https://github.com/Shifter-Swent/shifter/issues/738), [#739](https://github.com/Shifter-Swent/shifter/issues/739)), forms ([#746](https://github.com/Shifter-Swent/shifter/issues/746), [#747](https://github.com/Shifter-Swent/shifter/issues/747)), the first screens ([#748](https://github.com/Shifter-Swent/shifter/issues/748), [#749](https://github.com/Shifter-Swent/shifter/issues/749)), the location ([#740](https://github.com/Shifter-Swent/shifter/issues/740), [#750](https://github.com/Shifter-Swent/shifter/issues/750)), the chat ([#736](https://github.com/Shifter-Swent/shifter/issues/736), [#737](https://github.com/Shifter-Swent/shifter/issues/737)), the automatic check-in ([#482](https://github.com/Shifter-Swent/shifter/issues/482)) and the user tests ([#752](https://github.com/Shifter-Swent/shifter/issues/752)).

## How to read it

- One lane per person, grouped by team: each team works mostly on one subject, so everyone knows whom to ask for a review.
- Columns go from what to start first (left) to what comes last (right).
- A **solid arrow** links two issues of the same person, done in order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a teammate. It runs in the gaps between the boxes: [#682](https://github.com/Shifter-Swent/shifter/issues/682) to [#684](https://github.com/Shifter-Swent/shifter/issues/684) and [#691](https://github.com/Shifter-Swent/shifter/issues/691), [#688](https://github.com/Shifter-Swent/shifter/issues/688) to [#691](https://github.com/Shifter-Swent/shifter/issues/691), [#683](https://github.com/Shifter-Swent/shifter/issues/683) to [#687](https://github.com/Shifter-Swent/shifter/issues/687).
- A **blue pill** ([#594](https://github.com/Shifter-Swent/shifter/issues/594), [PR #774](https://github.com/Shifter-Swent/shifter/pull/774)) means the task needs that pull request, already in review, merged first.
- An **amber "Day 1" pill** marks what to start on the first day: the targetSdk ([#683](https://github.com/Shifter-Swent/shifter/issues/683)), the legal texts ([#682](https://github.com/Shifter-Swent/shifter/issues/682)) and the association ([#777](https://github.com/Shifter-Swent/shifter/issues/777)), which the release and the terms wait for.
- A **dashed border** marks an issue carried from sprint 7.
- Box colors and priority pills are the ones of sprint 7: **grey** Sprint Backlog, **green** In Development or In Review, **purple** Done in 8; **P0 red**, **P1 orange**, **P2 grey**. Completed issues stay in purple, with their incoming and outgoing arrows removed.

Status snapshot from the Scrum board on **26 November 2026**, before the sprint starts:

| Status | Issues |
|---|---|
| Sprint Backlog | the 42 tasks of the diagram |

## Merge first

- **Day one:** [#682](https://github.com/Shifter-Swent/shifter/issues/682) (the privacy policy and the terms, Mehdi) gives the URLs that [#684](https://github.com/Shifter-Swent/shifter/issues/684) and [#691](https://github.com/Shifter-Swent/shifter/issues/691) need; [#683](https://github.com/Shifter-Swent/shifter/issues/683) (targetSdk 35, Yuael) touches many screens, so it goes first, in one short PR, before the release [#687](https://github.com/Shifter-Swent/shifter/issues/687); the association ([#777](https://github.com/Shifter-Swent/shifter/issues/777), Mehdi) starts at once, because the D-U-N-S number takes days.
- **[#692](https://github.com/Shifter-Swent/shifter/issues/692)** before [#693](https://github.com/Shifter-Swent/shifter/issues/693) and [#694](https://github.com/Shifter-Swent/shifter/issues/694) (Liam): the repositories of the reports and the blocks.
- **[#688](https://github.com/Shifter-Swent/shifter/issues/688)** before [#689](https://github.com/Shifter-Swent/shifter/issues/689) and [#690](https://github.com/Shifter-Swent/shifter/issues/690) (Sefa), and before the deletion request page [#691](https://github.com/Shifter-Swent/shifter/issues/691) (Thibaud), which says what is deleted.
- **[#594](https://github.com/Shifter-Swent/shifter/issues/594)** (in review) before [#595](https://github.com/Shifter-Swent/shifter/issues/595) (Thibaud), [#599](https://github.com/Shifter-Swent/shifter/issues/599) (Sefa) and [#603](https://github.com/Shifter-Swent/shifter/issues/603) (Mattia), which add a few lines to the same transaction; **[PR #774](https://github.com/Shifter-Swent/shifter/pull/774)** before the last PR of [#612](https://github.com/Shifter-Swent/shifter/issues/612).
- **[#742](https://github.com/Shifter-Swent/shifter/issues/742)** before [#746](https://github.com/Shifter-Swent/shifter/issues/746) and [#747](https://github.com/Shifter-Swent/shifter/issues/747) (Thibaud): splitting `validate` first makes the two form changes simpler. **[#738](https://github.com/Shifter-Swent/shifter/issues/738)** before [#743](https://github.com/Shifter-Swent/shifter/issues/743), in the same file.
- **[#687](https://github.com/Shifter-Swent/shifter/issues/687)** uploads to internal testing once [#777](https://github.com/Shifter-Swent/shifter/issues/777) gives the Play Console account; until then, the workflow builds the signed bundle.
- **Files several people touch:** `SettingsScreen` ([#684](https://github.com/Shifter-Swent/shifter/issues/684), [#690](https://github.com/Shifter-Swent/shifter/issues/690), [#693](https://github.com/Shifter-Swent/shifter/issues/693)), `TeamChatViewModel` ([#693](https://github.com/Shifter-Swent/shifter/issues/693), [#736](https://github.com/Shifter-Swent/shifter/issues/736), [#733](https://github.com/Shifter-Swent/shifter/issues/733)), `MembershipRequestRepository` ([#738](https://github.com/Shifter-Swent/shifter/issues/738), [#739](https://github.com/Shifter-Swent/shifter/issues/739), [#689](https://github.com/Shifter-Swent/shifter/issues/689)) and `OrganizerOverviewScreen` ([#615](https://github.com/Shifter-Swent/shifter/issues/615), [#612](https://github.com/Shifter-Swent/shifter/issues/612)). Whoever merges last rebases.

## Who does what

| Person | Team | Issues | Hours |
|---|---|---|---|
| Liam | Chat and moderation | [#692](https://github.com/Shifter-Swent/shifter/issues/692), [#693](https://github.com/Shifter-Swent/shifter/issues/693), [#694](https://github.com/Shifter-Swent/shifter/issues/694), [#736](https://github.com/Shifter-Swent/shifter/issues/736), part of [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 11 |
| Mattia | Chat and moderation; shifts | [#601](https://github.com/Shifter-Swent/shifter/issues/601), [#602](https://github.com/Shifter-Swent/shifter/issues/602), [#603](https://github.com/Shifter-Swent/shifter/issues/603), [#703](https://github.com/Shifter-Swent/shifter/issues/703), [#704](https://github.com/Shifter-Swent/shifter/issues/704), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#733](https://github.com/Shifter-Swent/shifter/issues/733) | 12.25 |
| Luigi | Account | [#615](https://github.com/Shifter-Swent/shifter/issues/615), [#684](https://github.com/Shifter-Swent/shifter/issues/684), [#749](https://github.com/Shifter-Swent/shifter/issues/749), [#748](https://github.com/Shifter-Swent/shifter/issues/748) | 12 |
| Sefa | Account | [#688](https://github.com/Shifter-Swent/shifter/issues/688), [#689](https://github.com/Shifter-Swent/shifter/issues/689), [#690](https://github.com/Shifter-Swent/shifter/issues/690), [#599](https://github.com/Shifter-Swent/shifter/issues/599) | 12 |
| Thibaud (PO) | Membership and forms | [#595](https://github.com/Shifter-Swent/shifter/issues/595), [#738](https://github.com/Shifter-Swent/shifter/issues/738), [#743](https://github.com/Shifter-Swent/shifter/issues/743), [#739](https://github.com/Shifter-Swent/shifter/issues/739), [#742](https://github.com/Shifter-Swent/shifter/issues/742), [#746](https://github.com/Shifter-Swent/shifter/issues/746), [#747](https://github.com/Shifter-Swent/shifter/issues/747), [#691](https://github.com/Shifter-Swent/shifter/issues/691) | 12 |
| Yuael | Release, platform and quality | [#683](https://github.com/Shifter-Swent/shifter/issues/683), [#761](https://github.com/Shifter-Swent/shifter/issues/761), [#744](https://github.com/Shifter-Swent/shifter/issues/744), [#741](https://github.com/Shifter-Swent/shifter/issues/741), [#737](https://github.com/Shifter-Swent/shifter/issues/737), [#740](https://github.com/Shifter-Swent/shifter/issues/740), [#750](https://github.com/Shifter-Swent/shifter/issues/750), part of [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 11.5 |
| Mehdi (SM) | Release, platform and quality | [#682](https://github.com/Shifter-Swent/shifter/issues/682), [#612](https://github.com/Shifter-Swent/shifter/issues/612), [#687](https://github.com/Shifter-Swent/shifter/issues/687), [#482](https://github.com/Shifter-Swent/shifter/issues/482), [#777](https://github.com/Shifter-Swent/shifter/issues/777), [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 12 |

82.75 h in all, for 7 people × 12 h. The hours count the work on each issue, code or not; reviews come on top.

## Updating the diagram

The PNG embeds its Excalidraw scene, like the sprint 7 one.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-8-dependencies.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-8-dependencies.png` with it, then commit and push.

# Sprint 7

> **Live view:** [Shifter · Sprint 7](https://lvuilleum.github.io/shifter-sprint7/) shows these dependencies, each person's queue (what to do first, what waits for a merge) and the Figma screens of every task. It reads the [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) each time it opens: when an issue moves to *Done in 7*, the tasks waiting for it become *Prête* (ready).
>
> The first time, click **Connecter le board** and paste a [GitHub token (classic)](https://github.com/settings/tokens/new?scopes=read:project&description=Shifter%20Sprint%207) with only the `read:project` scope. It stays in your browser.


Who waits for whom in sprint 7, issue by issue.

![Sprint 7 dependencies](images/sprint-7-dependencies.png)

## Sprint goal

**"Organizers set their shifts, Shifter proposes the schedule, and everyone hears about it."**

- **Shifts** ([#585](https://github.com/Shifter-Swent/shifter/issues/585), [#502](https://github.com/Shifter-Swent/shifter/issues/502)): the organizer opens 2 h slots in a week grid of the whole event, and volunteers tick theirs in the same grid when they apply.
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

## Merge first

- **Day one:** the three contracts [#592](https://github.com/Shifter-Swent/shifter/issues/592) (shifts, Thibaud), [#604](https://github.com/Shifter-Swent/shifter/issues/604) (schedule, Yuael) and [#613](https://github.com/Shifter-Swent/shifter/issues/613) (notifications, Luigi), reviewed within 2 h by the ones who depend on them; and the Play Console account [#609](https://github.com/Shifter-Swent/shifter/issues/609) (Mehdi).
- **[#594](https://github.com/Shifter-Swent/shifter/issues/594) before [#595](https://github.com/Shifter-Swent/shifter/issues/595), [#599](https://github.com/Shifter-Swent/shifter/issues/599) and [#603](https://github.com/Shifter-Swent/shifter/issues/603):** four tasks change `MembershipRequestRepositoryFirestore`. Thibaud's [#594](https://github.com/Shifter-Swent/shifter/issues/594) goes first; the others add a few lines and rebase on it.
- **[#598](https://github.com/Shifter-Swent/shifter/issues/598)** early: Sefa's week grid is the first piece of the Shifts screen [#597](https://github.com/Shifter-Swent/shifter/issues/597) and of the volunteer side [#600](https://github.com/Shifter-Swent/shifter/issues/600), [#601](https://github.com/Shifter-Swent/shifter/issues/601).
- **[#593](https://github.com/Shifter-Swent/shifter/issues/593)** before the Shifts screen [#597](https://github.com/Shifter-Swent/shifter/issues/597) plugs into Firestore; **[#594](https://github.com/Shifter-Swent/shifter/issues/594)** before Change my shifts [#601](https://github.com/Shifter-Swent/shifter/issues/601), and before [#600](https://github.com/Shifter-Swent/shifter/issues/600) really records the shifts.
- **[#607](https://github.com/Shifter-Swent/shifter/issues/607)** before the proposal screen [#610](https://github.com/Shifter-Swent/shifter/issues/610) plugs into the data.
- **[#616](https://github.com/Shifter-Swent/shifter/issues/616) and [#614](https://github.com/Shifter-Swent/shifter/issues/614):** notifications reach the phone once the inbox and the engine are both merged; [#612](https://github.com/Shifter-Swent/shifter/issues/612) then opens the right screen on tap.
- **`OrganizerOverviewScreen.kt`** is changed by [#597](https://github.com/Shifter-Swent/shifter/issues/597) (Shifts button), [#610](https://github.com/Shifter-Swent/shifter/issues/610) (Generate schedule button, and moving `AssignDialog` out of it) and [#615](https://github.com/Shifter-Swent/shifter/issues/615) (missions by day, team menu): Mehdi and Luigi agree on who moves `AssignDialog` first.

Outside the sprint: the rest of Google Play (signed build, release workflow, Google sign-in and the map in the Play build, store page) is planned for sprint 8 and needs [#609](https://github.com/Shifter-Swent/shifter/issues/609); its issues will be created at the sprint 8 planning.

The plan assumes sprint 6 is finished. If it is not, take out story 9 first ([#619](https://github.com/Shifter-Swent/shifter/issues/619), [#620](https://github.com/Shifter-Swent/shifter/issues/620)), then story 8 ([#595](https://github.com/Shifter-Swent/shifter/issues/595), [#608](https://github.com/Shifter-Swent/shifter/issues/608)), then story 7 ([#599](https://github.com/Shifter-Swent/shifter/issues/599), [#611](https://github.com/Shifter-Swent/shifter/issues/611)).

## Who does what

| Person | Piece | Issues | Hours |
|---|---|---|---|
| Thibaud | Shift data and rules (critical path), new application notification | [#592](https://github.com/Shifter-Swent/shifter/issues/592), [#593](https://github.com/Shifter-Swent/shifter/issues/593), [#594](https://github.com/Shifter-Swent/shifter/issues/594), [#595](https://github.com/Shifter-Swent/shifter/issues/595) | 10 |
| Sefa | Week grid of shifts (shared with volunteers), Shifts screen, team change notification | [#598](https://github.com/Shifter-Swent/shifter/issues/598), [#596](https://github.com/Shifter-Swent/shifter/issues/596), [#597](https://github.com/Shifter-Swent/shifter/issues/597), [#599](https://github.com/Shifter-Swent/shifter/issues/599) | 9.5 |
| Mattia | Shifts on the volunteer side, in the week grid; application decided notification | [#600](https://github.com/Shifter-Swent/shifter/issues/600), [#601](https://github.com/Shifter-Swent/shifter/issues/601), [#602](https://github.com/Shifter-Swent/shifter/issues/602), [#603](https://github.com/Shifter-Swent/shifter/issues/603) | 10 |
| Yuael | Schedule contract and algorithm, one-batch assignment, open spots notification | [#604](https://github.com/Shifter-Swent/shifter/issues/604), [#605](https://github.com/Shifter-Swent/shifter/issues/605), [#606](https://github.com/Shifter-Swent/shifter/issues/606), [#607](https://github.com/Shifter-Swent/shifter/issues/607), [#608](https://github.com/Shifter-Swent/shifter/issues/608) | 11.5 |
| Mehdi | Play Console, proposed schedule screen, missed check-in notification, notification taps | [#609](https://github.com/Shifter-Swent/shifter/issues/609), [#610](https://github.com/Shifter-Swent/shifter/issues/610), [#611](https://github.com/Shifter-Swent/shifter/issues/611), [#612](https://github.com/Shifter-Swent/shifter/issues/612) | 12 |
| Luigi (PO) | Notification contract and engine, Overview missions by day | [#613](https://github.com/Shifter-Swent/shifter/issues/613), [#614](https://github.com/Shifter-Swent/shifter/issues/614), [#615](https://github.com/Shifter-Swent/shifter/issues/615) | 10.5 |
| Liam (SM) | Notification inbox, mission and announcement notifications, notification settings | [#616](https://github.com/Shifter-Swent/shifter/issues/616), [#617](https://github.com/Shifter-Swent/shifter/issues/617), [#618](https://github.com/Shifter-Swent/shifter/issues/618), [#619](https://github.com/Shifter-Swent/shifter/issues/619), [#620](https://github.com/Shifter-Swent/shifter/issues/620) | 11.5 |

75 h in all (the week grid saved about 4 h on the shift tasks), against about 82 h finished in sprint 6 and the course's 11 h of implementation per person and week after M2.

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

Status snapshot from the Scrum board on **19 November 2026**:

| Status | Issues |
|---|---|
| Sprint Backlog | #506, #577 |
| In Development | #556 ([PR #632](https://github.com/Shifter-Swent/shifter/pull/632)) |
| In Review | #399 ([PR #626](https://github.com/Shifter-Swent/shifter/pull/626)) |
| Done in 6 | #160, #276, #320, #398, #442, #504, #507, #508, #509, #510, #511, #512, #513, #514, #515, #516, #517, #518, #519, #520, #521, #525, #526, #527, #528, #529, #530, #531, #532, #534, #539, #543 |

No dependency is left open: every issue the remaining ones waited for is merged.

Moved to Sprint 7: [#408](https://github.com/Shifter-Swent/shifter/issues/408) (event location, [PR #483](https://github.com/Shifter-Swent/shifter/pull/483) still in review).
Added during the sprint: [#556](https://github.com/Shifter-Swent/shifter/issues/556) (swipe between days in the Planning, after #525) and
[#577](https://github.com/Shifter-Swent/shifter/issues/577) (restyle the Discussions screens to match the Figma).

## Who does what

| Person | Piece | Issues |
|---|---|---|
| Thibaud | Share the event from a new tab; delete teams | [#504](https://github.com/Shifter-Swent/shifter/issues/504), [#398](https://github.com/Shifter-Swent/shifter/issues/398), [#399](https://github.com/Shifter-Swent/shifter/issues/399), [#506](https://github.com/Shifter-Swent/shifter/issues/506) |
| Mehdi | Make and read QR codes | [#507](https://github.com/Shifter-Swent/shifter/issues/507), [#508](https://github.com/Shifter-Swent/shifter/issues/508), [#509](https://github.com/Shifter-Swent/shifter/issues/509), [#521](https://github.com/Shifter-Swent/shifter/issues/521) |
| Liam | Join an event by scanning; audit security rules | [#510](https://github.com/Shifter-Swent/shifter/issues/510), [#511](https://github.com/Shifter-Swent/shifter/issues/511), [#512](https://github.com/Shifter-Swent/shifter/issues/512), [#513](https://github.com/Shifter-Swent/shifter/issues/513), [#160](https://github.com/Shifter-Swent/shifter/issues/160) |
| Yuael | Design the now card; share date formats and refresh | [#514](https://github.com/Shifter-Swent/shifter/issues/514), [#515](https://github.com/Shifter-Swent/shifter/issues/515), [#516](https://github.com/Shifter-Swent/shifter/issues/516), [#320](https://github.com/Shifter-Swent/shifter/issues/320), [#526](https://github.com/Shifter-Swent/shifter/issues/526), [#543](https://github.com/Shifter-Swent/shifter/issues/543) |
| Mattia | Bring the now card to life; raise the coverage gate; restyle Discussions | [#518](https://github.com/Shifter-Swent/shifter/issues/518), [#517](https://github.com/Shifter-Swent/shifter/issues/517), [#519](https://github.com/Shifter-Swent/shifter/issues/519), [#520](https://github.com/Shifter-Swent/shifter/issues/520), [#539](https://github.com/Shifter-Swent/shifter/issues/539), [#577](https://github.com/Shifter-Swent/shifter/issues/577) |
| Luigi | A smaller check-in zone, missions by day and swipe between them; fix the map's GPS | [#534](https://github.com/Shifter-Swent/shifter/issues/534), [#525](https://github.com/Shifter-Swent/shifter/issues/525), [#276](https://github.com/Shifter-Swent/shifter/issues/276), [#532](https://github.com/Shifter-Swent/shifter/issues/532), [#527](https://github.com/Shifter-Swent/shifter/issues/527), [#442](https://github.com/Shifter-Swent/shifter/issues/442), [#556](https://github.com/Shifter-Swent/shifter/issues/556) |
| Sefa | Give managers their now card; pick the event location | [#528](https://github.com/Shifter-Swent/shifter/issues/528), [#529](https://github.com/Shifter-Swent/shifter/issues/529), [#530](https://github.com/Shifter-Swent/shifter/issues/530), [#531](https://github.com/Shifter-Swent/shifter/issues/531), [#408](https://github.com/Shifter-Swent/shifter/issues/408) |

## Updating the diagram

The PNG embeds its Excalidraw scene, as the [[Architecture]] diagram does.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-6-dependencies-p2.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their
   incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-6-dependencies-p2.png` with it, then commit and push.

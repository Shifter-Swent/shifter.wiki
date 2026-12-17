<!-- Co-authored-by: OpenAI Codex <noreply@openai.com> -->
<!-- Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> -->

Who waits for whom, sprint by sprint, issue by issue. The issues and their fields are on the
[Scrum board](https://github.com/orgs/Shifter-Swent/projects/2).

- [Sprint 10](#sprint-10)
- [Sprint 9](#sprint-9)
- [Sprint 8](#sprint-8)
- [Sprint 7](#sprint-7)
- [Sprint 6](#sprint-6)

# Sprint 10

Who waits for whom in sprint 10. The diagram only shows the issues that wait for another one, or that another one waits for. The other tasks of the sprint, Luigi's included, can start any time and are listed under [Who does what](#who-does-what).

![Sprint 10 dependencies](images/sprint-10-dependencies.png)

## Sprint goal

**"Every screen loads, fails and confirms the same way, and the essentials work offline."**

- **The latest feedback first (P0)**: what the testers and the coaches raised this week, one issue per person: saving feedback when assigning offline ([#1077](https://github.com/Shifter-Swent/shifter/issues/1077)), a Save button for a team ([#1078](https://github.com/Shifter-Swent/shifter/issues/1078)), the place's text ([#1079](https://github.com/Shifter-Swent/shifter/issues/1079)), the event dates picked like a mission's ([#1080](https://github.com/Shifter-Swent/shifter/issues/1080)), the theme in Settings ([#1081](https://github.com/Shifter-Swent/shifter/issues/1081)), centered tabs ([#1082](https://github.com/Shifter-Swent/shifter/issues/1082)) and applying without a team ([#1083](https://github.com/Shifter-Swent/shifter/issues/1083)).
- **One app** ([#1045](https://github.com/Shifter-Swent/shifter/issues/1045)): one loading indicator, one error message, form errors in their field, failed actions in a Snackbar, messages from the resources ([#352](https://github.com/Shifter-Swent/shifter/issues/352), [#353](https://github.com/Shifter-Swent/shifter/issues/353), [#354](https://github.com/Shifter-Swent/shifter/issues/354), [#355](https://github.com/Shifter-Swent/shifter/issues/355), [#910](https://github.com/Shifter-Swent/shifter/issues/910), [#418](https://github.com/Shifter-Swent/shifter/issues/418), [#907](https://github.com/Shifter-Swent/shifter/issues/907)): the coaches' main feedback in [#839](https://github.com/Shifter-Swent/shifter/issues/839).
- **Offline** ([#35](https://github.com/Shifter-Swent/shifter/issues/35), [#1046](https://github.com/Shifter-Swent/shifter/issues/1046)): the essentials open offline and say when they were last synced ([#1055](https://github.com/Shifter-Swent/shifter/issues/1055), [#1056](https://github.com/Shifter-Swent/shifter/issues/1056)); a change kept offline shows where it stands, even when it is refused later ([#181](https://github.com/Shifter-Swent/shifter/issues/181), done, [#823](https://github.com/Shifter-Swent/shifter/issues/823), [#1058](https://github.com/Shifter-Swent/shifter/issues/1058)).
- **Google Play is postponed**: the release, App Check, the association, the closed test and the cleanup of deleted accounts ([#777](https://github.com/Shifter-Swent/shifter/issues/777), [#687](https://github.com/Shifter-Swent/shifter/issues/687), [#761](https://github.com/Shifter-Swent/shifter/issues/761), [#1057](https://github.com/Shifter-Swent/shifter/issues/1057), [#817](https://github.com/Shifter-Swent/shifter/issues/817), [#999](https://github.com/Shifter-Swent/shifter/issues/999)) are back in the Product Backlog, with their stories [#590](https://github.com/Shifter-Swent/shifter/issues/590) and [#685](https://github.com/Shifter-Swent/shifter/issues/685): the team will not do them this sprint.
- **Trust and setup**: the event's setup in one guided flow ([#1047](https://github.com/Shifter-Swent/shifter/issues/1047)), data only the event's people can read ([#1048](https://github.com/Shifter-Swent/shifter/issues/1048)), screens that stay up to date ([#1049](https://github.com/Shifter-Swent/shifter/issues/1049)), the event day ([#793](https://github.com/Shifter-Swent/shifter/issues/793)), the forms ([#288](https://github.com/Shifter-Swent/shifter/issues/288)), the shifts ([#502](https://github.com/Shifter-Swent/shifter/issues/502)) and the applications ([#285](https://github.com/Shifter-Swent/shifter/issues/285)).

Each of these user stories has its tasks as sub-issues on the board. [#792](https://github.com/Shifter-Swent/shifter/issues/792) has none left: its three criteria are in `main`.

## How to read it

- One lane per person, grouped by subject. Only the issues with a dependency are drawn, so Luigi, whose tasks wait for nobody, has no lane.
- Columns go from what to start first (left) to what comes last (right).
- A **solid arrow** links two issues of the same person, done in order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a teammate. [#352](https://github.com/Shifter-Swent/shifter/issues/352) to [#353](https://github.com/Shifter-Swent/shifter/issues/353) runs down the left margin.
- An **amber "Day 1" pill** marks what to start on the first day, because a teammate waits for it: [#352](https://github.com/Shifter-Swent/shifter/issues/352), [#415](https://github.com/Shifter-Swent/shifter/issues/415), [#914](https://github.com/Shifter-Swent/shifter/issues/914) and [#1044](https://github.com/Shifter-Swent/shifter/issues/1044).
- A **dashed border** marks an issue carried from sprint 9.
- Box colours and priority pills are the ones of sprint 9: **grey** Sprint Backlog, **green** In Development or In Review, **purple** Done in 10; **P0 red**, **P1 orange**, **P2 grey**. Completed issues stay in purple, with their incoming and outgoing arrows removed.
- The same dependencies are set on GitHub as *Blocked by* relations, so each issue shows what it waits for.

Status snapshot from the Scrum board on **11 December 2026**:

| Status | Issues |
|---|---|
| Sprint Backlog, Sprint 10 | 54 tasks, all assigned except the umbrella [#873](https://github.com/Shifter-Swent/shifter/issues/873) (several already In Development or In Review) |
| Estimated | 126 h of work left, 13 to 22 h per person |
| Done since the plan | [#181](https://github.com/Shifter-Swent/shifter/issues/181) ([PR #1005](https://github.com/Shifter-Swent/shifter/pull/1005), merged on 11 December), so [#1058](https://github.com/Shifter-Swent/shifter/issues/1058) waits for nobody any more |

The umbrellas count only for what is left of them: [#577](https://github.com/Shifter-Swent/shifter/issues/577) for 2 h besides [#715](https://github.com/Shifter-Swent/shifter/issues/715) and [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#170](https://github.com/Shifter-Swent/shifter/issues/170) and [#873](https://github.com/Shifter-Swent/shifter/issues/873) through their sub-issues.

## Merge first

- **Day one:** [#352](https://github.com/Shifter-Swent/shifter/issues/352) (Liam) adds the "Loading and errors" section of `AGENTS.md` that [#353](https://github.com/Shifter-Swent/shifter/issues/353) (Mehdi), [#354](https://github.com/Shifter-Swent/shifter/issues/354) (Mattia) and [#355](https://github.com/Shifter-Swent/shifter/issues/355) (Liam) extend, three people on purpose, as [#1045](https://github.com/Shifter-Swent/shifter/issues/1045) asks. [#415](https://github.com/Shifter-Swent/shifter/issues/415) (Mattia) and [#1044](https://github.com/Shifter-Swent/shifter/issues/1044) (Thibaud) settle the creation flow before its checklist ([#930](https://github.com/Shifter-Swent/shifter/issues/930)); [#914](https://github.com/Shifter-Swent/shifter/issues/914) (Mattia) adds the pager that [#916](https://github.com/Shifter-Swent/shifter/issues/916) (Thibaud) hands the drag to.
- **[#1055](https://github.com/Shifter-Swent/shifter/issues/1055)** before [#1056](https://github.com/Shifter-Swent/shifter/issues/1056) (Mehdi), whose end-to-end test checks the "Last synced" label; **[#746](https://github.com/Shifter-Swent/shifter/issues/746)** before [#747](https://github.com/Shifter-Swent/shifter/issues/747) (Yuael), the same forms.
- **Files several people touch:** `firestore.rules`, its tests and `docs/firestore-schema.md` ([#337](https://github.com/Shifter-Swent/shifter/issues/337) by Yuael, [#987](https://github.com/Shifter-Swent/shifter/issues/987), [#364](https://github.com/Shifter-Swent/shifter/issues/364) and [#1022](https://github.com/Shifter-Swent/shifter/issues/1022) by Sefa); the forms' ViewModels ([#746](https://github.com/Shifter-Swent/shifter/issues/746), [#747](https://github.com/Shifter-Swent/shifter/issues/747) by Yuael, [#986](https://github.com/Shifter-Swent/shifter/issues/986), [#1029](https://github.com/Shifter-Swent/shifter/issues/1029), [#497](https://github.com/Shifter-Swent/shifter/issues/497) by Sefa, [#354](https://github.com/Shifter-Swent/shifter/issues/354) by Mattia); the team form ([#1044](https://github.com/Shifter-Swent/shifter/issues/1044), [#415](https://github.com/Shifter-Swent/shifter/issues/415)); the card of My Events ([#271](https://github.com/Shifter-Swent/shifter/issues/271) and [#796](https://github.com/Shifter-Swent/shifter/issues/796), both Thibaud's on purpose). Whoever merges last rebases.

## Who does what

| Person | Subject | Issues | Hours |
|---|---|---|---|
| Liam | PO · Loading and errors, consistent screens | [#352](https://github.com/Shifter-Swent/shifter/issues/352), [#355](https://github.com/Shifter-Swent/shifter/issues/355), [#910](https://github.com/Shifter-Swent/shifter/issues/910), [#785](https://github.com/Shifter-Swent/shifter/issues/785), [#1079](https://github.com/Shifter-Swent/shifter/issues/1079), [#1082](https://github.com/Shifter-Swent/shifter/issues/1082), [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 13.25 |
| Mattia | Guided creation, chat, swipes | [#415](https://github.com/Shifter-Swent/shifter/issues/415), [#914](https://github.com/Shifter-Swent/shifter/issues/914), [#354](https://github.com/Shifter-Swent/shifter/issues/354), [#577](https://github.com/Shifter-Swent/shifter/issues/577), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716) | 18 |
| Thibaud | Event deletion, setup checklist, team form | [#802](https://github.com/Shifter-Swent/shifter/issues/802), [#1037](https://github.com/Shifter-Swent/shifter/issues/1037), [#1044](https://github.com/Shifter-Swent/shifter/issues/1044), [#930](https://github.com/Shifter-Swent/shifter/issues/930), [#916](https://github.com/Shifter-Swent/shifter/issues/916), [#1078](https://github.com/Shifter-Swent/shifter/issues/1078), [#1074](https://github.com/Shifter-Swent/shifter/issues/1074), [#170](https://github.com/Shifter-Swent/shifter/issues/170) | 21.83 |
| Mehdi | Offline essentials, refused writes | [#1077](https://github.com/Shifter-Swent/shifter/issues/1077), [#1055](https://github.com/Shifter-Swent/shifter/issues/1055), [#1056](https://github.com/Shifter-Swent/shifter/issues/1056), [#1058](https://github.com/Shifter-Swent/shifter/issues/1058), [#353](https://github.com/Shifter-Swent/shifter/issues/353), [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 16.5 |
| Yuael | SM · Forms, offline, shared waits | [#1080](https://github.com/Shifter-Swent/shifter/issues/1080), [#746](https://github.com/Shifter-Swent/shifter/issues/746), [#747](https://github.com/Shifter-Swent/shifter/issues/747), [#823](https://github.com/Shifter-Swent/shifter/issues/823), [#337](https://github.com/Shifter-Swent/shifter/issues/337), [#796](https://github.com/Shifter-Swent/shifter/issues/796), [#271](https://github.com/Shifter-Swent/shifter/issues/271), [#1050](https://github.com/Shifter-Swent/shifter/issues/1050), [#992](https://github.com/Shifter-Swent/shifter/issues/992), [#418](https://github.com/Shifter-Swent/shifter/issues/418), [#752](https://github.com/Shifter-Swent/shifter/issues/752) | 21 |
| Sefa | Privacy rules, forms, theme | [#1081](https://github.com/Shifter-Swent/shifter/issues/1081), [#987](https://github.com/Shifter-Swent/shifter/issues/987), [#364](https://github.com/Shifter-Swent/shifter/issues/364), [#1022](https://github.com/Shifter-Swent/shifter/issues/1022), [#986](https://github.com/Shifter-Swent/shifter/issues/986), [#1029](https://github.com/Shifter-Swent/shifter/issues/1029), [#497](https://github.com/Shifter-Swent/shifter/issues/497), [#937](https://github.com/Shifter-Swent/shifter/issues/937), [#631](https://github.com/Shifter-Swent/shifter/issues/631) | 18.5 |
| Luigi | The event day, applications | [#1083](https://github.com/Shifter-Swent/shifter/issues/1083), [#625](https://github.com/Shifter-Swent/shifter/issues/625), [#554](https://github.com/Shifter-Swent/shifter/issues/554), [#630](https://github.com/Shifter-Swent/shifter/issues/630), [#984](https://github.com/Shifter-Swent/shifter/issues/984), [#887](https://github.com/Shifter-Swent/shifter/issues/887), [#581](https://github.com/Shifter-Swent/shifter/issues/581), [#945](https://github.com/Shifter-Swent/shifter/issues/945) | 17 |

126 h in all, from 13.25 to 21.83 h each, against about 10 h each in sprint 9. The seven issues of the latest tester and coach feedback ([#1077](https://github.com/Shifter-Swent/shifter/issues/1077), [#1078](https://github.com/Shifter-Swent/shifter/issues/1078), [#1079](https://github.com/Shifter-Swent/shifter/issues/1079), [#1080](https://github.com/Shifter-Swent/shifter/issues/1080), [#1081](https://github.com/Shifter-Swent/shifter/issues/1081), [#1082](https://github.com/Shifter-Swent/shifter/issues/1082), [#1083](https://github.com/Shifter-Swent/shifter/issues/1083)) are **P0**, one per person, and every other task of the sprint went down one priority (P0 to P1, P1 to P2). Thibaud (21.83 h) and Yuael (21 h) carry the most, Liam (13.25 h) the least: Liam takes over from them first if they fall behind. What slips first is the P2 work that answers no M3 criterion: the swipes ([#914](https://github.com/Shifter-Swent/shifter/issues/914), [#916](https://github.com/Shifter-Swent/shifter/issues/916)), the checklist ([#930](https://github.com/Shifter-Swent/shifter/issues/930)), the chat's unread divider ([#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716)) and the map's contact ([#887](https://github.com/Shifter-Swent/shifter/issues/887)). [#752](https://github.com/Shifter-Swent/shifter/issues/752) (the user tests) is shared by Liam, Mehdi and Yuael. The hours count the work on each issue, code or not; reviews come on top.

## Updating the diagram

The PNG embeds its Excalidraw scene, like the sprint 9 one.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-10-dependencies.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-10-dependencies.png` with it, then commit and push.

# Sprint 9

> **Live view:** [Shifter · Sprint 9](https://sefaav.github.io/shifter-sprint9/) shows these dependencies and each person's queue (what to do first, what waits for a merge), and the ranked list of *Additional tasks* below. It is the sprint 8 page with sprint 9's data: it reads the [Scrum board](https://github.com/orgs/Shifter-Swent/projects/2) each time it opens, so when an issue moves to *Done in 9*, the tasks waiting for it become *Prête* (ready).
>
> The first time, click **Connecter le board** and paste a [GitHub token (classic)](https://github.com/settings/tokens/new?scopes=read:project&description=Shifter%20Sprint%209) with only the `read:project` scope. It stays in your browser. Without one, the page reads the public API and the snapshot a scheduled Action refreshes every three hours.

Who waits for whom in sprint 9, issue by issue.

![Sprint 9 dependencies](images/sprint-9-dependencies.png)

## Sprint goal

**"The app is reliable, consistent and documented enough for M3, and what Google Play requires is finished."**

- **Mandatory for M3**: offline writes that no longer hang, with a visible state ([#181](https://github.com/Shifter-Swent/shifter/issues/181)), the two end-to-end tests M3 asks for ([#926](https://github.com/Shifter-Swent/shifter/issues/926), [#927](https://github.com/Shifter-Swent/shifter/issues/927), which bring the suite to four and cover both epics), and the README with the architecture, the setup and the contribution guidelines ([#924](https://github.com/Shifter-Swent/shifter/issues/924)). The Sonar gate was cleared by [PR #853](https://github.com/Shifter-Swent/shifter/pull/853) ([#833](https://github.com/Shifter-Swent/shifter/issues/833), closed).
- **Finish what Google Play requires**: deleting an account from Settings ([#690](https://github.com/Shifter-Swent/shifter/issues/690)) and the administrative cleanup behind it ([#817](https://github.com/Shifter-Swent/shifter/issues/817)), both waiting on [#689](https://github.com/Shifter-Swent/shifter/issues/689) ([PR #932](https://github.com/Shifter-Swent/shifter/pull/932)); reporting and blocking from the chat ([#693](https://github.com/Shifter-Swent/shifter/issues/693), [#694](https://github.com/Shifter-Swent/shifter/issues/694)), after [#692](https://github.com/Shifter-Swent/shifter/issues/692).
- **The coaches' feedback of [#839](https://github.com/Shifter-Swent/shifter/issues/839)**: the team screens repeated since M2 ([#929](https://github.com/Shifter-Swent/shifter/issues/929), rows 10, 11 and 34), the event date pickers ([#904](https://github.com/Shifter-Swent/shifter/issues/904), row 1), the map that gets stuck ([#740](https://github.com/Shifter-Swent/shifter/issues/740), row 15), the members told their event was deleted ([#801](https://github.com/Shifter-Swent/shifter/issues/801), [#802](https://github.com/Shifter-Swent/shifter/issues/802)), the requests list ([#822](https://github.com/Shifter-Swent/shifter/issues/822)) and the export button that does nothing ([#506](https://github.com/Shifter-Swent/shifter/issues/506), row 14, named at both M1 and M2).
- **Carried from sprint 7 and 8**: the chat's unread counts and its restyle ([#705](https://github.com/Shifter-Swent/shifter/issues/705), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#577](https://github.com/Shifter-Swent/shifter/issues/577)), the first screens ([#749](https://github.com/Shifter-Swent/shifter/issues/749), [#748](https://github.com/Shifter-Swent/shifter/issues/748)), the check-in's own time ([#341](https://github.com/Shifter-Swent/shifter/issues/341)) and the event-day map ([#490](https://github.com/Shifter-Swent/shifter/issues/490)).

## How to read it

- One lane per person, grouped by team: each team works mostly on one subject, so everyone knows whom to ask for a review.
- Columns go from what to start first (left) to what comes last (right).
- A **solid arrow** links two issues of the same person, done in order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a teammate. It runs in the gap between the boxes: [#926](https://github.com/Shifter-Swent/shifter/issues/926) to [#927](https://github.com/Shifter-Swent/shifter/issues/927).
- A **blue pill** ([#690](https://github.com/Shifter-Swent/shifter/issues/690), [PR #932](https://github.com/Shifter-Swent/shifter/pull/932)) means the task needs that pull request, already in review, merged first: [#690](https://github.com/Shifter-Swent/shifter/issues/690) and [#817](https://github.com/Shifter-Swent/shifter/issues/817) wait for [PR #932](https://github.com/Shifter-Swent/shifter/pull/932), [#801](https://github.com/Shifter-Swent/shifter/issues/801) for [PR #912](https://github.com/Shifter-Swent/shifter/pull/912), and [#707](https://github.com/Shifter-Swent/shifter/issues/707) for [#703](https://github.com/Shifter-Swent/shifter/issues/703).
- An **amber "Day 1" pill** marks what to start on the first day: the shared shift rules ([#825](https://github.com/Shifter-Swent/shifter/issues/825)), the end-to-end driver ([#926](https://github.com/Shifter-Swent/shifter/issues/926)), the cover composable ([#918](https://github.com/Shifter-Swent/shifter/issues/918)), the mode confirmation ([#749](https://github.com/Shifter-Swent/shifter/issues/749)) and the channel preview ([#706](https://github.com/Shifter-Swent/shifter/issues/706)), which the others wait for.
- A **dashed border** marks an issue carried from sprint 8.
- Box colours and priority pills are the ones of sprint 8: **grey** Sprint Backlog, **green** In Development or In Review, **purple** Done in 9; **P0 red**, **P1 orange**, **P2 grey**. Completed issues stay in purple, with their incoming and outgoing arrows removed.

Status snapshot from the Scrum board on **4 December 2026**:

| Status | Issues |
|---|---|
| Sprint Backlog, Sprint 9 | the 33 assigned tasks of the diagram, and 40 with nobody |
| Estimated | 80.17 h assigned, 91.5 h unassigned |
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
| Mattia | PO · Chat, unread counts, requests | [#577](https://github.com/Shifter-Swent/shifter/issues/577), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#705](https://github.com/Shifter-Swent/shifter/issues/705), [#706](https://github.com/Shifter-Swent/shifter/issues/706), [#707](https://github.com/Shifter-Swent/shifter/issues/707), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733), [#822](https://github.com/Shifter-Swent/shifter/issues/822), [#825](https://github.com/Shifter-Swent/shifter/issues/825), [#901](https://github.com/Shifter-Swent/shifter/issues/901) | 19.08 |
| Luigi | First screens, documentation, teams | [#748](https://github.com/Shifter-Swent/shifter/issues/748), [#749](https://github.com/Shifter-Swent/shifter/issues/749), [#924](https://github.com/Shifter-Swent/shifter/issues/924), [#927](https://github.com/Shifter-Swent/shifter/issues/927), [#929](https://github.com/Shifter-Swent/shifter/issues/929) | 11 |
| Sefa | SM · Account deletion and privacy | [#690](https://github.com/Shifter-Swent/shifter/issues/690), [#817](https://github.com/Shifter-Swent/shifter/issues/817), [#902](https://github.com/Shifter-Swent/shifter/issues/902) | 10 |
| Thibaud | Event deletion and forms | [#801](https://github.com/Shifter-Swent/shifter/issues/801), [#802](https://github.com/Shifter-Swent/shifter/issues/802), [#904](https://github.com/Shifter-Swent/shifter/issues/904) | 10.08 |
| Yuael | Event day, the map, offline | [#341](https://github.com/Shifter-Swent/shifter/issues/341), [#490](https://github.com/Shifter-Swent/shifter/issues/490), [#740](https://github.com/Shifter-Swent/shifter/issues/740), [#860](https://github.com/Shifter-Swent/shifter/issues/860) | 10 |
| Mehdi | Offline mode and end-to-end tests | [#181](https://github.com/Shifter-Swent/shifter/issues/181), [#506](https://github.com/Shifter-Swent/shifter/issues/506), [#926](https://github.com/Shifter-Swent/shifter/issues/926) | 10 |

80.17 h in all, for 7 people × 10 h. Mattia carries 19.08 h, of which the Discussions restyle and its family ([#577](https://github.com/Shifter-Swent/shifter/issues/577), [#702](https://github.com/Shifter-Swent/shifter/issues/702), [#715](https://github.com/Shifter-Swent/shifter/issues/715), [#716](https://github.com/Shifter-Swent/shifter/issues/716), [#733](https://github.com/Shifter-Swent/shifter/issues/733)) answer no M3 criterion and no row of [#839](https://github.com/Shifter-Swent/shifter/issues/839): that is what slips if something must. The hours count the work on each issue, code or not; reviews come on top.

## Additional tasks — if time permits

40 tasks of the Sprint 9 backlog have nobody, 91.5 h in all — more than the sprint again. Nobody has capacity for them: the seven lanes above already hold 80.17 h against 70 h. They are ranked by what M3 is graded on, then the coaches' feedback of [#839](https://github.com/Shifter-Swent/shifter/issues/839), then how much each one unblocks. Take them from the top when something frees up; the same ranking is in the live view, under *S'il reste du temps*.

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

The PNG embeds its Excalidraw scene, like the sprint 8 one.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-9-dependencies.png` into https://excalidraw.com: the diagram opens, editable.
3. Apply the Scrum statuses and the legend above. Keep completed boxes in purple and remove their incoming and outgoing dependency arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-9-dependencies.png` with it, then commit and push.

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

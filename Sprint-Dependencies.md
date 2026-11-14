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
- Colors give the priority: red **P0**, yellow **P1**, dashed white for **P2**.

**Merge first:** [#518](https://github.com/Shifter-Swent/shifter/issues/518) (shared clock), then [#517](https://github.com/Shifter-Swent/shifter/issues/517) (volunteer now state), [#514](https://github.com/Shifter-Swent/shifter/issues/514) and [#515](https://github.com/Shifter-Swent/shifter/issues/515) (the card's shell
and time bar), [#507](https://github.com/Shifter-Swent/shifter/issues/507) and [#508](https://github.com/Shifter-Swent/shifter/issues/508) (the QR code image and the scanner). They unblock everyone else.

The clock and state are separate tasks and PRs: **#518 → #517 → #519 → #520**. The volunteer
card (#516) needs #517's state type; the manager card integration (#531) needs #518's clock,
alongside #529 and #530. Today's missions (#522), currently in the Product Backlog, also needs
both #517 and #518 and stays outside this sprint diagram.

[#539](https://github.com/Shifter-Swent/shifter/issues/539) raises the SonarCloud line coverage
gate from 90% to 95%. It is an independent Sprint 6 task in Mattia's lane, under Project foundations.

## Who does what

| Person | Piece | Issues |
|---|---|---|
| Thibaud | Share the event from a new tab | [#504](https://github.com/Shifter-Swent/shifter/issues/504), [#399](https://github.com/Shifter-Swent/shifter/issues/399), [#506](https://github.com/Shifter-Swent/shifter/issues/506) |
| Mehdi | Make and read QR codes | [#507](https://github.com/Shifter-Swent/shifter/issues/507), [#508](https://github.com/Shifter-Swent/shifter/issues/508), [#509](https://github.com/Shifter-Swent/shifter/issues/509), [#521](https://github.com/Shifter-Swent/shifter/issues/521) |
| Liam | Join an event by scanning | [#510](https://github.com/Shifter-Swent/shifter/issues/510), [#511](https://github.com/Shifter-Swent/shifter/issues/511), [#512](https://github.com/Shifter-Swent/shifter/issues/512), [#513](https://github.com/Shifter-Swent/shifter/issues/513) |
| Yuael | Design the now card | [#514](https://github.com/Shifter-Swent/shifter/issues/514), [#515](https://github.com/Shifter-Swent/shifter/issues/515), [#516](https://github.com/Shifter-Swent/shifter/issues/516), [#526](https://github.com/Shifter-Swent/shifter/issues/526) |
| Mattia | Bring the now card to life; raise the coverage gate | [#518](https://github.com/Shifter-Swent/shifter/issues/518), [#517](https://github.com/Shifter-Swent/shifter/issues/517), [#519](https://github.com/Shifter-Swent/shifter/issues/519), [#520](https://github.com/Shifter-Swent/shifter/issues/520), [#539](https://github.com/Shifter-Swent/shifter/issues/539) |
| Luigi | A smaller check-in zone, missions by day | [#534](https://github.com/Shifter-Swent/shifter/issues/534), [#525](https://github.com/Shifter-Swent/shifter/issues/525), [#276](https://github.com/Shifter-Swent/shifter/issues/276), [#532](https://github.com/Shifter-Swent/shifter/issues/532), [#527](https://github.com/Shifter-Swent/shifter/issues/527) |
| Sefa | Give managers their now card | [#528](https://github.com/Shifter-Swent/shifter/issues/528), [#529](https://github.com/Shifter-Swent/shifter/issues/529), [#530](https://github.com/Shifter-Swent/shifter/issues/530), [#531](https://github.com/Shifter-Swent/shifter/issues/531) |

## Updating the diagram

The PNG embeds its Excalidraw scene, as the [[Architecture]] diagram does.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-6-dependencies-p2.png` into https://excalidraw.com: the diagram opens, editable.
3. Change the boxes and arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-6-dependencies-p2.png` with it, then commit and push.

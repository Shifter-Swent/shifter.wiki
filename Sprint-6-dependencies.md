Who waits for whom in sprint 6, issue by issue. The issues and their fields are on the
[Scrum board](https://github.com/orgs/Shifter-Swent/projects/2).

![Sprint 6 dependencies](images/sprint-6-dependencies.png)

## Sprint goal

- **"I scan and I join"** ([#501](https://github.com/Shifter-Swent/shifter/issues/501)): the organizer shares the event as a QR code, and the volunteer
  scans it to apply.
- **"I open the app and I know where to go"** ([#499](https://github.com/Shifter-Swent/shifter/issues/499), [#133](https://github.com/Shifter-Swent/shifter/issues/133), [#500](https://github.com/Shifter-Swent/shifter/issues/500)): the now card, today's
  missions, and missions by day, for the volunteer and the manager.

## How to read it

- One lane per person. Inside a lane, a **solid arrow** links two issues of the same person, done in
  order.
- A **dashed blue arrow** crosses lanes: the issue at the tip needs the issue at the tail merged by a
  teammate. Until then, it is written against the contract given in its description.
- Colors give the priority: red **P0**, yellow **P1**, dashed white for the **bonus** (P2), taken once the
  rest is done.

**Merge first:** [#517](https://github.com/Shifter-Swent/shifter/issues/517) (state and clock, used by four people), [#514](https://github.com/Shifter-Swent/shifter/issues/514) and [#515](https://github.com/Shifter-Swent/shifter/issues/515) (the card's shell
and time bar), [#507](https://github.com/Shifter-Swent/shifter/issues/507) and [#508](https://github.com/Shifter-Swent/shifter/issues/508) (the QR code image and the scanner). They unblock everyone else.

## Who does what

| Person | Piece | Issues | Bonus |
|---|---|---|---|
| Thibaud | Share the event from a new tab | [#504](https://github.com/Shifter-Swent/shifter/issues/504), [#399](https://github.com/Shifter-Swent/shifter/issues/399) | [#506](https://github.com/Shifter-Swent/shifter/issues/506) |
| Mehdi | Make and read QR codes | [#507](https://github.com/Shifter-Swent/shifter/issues/507), [#508](https://github.com/Shifter-Swent/shifter/issues/508), [#509](https://github.com/Shifter-Swent/shifter/issues/509) | [#521](https://github.com/Shifter-Swent/shifter/issues/521) |
| Liam | Join an event by scanning | [#510](https://github.com/Shifter-Swent/shifter/issues/510), [#511](https://github.com/Shifter-Swent/shifter/issues/511), [#512](https://github.com/Shifter-Swent/shifter/issues/512) | [#513](https://github.com/Shifter-Swent/shifter/issues/513) |
| Yuael | Design the now card | [#514](https://github.com/Shifter-Swent/shifter/issues/514), [#515](https://github.com/Shifter-Swent/shifter/issues/515), [#516](https://github.com/Shifter-Swent/shifter/issues/516) | [#526](https://github.com/Shifter-Swent/shifter/issues/526) |
| Mattia | Bring the now card to life | [#517](https://github.com/Shifter-Swent/shifter/issues/517), [#519](https://github.com/Shifter-Swent/shifter/issues/519), [#520](https://github.com/Shifter-Swent/shifter/issues/520) |  |
| Luigi | Show the volunteer's day | [#522](https://github.com/Shifter-Swent/shifter/issues/522), [#523](https://github.com/Shifter-Swent/shifter/issues/523), [#525](https://github.com/Shifter-Swent/shifter/issues/525) | [#527](https://github.com/Shifter-Swent/shifter/issues/527), [#276](https://github.com/Shifter-Swent/shifter/issues/276) |
| Sefa | Give managers their now card | [#528](https://github.com/Shifter-Swent/shifter/issues/528), [#529](https://github.com/Shifter-Swent/shifter/issues/529), [#530](https://github.com/Shifter-Swent/shifter/issues/530), [#531](https://github.com/Shifter-Swent/shifter/issues/531) | [#532](https://github.com/Shifter-Swent/shifter/issues/532) |

## Updating the diagram

The PNG embeds its Excalidraw scene, as the [[Architecture]] diagram does.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/sprint-6-dependencies.png` into https://excalidraw.com: the diagram opens, editable.
3. Change the boxes and arrows, then export as PNG with **Embed scene** checked.
4. Replace `images/sprint-6-dependencies.png` with it, then commit and push.

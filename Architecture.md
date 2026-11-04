# Architecture

Shifter follows MVVM: Compose screens and their ViewModels form the UI layer, and they only talk
to repository interfaces in the data layer. Firebase is only used behind those interfaces.

This diagram shows what is on `main` today, not what is planned.

![Architecture diagram](images/architecture.png)

Each arrow means "the ViewModel of this feature depends on this repository". Its color is the
repository's.

- **Solid arrow**: the screen is built with its ViewModel in `ShifterNavHost`, so it uses the
  repository in the app.
- **Dashed arrow and box**: the screen and its ViewModel exist, with their tests, but no route
  leads to them in `ShifterNavHost` yet.

When a screen gets a route in `ShifterNavHost`, turn its dashed box and arrows into solid ones.

## UI layer

| Feature | Screens | ViewModel | Repositories used | Wired |
|---|---|---|---|---|
| Sign in | `SignInScreen` | `SignInViewModel` | Auth, User | yes |
| Settings | `SettingsScreen` | `SettingsViewModel` | Auth | yes |
| My events | `OrgaEventsScreen`, `StaffEventsScreen` | `MyEventsViewModel`, `StaffEventsViewModel` (fed by `OrganizerEventsLoader`, `StaffEventsLoader`, `MembershipEventWithdrawer`) | Event, MembershipRequest, Team | yes |
| Create event | `CreateEventScreen`, `EventCreatedScreen` | `CreateEventViewModel`, `EventCreatedViewModel` | Event | yes |
| Join event | `JoinEventScreen`, with its team selector | `JoinEventViewModel` | Event, MembershipRequest, Team | yes |
| Add mission | `AddMissionScreen` | `AddMissionViewModel` (assignees from `RepositoryAssigneeCandidates`) | Event, Team, Mission, MembershipRequest, User | yes |
| Organizer overview | `OrganizerOverviewScreen` | `OrganizerOverviewViewModel` (assignees from `RepositoryAssigneeCandidates`) | Team, Mission, MembershipRequest, User | yes |
| Event overview / Attendance | `EventOverviewScreen`, with `ManagerOverviewContent` for a manager | `AttendanceViewModel` | Event, Mission, Team, User, CheckIn | yes |
| Auto check-in | `AutoCheckInRoute`, on the volunteer's Overview | `AutoCheckInViewModel` | Mission, CheckIn, LocationProvider | yes |
| Planning | `PlanningScreen`, on the volunteer's Overview | `PlanningViewModel` | Mission, CheckIn | yes |
| Map | `MapScreen` | `MapViewModel` | Event, Mission | yes |
| People: requests | `PeopleScreen` → `MembershipRequestsScreen` | `MembershipRequestVM` | MembershipRequest, User | yes |
| People: participants | `PeopleScreen` → `ParticipantsList` | `ParticipantsViewModel` | MembershipRequest, Team, User | yes |
| Create team | `TeamSetupScreen`, with `CreateTeamForm` for each new team | `TeamSetupViewModel`, `CreateTeamViewModel` | Team | yes |

`User` stands for public profiles: other users' names are read from `publicProfiles/{uid}`, never
from `users/{uid}`, which only its owner reads.

The Discussions tabs, of the volunteer and of the organizer, are still placeholders.

## Domain layer

Empty for now: no business rule is shared between ViewModels yet, so each ViewModel calls its
repositories directly.

The first use cases will come with the volunteer and manager screens, e.g. "the missions of my
team" (a team's mission concerns all its members), needed by the volunteer Overview, the Planning
and the check-in, or "my role in this event" (organizer, manager or member), already computed in
`AddMissionViewModel`.

## Data layer

| Repository | Firebase implementation | Backend |
|---|---|---|
| `AuthRepository` | `AuthRepositoryFirebase` | Firebase Auth (Google Sign-In) |
| `UserRepository` | `UserRepositoryFirestore` | Firestore `users` (private profile), `publicProfiles` (name others see) |
| `EventRepository` | `FirestoreEventRepository` | Firestore `events` |
| `TeamRepository` | `FirestoreTeamRepository` | Firestore `events/{id}/teams` |
| `MissionRepository` | `FirestoreMissionRepository` | Firestore `events/{id}/missions` |
| `MembershipRequestRepository` | `MembershipRequestRepositoryFirestore` | Firestore `events/{id}/membershipRequests`, `eventParticipants` |
| `CheckInRepository` | `FirestoreCheckInRepository` | Firestore `events/{id}/missions/{id}/checkIns` |
| `LocationProvider` | `FusedLocationProvider` | Device GPS (Fused Location), not Firebase |

`LocationProvider` is a sensor behind an interface, as `AGENTS.md` asks, so tests pass a fake
position. It is not in `RepositoryProvider`: `ShifterNavHost` takes it as a parameter.
`LiveLocationRepository` has no implementation yet, so it is not drawn.

`RepositoryProviderFactory` builds the Firestore implementations once, in `MainActivity`, and
puts them in a `RepositoryProvider`. `ShifterNavHost` takes each ViewModel's repositories out of
it and passes them to the ViewModel's factory, so a ViewModel never sees Firebase and tests can
pass fakes instead.

Accepting a request writes, in one batch, the request's status, the event's participants and the
requested team's members, so the three always agree; the security rules check it.

The collections, their fields and the security rules are described in
[`docs/firestore-schema.md`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md).

## Updating the diagram

Update it in the same PR that adds a feature or wires a screen in `ShifterNavHost.kt`.

The PNG embeds its Excalidraw scene, so it is its own source. It is committed in the wiki
repository, in `images/architecture.png`: an image dragged into the web editor goes to
`user-attachments`, which may drop the scene.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/architecture.png` into https://excalidraw.com: the diagram opens, editable.
3. Change the boxes and arrows, then export as PNG with **Embed scene** checked.
4. Check it: drag the exported PNG into a new Excalidraw tab, the boxes must stay editable.
5. Replace `images/architecture.png` with it, update the tables above, then commit and push.

What to draw:

- one box per feature merged on `main`, and only those: nothing planned;
- an arrow from a feature to each repository its ViewModel takes, in the repository's color;
- solid once the screen has a route in `ShifterNavHost.kt`, dashed before.

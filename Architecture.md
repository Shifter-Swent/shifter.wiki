# Architecture

Shifter follows MVVM: Compose screens and their ViewModels form the UI layer, and they only talk
to repository interfaces in the data layer. Firebase is only used behind those interfaces.

This diagram shows the target of the current sprint (Sprint 5): what is on `main`, plus what the
sprint's issues will add. Use it as a guide when you plan an issue: if your plan needs a
dependency the diagram does not show, say so in the issue, and the diagram is updated.

![Architecture diagram](images/architecture.png)

Each arrow means "the ViewModel of this feature depends on this repository". Its color is the
repository's.

- **Solid arrow**: the screen is built with its ViewModel in `ShifterNavHost`, so it uses the
  repository in the app.
- **Dashed arrow and box**: the screen and its ViewModel are on `main`, with their tests, but no
  route leads to them in `ShifterNavHost` yet.
- **Grey dotted arrow and box**: planned in this sprint, not on `main` yet. The tables below
  give the issue.

When a planned item is merged, its box and arrows turn dashed or solid. When a screen gets a
route in `ShifterNavHost`, its dashed box and arrows turn solid.

## UI layer

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Sign in | `SignInScreen`, a single sign-in for both modes; `ChooseModeScreen`, which asks a new account "Volunteer or Organizer?" once | `SignInViewModel`, which enters the mode saved on the profile or sends a new account to the choice; `ChooseModeViewModel`, which creates the profile with the mode chosen | Auth, User | wired; single sign-in and mode choice in #503 |
| Start | `StartScreen`, a spinner at launch with a session open | `StartViewModel`, which reads the mode saved on the profile and enters its app, or asks for it when there is no profile (#503) | Auth, User | wired |
| Settings | `SettingsScreen` | `SettingsViewModel` | Auth, User, MembershipRequest, Team; `LocalSharingConsent`, shared with the live location publisher (not a repository, see the data layer) | wired |
| My events | `OrgaEventsScreen`, `StaffEventsScreen` | `MyEventsViewModel`, `StaffEventsViewModel` (fed by `OrganizerEventsLoader`, `StaffEventsLoader`, `MembershipEventWithdrawer`) | Event, MembershipRequest, Team | wired |
| Create event | `CreateEventScreen`, `EventCreatedScreen` | `CreateEventViewModel`, `EventCreatedViewModel` | Event | wired |
| Join event | `JoinEventScreen`, with its team selector | `JoinEventViewModel` | Event, MembershipRequest, Team | wired |
| Add / edit mission | `AddMissionScreen` | `AddMissionViewModel` (assignees from `RepositoryAssigneeCandidates`) | Event, Team, Mission, MembershipRequest, User | wired; editing planned (#395, #396), managers planned (#393) |
| Organizer overview | `OrganizerOverviewScreen` | `OrganizerOverviewViewModel` (assignees from `RepositoryAssigneeCandidates`; the invitation code from Event, #294) | Event, Team, Mission, MembershipRequest, User | wired |
| Event overview / Attendance | `EventOverviewScreen`, with `ManagerOverviewContent` for a manager | `AttendanceViewModel` | Event, Mission, Team, User, CheckIn | wired |
| Auto check-in | `AutoCheckInRoute`, on the volunteer's Overview | `AutoCheckInViewModel` | Mission, CheckIn, LocationProvider | wired |
| Planning | `PlanningScreen`, on the volunteer's Overview | `PlanningViewModel` | Mission, CheckIn | wired |
| Map | `MapScreen` | `MapViewModel` | Event, Mission, LiveLocation, User | wired |
| People: requests | `PeopleScreen` → `MembershipRequestsScreen` | `MembershipRequestVM` | MembershipRequest, User; Event planned (ended events, #409) | wired |
| People: participants | `PeopleScreen` → `ParticipantsList` | `ParticipantsViewModel` | MembershipRequest, Team, User | wired |
| Team setup | `TeamSetupScreen`, with `CreateTeamForm` for each new team | `TeamSetupViewModel`, `CreateTeamViewModel` | Team | wired; editing (#226), deleting (#399) and moving a volunteer (#397) planned |
| Discussions: channels | `ChatChannelsScreen` | `ChatChannelsViewModel` | Team; general and admin channels planned (#427) | on `main`, no route yet |
| Discussions: chat | `TeamChatScreen` | `TeamChatViewModel` | Chat, User; announcements planned (#429, #430) | on `main`, no route yet |
| Location sharing indicator | shown on every screen | to decide in #405 | User | planned (#405) |

`User` stands for public profiles: other users' names are read from `publicProfiles/{uid}`, never
from `users/{uid}`, which only its owner reads. The user's own profile also holds their mode and
their consent to share their position.

## Domain layer

Empty for now: no business rule is shared between ViewModels yet, so each ViewModel calls its
repositories directly.

The first use cases will come with the volunteer and manager screens, e.g. "the missions of my
team" (a team's mission concerns all its members), needed by the volunteer Overview, the Planning
and the check-in, or "my role in this event" (organizer, manager or member), already computed in
`AddMissionViewModel`.

Deleting a team (#398) is another candidate: it removes data from several collections, and #398
decides whether it becomes a use case or stays one batch in `FirestoreTeamRepository`.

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
| `ChatRepository` | `FirestoreChatRepository` | Firestore `events/{id}/teams/{id}/messages`; general (#425) and admin (#426) channels and announcements (#428) planned |
| `LiveLocationRepository` | `FirestoreLiveLocationRepository` | Firestore, under each team of the event |
| `LocationProvider` | `FusedLocationProvider` | Device GPS (Fused Location), not Firebase |

`LocationProvider` is a sensor behind an interface, as `AGENTS.md` asks, so tests pass a fake
position. It is not in `RepositoryProvider`: `ShifterNavHost` takes it as a parameter.

`LiveLocationPublisher` shares the volunteer's position while they consent: it reads
`LocationProvider` and writes through `LiveLocationRepository`. `ShifterNavHost` starts it in the
foreground, through `LiveLocationPublishing` (#377); it is not a feature, so it is not drawn.
`LiveLocationCoordinator` runs one session per eligible `(eventId, teamId)` target, refreshing
eligibility every two minutes. `LiveLocationSessions.of` bounds each session to its event's
`startAt` and `endAt` (#406): no GPS is collected or write started by that session before the event
begins, and publishing stops at `endAt` without waiting for the next refresh. Concurrent events
therefore stop independently, and each ended session's sharing state is cleared.

Stopping does not delete stored positions: they remain readable until one hour after `endAt`, as
allowed by the security rules, and a write already queued by Firestore may still reach the server
after the event ends. Schedule changes during an active session are detected at the next successful
eligibility refresh, normally within two minutes; immediate updates remain planned (#487).

`LocalSharingConsent` is the volunteer's just-made "sharing off" decision, kept in memory: not a
repository, and not a second backend, as Firestore stays the persisted consent. `RepositoryProvider`
holds the one instance, as a default rather than built by `RepositoryProviderFactory`, and the same
instance reaches `SettingsViewModel` through its factory and `LiveLocationPublishing` (#377). When
sharing is turned off, Settings calls `turnOff()` first, before it looks the teams up or writes to
Firestore; the publisher applies the override to `UserRepository.sharingConsent(userId)` before
handing the consent to the coordinator, so GPS stops without waiting for the Firestore round-trip.
Once the off write is submitted, or queued offline, `confirmOff()` lets the next consent the
publisher observes end the override, and `release()` drops it at once when sharing is turned back
on or the save fails.

Encrypting the messages (#407) will add a component next to `ChatRepository`; it is drawn once
the issue has decided who holds the keys.

`RepositoryProviderFactory` builds the Firestore implementations once, in `MainActivity`, and
puts them in a `RepositoryProvider`. `ShifterNavHost` takes each ViewModel's repositories out of
it and passes them to the ViewModel's factory, so a ViewModel never sees Firebase and tests can
pass fakes instead.

Accepting a request writes, in one batch, the request's status, the event's participants and the
requested team's members, so the three always agree; the security rules check it.

The collections, their fields and the security rules are described in
[`docs/firestore-schema.md`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md).

## Updating the diagram

- **At the start of each sprint, the Scrum Master** draws what the sprint's issues plan, in grey
  and updates the tables above with the issue numbers, so the sprint can rely on it.
- **Once the PR that delivers a planned item is merged**, its author turns its grey box and
  arrows dashed or solid, and links the wiki commit in a comment on the PR. They do the same when
  a merged PR adds a feature nobody planned, or wires a screen in `ShifterNavHost.kt`.

The PNG embeds its Excalidraw scene, so it is its own source. It is committed in the wiki
repository, in `images/architecture.png`: an image dragged into the web editor goes to
`user-attachments`, which may drop the scene.

1. Clone the wiki: `git clone https://github.com/Shifter-Swent/shifter.wiki.git`.
2. Drag `images/architecture.png` into https://excalidraw.com: the diagram opens, editable.
3. Change the boxes and arrows, then export as PNG with **Embed scene** checked.
4. Check it: drag the exported PNG into a new Excalidraw tab, the boxes must stay editable.
5. Replace `images/architecture.png` with it, update the tables above, then commit and push.

What to draw:

- one box per feature on `main` or planned in the current sprint, and nothing further ahead;
- an arrow from a feature to each repository its ViewModel takes, in the repository's color;
- solid once the screen has a route in `ShifterNavHost.kt`, dashed before, grey dotted while
  planned;
- nothing else: details and issue numbers go in the tables.

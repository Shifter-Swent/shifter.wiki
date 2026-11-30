# Architecture

Shifter follows MVVM: Compose screens and their ViewModels form the UI layer, and they only talk
to repository interfaces in the data layer. Firebase is only used behind those interfaces.

This diagram shows the target of the current sprint (Sprint 8): what is on `main`, plus what the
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
| Start | `StartScreen`, a spinner at launch with a session open | `StartViewModel`, which reads the mode saved on the profile and enters its app, or asks for it when there is no profile (#503) | Auth, User | wired (drawn with Sign in) |
| Terms | `TermsScreen`, after the first sign-in and whenever a new version is published, before the choice of a mode: the links to the privacy policy and the terms of use, and "I accept" (#684) | `TermsViewModel` (#684), which stores the version accepted and its date on the profile | Auth (signing out instead), User | planned (#684); the texts are public pages (#682) |
| Settings | `SettingsScreen`, with a Notifications section: one switch per kind, as a volunteer, a manager and an organizer (#620); "Blocked people" (#693); "About", with the privacy policy and the terms of use (#684); and "Delete my account" (#690) | `SettingsViewModel` | Auth (deleting the Firebase account too, #690), User (the notification choices are saved on the profile, #619), MembershipRequest, Team; Mission, Chat, LiveLocation and NotificationInbox, to delete the user's data (#689); `LocalSharingConsent`, shared with the live location publisher (not a repository, see the data layer) | wired; notification choices done (#619, PR #695; #620, PR #734); deleting the account planned (#688 to #690) |
| Blocked people | `BlockedPeopleScreen`, opened from Settings: the people the user blocked, each with "Unblock" (#693) | `BlockedPeopleViewModel` (#693) | Block, User | planned (#692, #693) |
| My events | `OrgaEventsScreen`, `StaffEventsScreen`; on a pending card, "Change my shifts" opens the week grid in a sheet (#601), and a rejected request shows its badge (#603); an upcoming or ongoing event its organizer deleted shows as deleted, and opens a screen that says so, with "Remove from my events" (#802) | `MyEventsViewModel`, `StaffEventsViewModel` (fed by `OrganizerEventsLoader`, `StaffEventsLoader`, `MembershipEventWithdrawer`) | Event (also the deleted-event notices, #802), MembershipRequest, Team; Shift, for the grid of a pending card (#601) | wired; back to My Events after applying (#512) and pull to refresh (#526) done; changing one's shifts (#601) and the rejected badge (#603) planned; a deleted event planned (#802) |
| Create event | `CreateEventScreen`, `EventCreatedScreen` | `CreateEventViewModel`, `EventCreatedViewModel` | Event | wired; picking the location on a map, like a mission's, planned (#408) |
| Join event | `JoinEventScreen`, with its team selector, then the week grid (`ShiftGrid` in Pick mode) when the event has shifts (#600) | `JoinEventViewModel` | Event, MembershipRequest, Team; Shift (#600) | wired; picking shifts done (#600, PR #759), recorded on the shifts by `apply` (#594, PRs #782 and #791) |
| Scan a QR code | `ScanScreen`, opened from Join Event (#510), with `ScanViewfinder` (#509), its fallback to the typed code (#511) and its result sheet (#513) | the scanned code fills `JoinEventViewModel` | QrScanner (#508) | wired (#508 to #513) |
| Add / edit mission | `AddMissionScreen` | `AddMissionViewModel` (assignees from `RepositoryAssigneeCandidates`, moving to `model/mission/` in #670) | Event, Team, Mission, MembershipRequest, User | wired; editing (#395, #396) and managers (#393) done |
| Organizer overview | `OrganizerOverviewScreen`: the missions one day at a time, with the team menu (#584, #633); the people of each mission as `PersonChip`s and the "No schedule yet" banner (#615); "Shifts" and "Generate schedule" buttons under "Manage teams" (#597, #610); a "⋮" menu to delete the event (#801) | `OrganizerOverviewViewModel` (assignees from `RepositoryAssigneeCandidates`; the names of each mission's people from `UserRepository.displayNames`, #615; the invitation code moved to the Sharing tab, #504) | Event (the days, #584; deleting the event, #801), Team, Mission, MembershipRequest, User | wired; days and team menu done (#584, #633); the names of each mission's people loaded in the ViewModel (#615, PR #798), their `PersonChip`s and the "No schedule yet" banner planned (#615); the "Generate schedule" button, and the snackbar "Schedule saved: N new assignments" once back, in review (#610, PR #788); deleting the event planned (#799 to #801) |
| Shifts | `ShiftsScreen` (#597): the organizer's week grid of 2 h slots, in View or Edit, built on the shared `ShiftGrid` (#598); opened by the "Shifts" button next to "Manage teams" (route `OrganizerEventScreen.ManageShifts`) | `ShiftsViewModel` (#596) | Event, Shift | wired (#597, PR #776); the grid (#598, PR #722) and the ViewModel (#596, PR #728) done |
| Generate schedule | `AutoScheduleScreen` (#610): the proposal one day at a time, accepted in one tap; a short mission opens the assign dialog, shared with the Overview. Opened by "Generate schedule" on the organizer's Overview (route `OrganizerEventScreen.AutoSchedule`); Accept goes back to it with how many were assigned, through its saved state | `AutoScheduleViewModel` (#607), which runs `proposeSchedule` (#604, #605) and saves with `MissionRepository.addAssignees` (#606); the people picked by hand in the dialog too, only added, with the candidates of `RepositoryAssigneeCandidates` | Event (the days), Team, Mission, MembershipRequest, User, Shift | wiring in review (#610, PR #788); the contract (#604, PR #641), the proposal (#605, PR #667), the one-write save (#606, PR #730), the shared dialog (PR #729), the screen (#610, PR #731), the ViewModel (#607, PR #770) and finishing a mission by hand (#610, PR #772) done |
| Sharing | `SharingScreen`, the organizer's Share tab: QR code (`QrCodeImage`, #507), code, copy, and share through `EventSharer` (the system share sheet) | `EventCreatedViewModel`, the one of the event creation, which loads the event's title and join code | Event | wired (#504, PRs #565 and #576); exporting the QR code as an image planned (#506) |
| Event overview / Attendance | `EventOverviewScreen`, with `ManagerOverviewContent` for a manager; `TeamNowCard` (#529, #530), built on the shared now-card components (#514, #515), at the top of the manager's Overview (#531) | `AttendanceViewModel`; `teamNowState` and the shared `AttendanceStatus` (#528) give the card its state, read from the missions the screen already holds, and its rows check a volunteer in through the screen's own `checkIn` with its Undo: the card has no ViewModel or repository of its own | Event, Mission, Team, User, CheckIn, Clock | wired; `teamNowState` and the shared status done (#528, PR #545); all five `TeamNowCard` states done (#529, PRs #564 and #578; #530, PR #582), Compose-tested, the green check-in moment preserved across Missing → Running and Missing → Arriving; shown at the top of the manager Overview with its check-in, its Undo and "View team on map" switching to the Map tab (#531, PR #629), reading the current event day alone, 04:00 to 04:00, through the `runsOnEventDay` it shares with the Planning; missions one day at a time (#532, PR #584) and pull to refresh (#526) done |
| Auto check-in | `AutoCheckInRoute`, on the volunteer's Overview | `AutoCheckInViewModel` | Mission, CheckIn, LocationProvider | wired; GPS accuracy done (#276) |
| Planning and now card | `PlanningScreen`, on the volunteer's Overview, one day at a time (#524, #525), with the `NowCard` on top in place of the check-in card (#514 to #516, #520) | `PlanningViewModel`, which also holds the now state (#517, #519) | Mission, CheckIn, Event, Clock | wired; opening on a given day, for a tapped notification, in review (#612, PR #774) |
| Map | `MapScreen` | `MapViewModel` | Event, Mission, LiveLocation, User, LocationProvider | wired; one button centers on the user when their position is known, another on the venue (#521); the organizer's map is located too, given the `LocationProvider` like the volunteer's (#655, PR #658), and reads it only, sharing nothing; asking for the location on the Map tab done (#653, PR #659) |
| People: requests | `PeopleScreen` → `MembershipRequestsScreen`, each request with its chosen shifts as chips (#602) | `MembershipRequestVM` | MembershipRequest, User, Event; Shift (#602) | wired; pull to refresh done (#527); chosen shifts planned (#602) |
| People: participants | `PeopleScreen` → `ParticipantsList` | `ParticipantsViewModel` | MembershipRequest, Team, User | wired; moving a volunteer done (#397) |
| People: reports | `PeopleScreen` → a Reports tab (#694): each open report with its message, its reason and who sent it, and Dismiss, Delete message or Remove from the event | `ReportsViewModel` (#694) | Report, Chat (deleting a message), MembershipRequest (removing someone from the event), User | planned (#692, #694) |
| Team setup | `TeamSetupScreen`, with `CreateTeamForm` for each new team | `TeamSetupViewModel`, `CreateTeamViewModel` | Team | wired; editing done (#226), deleting done (#399, PR #626, on the batch of #398) |
| Chat: channels | `ChatChannelsScreen`, with the general and admin channels (#427), restyled (#577, #697), each row with its last message and unread count (#706) | `ChatChannelsViewModel` | Team; Chat, User and ReadMarker for the last message and the unread count (#703, #704, #707) | wired; restyled list done (#697, PR #710); unread counts planned (#577, #703 to #707) |
| Chat: messages | `TeamChatScreen`, with announcements (#429); restyled (#698 to #702), with the unread divider and the "↓" button (#715, #716); a long press on a message reports it or blocks its author, whose messages are then hidden (#693) | `TeamChatViewModel`, which marks the channel read once it is seen (#705) | Chat, User, Team; ReadMarker (#705); Report and Block (#693) | wired; grouping by sender done (#698, PR #709); the rest of the restyle and unread messages planned (#699 to #702, #705, #715, #716); report and block planned (#693); announcement filter in the Product Backlog (#430) |
| Location sharing indicator | `LocationSharingUi`, shown on every screen (#405) | `LocationSharingViewModel` | Event, Team, User | wired |
| Notifications | no screen: Android notifications, one channel per kind (#614); a tap opens its screen through `MainActivity` and `ShifterNavHost` (#612) | no ViewModel: `NotificationEngine` (#614) formats the inbox (one `NotificationFormat` per kind) and runs the `TimedCheck`s (`OpenSpots` #608, `MissedCheckIn` #611), skipping the kinds turned off in Settings | NotificationInbox, User (the choices, #619), Event and Mission (`OpenSpots`), MembershipRequest, Event, Team, Mission, CheckIn and User (`MissedCheckIn`: the events the manager was accepted to, their teams' missions, the check-ins, the volunteers' names), Clock | planned (#612, #614); the contract (#613, PR #634), the inbox read from Firestore (#616, PR #723), `OpenSpots` (#608, PR #660), the tap that opens its screen (#612, PRs #724 and #732), the permission (#614, PR #763), the engine (#614, PR #760), opening a day and a team (#612, PR #774) and `TeamChangedFormat`, registered in the engine (#599, PR #757), done; `MissedCheckIn` (#611, PR #754) in review; the writers that fill a manager's inbox on a team change (#599 PR 2) planned |

`User` stands for public profiles: other users' names are read from `publicProfiles/{uid}`, never
from `users/{uid}`, which only its owner reads. The user's own profile also holds their mode and
their consent to share their position.

## Domain layer

Empty for now: no use case sits between the ViewModels and the repositories, so each ViewModel
calls its repositories directly.

Sprint 7 adds pure rules in `model/`, plain Kotlin functions with no repository: the slots of the
shifts and the joining of back-to-back ones (#592, #600), used by Join event, My events and the
Requests; the schedule proposal, `proposeSchedule` (#604, #605), called by `AutoScheduleViewModel`;
and the formats of the notifications (#613). They are not drawn: they come into this layer if a use
case needs them.

The first use cases will come with the volunteer and manager screens, e.g. "the missions of my
team" (a team's mission concerns all its members), needed by the volunteer Overview, the Planning
and the check-in, or "my role in this event" (organizer, manager or member), already computed in
`AddMissionViewModel`.

Deleting a team (#398) was another candidate: it removes data from several collections, and it
stayed one batch in `FirestoreTeamRepository.deleteTeam` (PR #485).

Deleting an event (#170) is the same kind, and stays in the data layer too: `EventRepository`
(#800) deletes each team the way `deleteTeam` does, then what belongs to the event, the event last.
No use case is planned for it.

## Data layer

| Repository | Firebase implementation | Backend |
|---|---|---|
| `AuthRepository` | `AuthRepositoryFirebase` | Firebase Auth (Google Sign-In) |
| `UserRepository` | `UserRepositoryFirestore` | Firestore `users` (private profile, with the notification choices, #619), `publicProfiles` (name others see) |
| `EventRepository` | `FirestoreEventRepository` | Firestore `events`; deleting an event with everything under it, planned (#170: rules #799, repository #800); the deleted-event notices of its members, `users/{uid}/deletedEvents`, planned (#802) |
| `TeamRepository` | `FirestoreTeamRepository` | Firestore `events/{id}/teams` |
| `MissionRepository` | `FirestoreMissionRepository` | Firestore `events/{id}/missions` |
| `MembershipRequestRepository` | `MembershipRequestRepositoryFirestore` | Firestore `events/{id}/membershipRequests`, `eventParticipants` |
| `CheckInRepository` | `FirestoreCheckInRepository` | Firestore `events/{id}/missions/{id}/checkIns` |
| `ChatRepository` | `FirestoreChatRepository` | Firestore `events/{id}/teams/{id}/messages`, with the general (#425) and admin (#426) channels and announcements (#428) |
| `LiveLocationRepository` | `FirestoreLiveLocationRepository` | Firestore, under each team of the event |
| `ShiftRepository` (#592, PR #711) | `FirestoreShiftRepository` (#593, PRs #725 and #762) | Firestore `events/{id}/shifts`: the 2 h slots an organizer opens, read once (`getShifts`) or followed (`observeShifts`); applying adds the volunteer to the slots they chose (#594) |
| `NotificationInbox` (#613, PR #634) | `FirestoreNotificationInbox` (#616, PR #723) | Firestore `users/{uid}/notifications`: the notifications waiting for their recipient's phone |
| `ReportRepository`, planned (#692) | Firestore, planned (#692) | Firestore `events/{id}/reports`: a message or a person reported, its reason and its state; only the event's organizer reads them |
| `BlockRepository`, planned (#692) | Firestore, planned (#692) | Firestore, under `users/{uid}`: the people a user blocked, read by that user only |
| `ReadMarkerRepository`, planned (#704) | DataStore, planned (#704) | On the phone, not Firebase: how far the user read each channel |
| `LocationProvider` | `FusedLocationProvider` | Device GPS (Fused Location), not Firebase |
| `QrScanner` (#508) | `CameraQrScanner`: CameraX, with ML Kit barcode scanning (model bundled) | Device camera, not Firebase |
| `MinuteClock` (#518), drawn as Clock | `DeviceMinuteClock`, ticks every minute | Device time, not Firebase |
| `QrCodeGenerator` (#507, PR #535) | `ZxingQrCodeGenerator` (ZXing core) | On the device, not Firebase |

`LocationProvider` is a sensor behind an interface, as `AGENTS.md` asks, so tests pass a fake
position. `QrScanner` (#508) does the same for the camera, with a `FakeQrScanner`, and `Clock`
(#518) for the time, so the now cards and today's missions are tested with a fake clock.
`QrCodeGenerator` (#507) turns a join code into the modules of a QR code, with ZXing kept inside
`model/qr/`. Only the `QrCodeImage` component uses it, taking it as a parameter
(`ZxingQrCodeGenerator` by default) so tests pass a fake: no ViewModel depends on it, so its box
has no arrow, and it is not in `RepositoryProvider`.

The slot rules of the shifts (`model/shift/ShiftSlots.kt`, #592) are plain functions, not a
repository: the 12 slots of a day, each from an even hour to the next one on the clock, and the id
of a shift, taken from its start. They take the zone as a parameter, the phone's, like `eventDays`.
`ShiftRepository` is read by the organizer's Shifts (#596), Join event (#600), My events (#601), the
Requests (#602) and the schedule proposal (#607). The volunteers' choices are written by
`MembershipRequestRepository`, in the transaction of the request (#594).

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

Notifications go through an inbox in Firestore, with no server (#613). Whoever acts writes the
notification in the recipient's `users/{uid}/notifications`, in the transaction or batch of the
action itself: `apply` (#595); `accept`, `reject`, `withdraw` and `moveToTeam` (#599, #603);
`addMember` and `removeMember` (#599); `updateAssignees`, `updateMission` and `addAssignees` (#606,
#617); and the `send` of an announcement (#618). Nobody writes in their own inbox. The inbox holds
data, not text: the recipient's phone writes the text. `NotificationEngine` (#614) reads the
pending notifications through `FirestoreNotificationInbox` (#616), formats them, runs the
`TimedCheck`s, which the phone computes from the time, shows them with `AndroidNotifier`, then
deletes them. It follows the inbox while the app is open, and WorkManager runs it every 15 minutes
when the app is closed; `SeenStore`, in SharedPreferences, keeps a timed check from showing twice.
The engine is not a ViewModel, but it is drawn as the Notifications box, since notifications are a
feature of their own.

Reports and blocks (#692) answer Google Play's rules for apps where users talk to each other. A
report goes to the organizer of its event, who handles it from People (#694); a block hides the
author's messages in every channel of the person who blocked them, who alone can read whom they
blocked. The names `ReportRepository` and `BlockRepository` are to be confirmed in #692.

Deleting an account (#685) touches data owned by several repositories: #688 decides, for each kind
of data, whether it is deleted or anonymized (messages are kept, signed "Deleted user"), and #689
adds the deletion to each repository that holds it. Settings calls them, then deletes the Firebase
account through `AuthRepository` (#690).

Deleting an event (#170): the organizer deletes it from its overview (#801), and `EventRepository`
removes everything under it (#800). The members of an upcoming or ongoing event keep a
deleted-event notice in their own space, `users/{uid}/deletedEvents`, which My events shows until
the event's end (#802); deleting an account removes these notices with the user's other data (#689).

`ReadMarkerRepository` (#704) is the app's first local store: how far the user read each channel,
in DataStore on the phone, since nobody else needs it. The channel list counts the unread messages
from it (#707), and the chat marks a channel read once it is seen (#705).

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

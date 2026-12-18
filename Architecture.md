# Architecture

Shifter follows MVVM: Compose screens and their ViewModels form the UI layer, and they only talk
to repository interfaces in the data layer. Firebase is only used behind those interfaces.

These diagrams show what is on `main`, plus the dependencies the current sprint's issues plan,
drawn apart in grey. There is one per epic of the Scrum Board, each above the table of its
screens in the UI layer, and one for the data layer. Use them as a guide when you plan an issue: if
your plan needs a dependency a diagram does not show, say so in the issue, and the diagram is
updated.

Each arrow means "the ViewModel of this feature depends on this repository". Its color is the
repository's.

- **Solid arrow**: the screen is built with its ViewModel in `ShifterNavHost`, so it uses the
  repository in the app. Notifications, which has no screen, is solid since its engine runs from
  `MainActivity` (#614).
- **Dashed arrow and box**: the screen and its ViewModel are on `main`, with their tests, but no
  route leads to them in `ShifterNavHost` yet.
- **Grey dotted arrow and box**: planned, not on `main` yet, whichever sprint it belongs to. The
  tables below give the issue, and the pull request when one is already open.

When a planned item is merged, its box and arrows turn dashed or solid. When a screen gets a
route in `ShifterNavHost`, its dashed box and arrows turn solid.

A screen is drawn in the epic of most of its issues on the Scrum Board, once even when several
epics use it: Settings under Sign-in, Blocked people and Notifications under Communication.

## UI layer

### Sign-in & app modes · Volunteer profile

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  signin["Sign in / Start"]:::fW
  terms["Terms<br>(accept)"]:::fW
  settings["Settings"]:::fW
  finish["Finish<br>deletion"]:::fW
  tutorial["Tutorial"]:::fW
  auth["Auth"]:::auth
  user["User +<br>publicProfiles"]:::user
  membership["Membership<br>Request"]:::membership
  team["Team"]:::team
  theme["Theme"]:::theme
  signin --> auth
  signin --> user
  terms --> auth
  settings --> auth
  settings --> user
  settings --> membership
  settings --> team
  terms --> user
  finish --> auth
  finish --> user
  settings --> theme
  linkStyle 0 stroke:#3b7dd8,stroke-width:1.6px
  linkStyle 1 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 2 stroke:#3b7dd8,stroke-width:1.6px
  linkStyle 3 stroke:#3b7dd8,stroke-width:1.6px
  linkStyle 4 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 5 stroke:#d0473f,stroke-width:1.6px
  linkStyle 6 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 7 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 8 stroke:#3b7dd8,stroke-width:1.6px
  linkStyle 9 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 10 stroke:#4f7f99,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef auth fill:#cfe2fb,stroke:#3b7dd8,stroke-width:1.5px,color:#1f2328
  classDef user fill:#c9f0ea,stroke:#1f9e8f,stroke-width:1.5px,color:#1f2328
  classDef membership fill:#f9d2d2,stroke:#d0473f,stroke-width:1.5px,color:#1f2328
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef theme fill:#dde6ec,stroke:#4f7f99,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Sign in | `SignInScreen`, a single sign-in for both modes; `ChooseModeScreen`, which asks a new account "Volunteer or Organizer?" once | `SignInViewModel`, which enters the mode saved on the profile, sends a new account to the terms then the choice, and a profile that accepted an older version of the terms back to them (#684); `ChooseModeViewModel`, which creates the profile with the mode chosen | Auth, User | wired; single sign-in and mode choice in #503 |
| Start | `StartScreen`, a spinner at launch with a session open | `StartViewModel`, which reads the mode saved on the profile and enters its app, asks for it when there is no profile (#503), and asks for the terms first when the profile accepted an older version (#684) | Auth, User | wired (drawn with Sign in) |
| Terms | `TermsScreen` (route `AcceptingTerms(mode)`), after the first sign-in, before the choice of a mode, and at sign-in or launch when the profile accepted an older version, then saying "Our terms have changed": the links to the privacy policy and the terms of use, and "I accept" (#684) | `TermsViewModel` (#684), which only lets the user accept or sign out. Without a profile it saves nothing: `ChooseModeViewModel` saves the version accepted (`acceptedTermsVersion`) with the profile it creates. With one, it saves the acceptance with `UserRepository.acceptTerms` without waiting (offline, it leaves at once and Firestore sends the write on reconnection), then enters the mode saved | Auth (signing out instead), User (the version accepted, on an existing profile) | wired (#684, PRs #858 and #913); asking again when a new version is published done (#684, PR #935); the texts are public pages (#682) |
| Settings | `SettingsScreen`, with an Appearance section: the theme the app draws itself in, System default, Dark or Light (#1081); a Notifications section: one switch per kind, as a volunteer, a manager and an organizer (#620); "Blocked people" (#693); "About", with the privacy policy and the terms of use (#684); "Replay the tutorial" (#748); and "Delete my account" (#690) | `SettingsViewModel`, and `AccountDeletionViewModel` for a deletion started here (#690) | Auth (deleting the Firebase account too, #690), User (the notification choices are saved on the profile, #619), MembershipRequest, Team, Theme (the theme of the app, kept on the phone rather than on the profile, #1081); `AccountDeletion` and `AccountLocalData` for the deletion, which reach the user's data in its stead (#689, #690) and are not repositories either (see the data layer); `LocalSharingConsent`, shared with the live location publisher (not a repository, see the data layer) | wired; notification choices done (#619, PR #695; #620, PR #734); "About" with the terms and the privacy policy done (#684, PR #862); "Blocked people" done (#686, PR #870); "Replay the tutorial" done (#748, PR #1002); changing the mode applies at once, also offline (#842, PR #843); deleting the account: the policy decided (#688, #795); everything a client may delete is done, through `AccountDeletion`, which calls each repository in the order the rules need, refuses while the user still owns an event and finishes a deletion that was interrupted (#689, PRs #827, #851, #852, #871 and #932); the re-authentication and the deletion of the Firebase account are done (#690, PR #960), and so are the screen that finishes an interrupted one (#690, PR #1007) and the row that starts one, with its confirmation and the events an organizer has to delete first (#690, PR #1021); choosing the theme the app draws itself in, kept on the phone and applied at once (#1081, PR #1116); clearing Firestore's own cache done (#999, PR #1207); the administrative cleanup (#817) is still planned |
| Finish deletion | `FinishDeletionScreen` (route `FinishingDeletion`), the only screen an account whose deletion started can reach: what is left to do, Resume and Sign out (#690) | `AccountDeletionViewModel`, which resumes the deletion — the data on the server, then the files this phone keeps, then the Firebase account, and the mark last — and says what is left when it cannot finish | Auth (proving the account again, then deleting it), User (the deletion tombstone, read from the cache as well as the server); `AccountDeletion` and `AccountLocalData`, which are not repositories (see the data layer) | wired (#690, PR #1007); `StartViewModel` and `SignInViewModel` read the tombstone before the profile and send a deleting account here, `ChooseModeViewModel` reports the one its profile creation is refused with, and a back stack restored into the app is sent here too |
| Tutorial | `TutorialScreen` (routes `Volunteer.Tutorial` and `Organizer.Tutorial`), the pages that introduce a mode (#748). Opens by itself on top of My Events the first time an account chooses the mode, in `ChooseModeScreen` or Settings, unless a notification is waiting to open; Settings replays it | None: `ShifterNavHost` reads and marks what has opened in `TutorialProgress` | None; `TutorialProgress`, which is not a repository (see the data layer) | wired (#748, PR #1002); opening by itself done (#748, PR #1033); the illustrations of the pages, animated, done (#748, PR #1034) |

### Organization & event setup

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  createevent["Create event"]:::fW
  myevents["My events"]:::fW
  scan["Scan a QR code"]:::fW
  sharing["Sharing<br>(code, QR)"]:::fW
  event["Event"]:::event
  membership["Membership<br>Request"]:::membership
  team["Team"]:::team
  shift["Shift"]:::shift
  qrscanner["QrScanner<br>(camera interface)"]:::qrscanner
  eventcover["EventCover"]:::eventcover
  synctime["SyncTime<br>(on the phone)"]:::synctime
  createevent --> event
  myevents --> event
  myevents --> membership
  myevents --> team
  myevents --> shift
  scan --> qrscanner
  sharing --> event
  myevents --> eventcover
  createevent --> eventcover
  createevent --> shift
  createevent --> team
  myevents --> synctime
  linkStyle 0 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 1 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 2 stroke:#d0473f,stroke-width:1.6px
  linkStyle 3 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 4 stroke:#e0781f,stroke-width:1.6px
  linkStyle 5 stroke:#6b7280,stroke-width:1.6px
  linkStyle 6 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 7 stroke:#b03a8c,stroke-width:1.6px
  linkStyle 8 stroke:#b03a8c,stroke-width:1.6px
  linkStyle 9 stroke:#e0781f,stroke-width:1.6px
  linkStyle 10 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 11 stroke:#0369a1,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef event fill:#fbe0b8,stroke:#d98a1c,stroke-width:1.5px,color:#1f2328
  classDef membership fill:#f9d2d2,stroke:#d0473f,stroke-width:1.5px,color:#1f2328
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef shift fill:#fde4c8,stroke:#e0781f,stroke-width:1.5px,color:#1f2328
  classDef qrscanner fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef eventcover fill:#f5d7ec,stroke:#b03a8c,stroke-width:1.5px,color:#1f2328
  classDef synctime fill:#d4e9f7,stroke:#0369a1,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| My events | `OrgaEventsScreen`, `StaffEventsScreen`; on a pending card, "Change my shifts" opens the week grid in a sheet (#601), and a rejected request shows its badge (#603) | `MyEventsViewModel`, `StaffEventsViewModel` (fed by `OrganizerEventsLoader`, `StaffEventsLoader`, `MembershipEventWithdrawer`, `EventDeletedNoticeRemover` and `EventCoverReader` for the photos of the cards, #922); `ChangeShiftsViewModel` for the sheet (#601), which reads the public slots (#474, PR #1006) | Event, MembershipRequest, Team; Event also for the deleted-event notices of the member: `StaffEventsLoader` reads them (`getDeletedEvents`) and `EventDeletedNoticeRemover` removes one (`removeDeletedEvent`), the ViewModel seeing only the `DeletedEventRemover` interface (#802); Shift, for the grid of a pending card (#601); EventCover, read through `RepositoryEventCoverReader`, which decodes the JPEG outside the ViewModel (#922); SyncTime, when the list was last synced, both ViewModels through a `SyncTracker` (#1055) | wired; when the list was last synced, said offline (#1055, PR #1188); the card of an event its organizer just deleted leaves at once, the Overview passing its id back through the saved state of My events (#1231, PR #1233); back to My Events after applying (#512) and pull to refresh (#526) done; changing one's shifts done (#601, PRs #813 and #903); the rejected badge done (#603); an organizer opens their event by tapping its card (#797, PR #840); a withdrawal waiting for the backend disables Withdraw and shows a progress on the card (#271, PR #1179); the card of an event its organizer deleted, kept for a volunteer or an applicant until the event's end, opening a dialog that says so and removes it, and the organizer's confirmation telling its members, done (#802, PR #1230; no new screen, so the diagram is unchanged); a notification of a deleted event opening My events is planned (#1257); followed live: an application accepted or rejected while My Events is open shows at once, through `StaffEventsLoader.cards()` (#739, PR #961); the organizer's photo on the cards, the default cover of its type otherwise, done (#922, PR #1030) |
| Create event | `CreateEventFlowScreen`, the steps of the creation in a `StepFlowSheet` (#414): Event details, Location selection, Dates, Team creation, Shift selection and Review, whose Edit opens each part (#1155); then `EventCreatedScreen` | `CreateEventFlowViewModel`, which holds the step, checks the fields of each one with `CreateEventViewModel.checkFields` and writes nothing before Create (#1155); `CreateEventViewModel` for the fields, rules, cover and save, sharing the nav entry's `SavedStateHandle`; `EventCreatedViewModel` | Event; EventCover, for the photo chosen (#921); Team, to create the teams of its Team creation step (#1158); Shift, to open the slots chosen in its Shift selection step (#1157) | wired; split into steps (#1155, PR #1190); in the step flow (#1150): asking before leaving done (#1156, PR #1208), the teams created with the event done (#1158, PR #1212), the shifts opened with it done (#1157, PR #1210) and the join code as the last page done (#1159, PR #1209); writing the event and its teams at once (#415) is planned; picking the location on a map, like a mission's, done (#408, PR #483); choosing a cover photo done (#921, PR #1010); the form, the id it reserves for the event and the photo chosen kept in `CreateEventViewModel`'s `SavedStateHandle`, so Android stopping the app while the photo picker is open loses neither the fields nor the event, with `CoverPhotoCompressor` taking and giving back the right to read that photo once the app is stopped (#1029, PR #1076) |
| Scan a QR code | `ScanScreen`, opened from Join Event (#510), with `ScanViewfinder` (#509), its fallback to the typed code (#511) and its result sheet (#513) | the scanned code fills `JoinEventViewModel` | QrScanner (#508) | wired (#508 to #513) |
| Sharing | `SharingScreen`, the organizer's Share tab: QR code (`QrCodeImage`, #507), code, copy, and share through `EventSharer` (the system share sheet), which also sends the QR code as a PNG (#506) | `EventCreatedViewModel`, the one of the event creation, which loads the event's title and join code | Event | wired (#504, PRs #565 and #576); exporting the QR code as an image done (#506, PR #963) |

### Teams, roles & scheduling

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  join["Join event"]:::fW
  teamsetup["Team setup"]:::fW
  addmission["Add / edit<br>mission"]:::fW
  overview["Organizer<br>overview"]:::fW
  autoschedule["Generate<br>schedule"]:::fW
  shifts["Shifts<br>(week grid)"]:::fW
  requests["People:<br>requests"]:::fW
  participants["People:<br>participants"]:::fW
  event["Event"]:::event
  membership["Membership<br>Request"]:::membership
  team["Team"]:::team
  shift["Shift"]:::shift
  mission["Mission"]:::mission
  user["User +<br>publicProfiles"]:::user
  synctime["SyncTime<br>(on the phone)"]:::synctime
  connectivity["Connectivity<br>(network interface)"]:::connectivity
  join --> event
  join --> membership
  join --> team
  join --> shift
  teamsetup --> team
  addmission --> event
  addmission --> team
  addmission --> mission
  addmission --> membership
  addmission --> user
  overview --> event
  overview --> team
  overview --> mission
  overview --> membership
  overview --> user
  autoschedule --> event
  autoschedule --> team
  autoschedule --> mission
  autoschedule --> membership
  autoschedule --> user
  shifts --> event
  shifts --> shift
  requests --> membership
  requests --> user
  requests --> event
  requests --> team
  participants --> membership
  participants --> team
  participants --> user
  overview --> synctime
  requests --> connectivity
  participants --> connectivity
  linkStyle 0 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 1 stroke:#d0473f,stroke-width:1.6px
  linkStyle 2 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 3 stroke:#e0781f,stroke-width:1.6px
  linkStyle 4 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 5 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 6 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 7 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 8 stroke:#d0473f,stroke-width:1.6px
  linkStyle 9 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 10 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 11 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 12 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 13 stroke:#d0473f,stroke-width:1.6px
  linkStyle 14 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 15 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 16 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 17 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 18 stroke:#d0473f,stroke-width:1.6px
  linkStyle 19 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 20 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 21 stroke:#e0781f,stroke-width:1.6px
  linkStyle 22 stroke:#d0473f,stroke-width:1.6px
  linkStyle 23 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 24 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 25 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 26 stroke:#d0473f,stroke-width:1.6px
  linkStyle 27 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 28 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 29 stroke:#0369a1,stroke-width:1.6px
  linkStyle 30 stroke:#6b7280,stroke-width:1.6px
  linkStyle 31 stroke:#6b7280,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef event fill:#fbe0b8,stroke:#d98a1c,stroke-width:1.5px,color:#1f2328
  classDef membership fill:#f9d2d2,stroke:#d0473f,stroke-width:1.5px,color:#1f2328
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef shift fill:#fde4c8,stroke:#e0781f,stroke-width:1.5px,color:#1f2328
  classDef mission fill:#ddd5fb,stroke:#7b5cd6,stroke-width:1.5px,color:#1f2328
  classDef user fill:#c9f0ea,stroke:#1f9e8f,stroke-width:1.5px,color:#1f2328
  classDef synctime fill:#d4e9f7,stroke:#0369a1,stroke-width:1.5px,color:#1f2328
  classDef connectivity fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Join event | `JoinEventScreen`, with its team selector, then the week grid (`ShiftGrid` in Pick mode) when the event has shifts (#600) | `JoinEventViewModel` | Event, MembershipRequest, Team (the teams' public cards, `getTeamChoices`, #474); Shift (the public slots, `getShiftSlots`, #600, #474) | wired; applying is a step flow (#1154, PR #1194), and an event with no team to pick — none created, or none with a public card yet — is applied to without one (#1083, PR #1214); the candidate picks a team from its public card and a shift from its public slot, and no longer reads who is in a team or who chose a shift (#474, PRs #989, #998, #1006 and #1020); picking shifts done (#600, PR #759), recorded on the shifts by `apply` (#594, PRs #782 and #791); the status of a request found is followed live until another lookup (#739, PR #961) |
| Add / edit mission | `AddMissionScreen` | `AddMissionViewModel` (assignees from `AssigneeCandidates`, `model/mission/`, through `RepositoryProvider`, #1164, PR #1173) | Event, Team, Mission, MembershipRequest, User | wired; editing (#395, #396) and managers (#393) done; saving offline counts as done once queued, and the mission is shown waiting to sync (#181, PRs #948 and #949) |
| Organizer overview | `OrganizerOverviewScreen`: the missions one day at a time, with the team menu (#584, #633); a card per mission with its slot, a `PersonChip` per person on it and how many spots are open, plus the "No schedule yet" banner (#615); "Shifts" and "Generate schedule" buttons under "Manage teams" (#597, #610); a "⋮" menu to delete the event (#801) | `OrganizerOverviewViewModel` (assignees from `AssigneeCandidates`, through `RepositoryProvider`, #1164, PR #1173; the names of each mission's people from `UserRepository.displayNames`, #615; the invitation code moved to the Sharing tab, #504) | Event (the days, #584; deleting the event, #801), Team, Mission, MembershipRequest, User; SyncTime, when the event's data was last synced, through a `SyncTracker` (#1055) | wired; when the event's data was last synced, said offline (#1055, PR #1085); days and team menu done (#584, #633); the names of each mission's people loaded in the ViewModel (#615, PR #798) and shown on each mission's card as `PersonChip`s, with its slot and how many spots are open (#615, PR #811); the "No schedule yet" banner done (#615, PR #844); the "Generate schedule" button, and the snackbar "Schedule saved: N new assignments" once back, done (#610, PR #788); followed live: missions assigned or changed elsewhere show without reloading (#809, PR #847; #906, PR #908); deleting the event: its rules (#799, PR #835), the repository (#800, PR #912), the ViewModel (#801, PR #964) and the screen, with its confirmation and a page to finish a deletion left unfinished (#801, PR #1028), done; a deletion that takes longer than 5 s says so and offers to go back to My events, where it goes on, and the confirmation says offline that deleting needs a connection, while the page to finish a deletion stays disabled until the connection is known to work, from `connected`, set by the lists read from the backend (#1037, PR #1197); a mission not synced yet labelled "Not synced yet" (#181, PR #949); assigning volunteers, a transaction, said it needed a connection when offline (#181, PR #950), and is now a read followed by a batch the phone keeps offline: the dialog closes and the mission shows "Not synced yet" (#1077, PR #1098), and Save shows it runs (#1077, PR #1138) |
| Shifts | `ShiftsScreen` (#597): the organizer's week grid of 2 h slots, in View or Edit, built on the shared `ShiftGrid` (#598); opened by the "Shifts" button next to "Manage teams" (route `OrganizerEventScreen.ManageShifts`) | `ShiftsViewModel` (#596) | Event, Shift | wired (#597, PR #776); the grid (#598, PR #722) and the ViewModel (#596, PR #728) done; closing a slot offline no longer hangs: it counts as done and waits to sync (#181, PR #1003) |
| Generate schedule | `AutoScheduleScreen` (#610): the proposal one day at a time, accepted in one tap; a short mission opens the assign dialog, shared with the Overview. Opened by "Generate schedule" on the organizer's Overview (route `OrganizerEventScreen.AutoSchedule`); Accept goes back to it with how many were assigned, through its saved state | `AutoScheduleViewModel` (#607), which runs `proposeSchedule` (#604, #605) and saves with `MissionRepository.addAssignees` (#606); the people picked by hand in the dialog too, only added, with the candidates of `AssigneeCandidates`, through `RepositoryProvider` (#1164, PR #1173) | Event (the days), Team, Mission, MembershipRequest, User | wired (#610, PR #788); the contract (#604, PR #641), the proposal (#605, PR #667), the one-write save (#606, PR #730), the shared dialog (PR #729), the screen (#610, PR #731), the ViewModel (#607, PR #770) and finishing a mission by hand (#610, PR #772) done; saving the schedule, a transaction, says it needs a connection when offline (#181, PR #950) |
| People: requests | `PeopleScreen` → `MembershipRequestsScreen`, each request with its chosen shifts as chips (#602) | `MembershipRequestVM`, which reads the chosen shifts from the request itself (`shiftIds`), so it needs no `ShiftRepository` | MembershipRequest, User, Event, Team (the team of each request and the team filter, followed live, #822, PR #959); Connectivity (#1107) | wired; pull to refresh done (#527); followed live: a request sent, decided or withdrawn elsewhere shows without reloading (#738, PR #863); chosen shifts done (#602, PR #814); offline, a decision says at once that it needs a connection, without trying its transaction, and a failed one is said in the Snackbar (#1107, PR #1205); requests of no team are listed as "No team" and the team filter selects them (#1083, PR #1237) |
| People: participants | `PeopleScreen` → `ParticipantsList` | `ParticipantsViewModel` | MembershipRequest, Team, User; Connectivity (#1107) | wired; moving a volunteer done (#397); offline, a move or a change of manager says at once that it needs a connection, and a failed one is said in the Snackbar (#1107, PR #1205) |
| Team setup | `TeamSetupScreen`, in `TeamSetupMode.MANAGEMENT`, the only mode a route reaches since the event creation builds its teams itself (#1158): the teams of an event already created, with `CreateTeamForm` for each new one | `TeamSetupViewModel`, `CreateTeamViewModel` | Team | wired; writes the public cards missing for teams created before them when it opens, as the Organizer overview does (#474, PR #989); editing done (#226), deleting done (#399, PR #626, on the batch of #398); creating or editing a team offline counts as done, its card labelled "Not synced yet" (#181, PRs #949 and #1005); deleting one reads the server, so offline it says it needs a connection (#181, PR #950) |

### Event-day coverage

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  attendance["Event overview /<br>Attendance"]:::fW
  autocheckin["Auto check-in"]:::fW
  planning["Planning +<br>now card"]:::fW
  map["Map"]:::fW
  indicator["Sharing<br>indicator"]:::fW
  event["Event"]:::event
  mission["Mission"]:::mission
  team["Team"]:::team
  user["User +<br>publicProfiles"]:::user
  checkin["CheckIn"]:::checkin
  clock["Clock<br>(time interface)"]:::clock
  location["LocationProvider<br>(GPS interface)"]:::location
  livelocation["LiveLocation"]:::livelocation
  synctime["SyncTime<br>(on the phone)"]:::synctime
  attendance --> event
  attendance --> mission
  attendance --> team
  attendance --> user
  attendance --> checkin
  attendance --> clock
  autocheckin --> mission
  autocheckin --> checkin
  autocheckin --> location
  planning --> mission
  planning --> checkin
  planning --> event
  planning --> clock
  map --> event
  map --> mission
  map --> livelocation
  map --> user
  map --> location
  indicator --> event
  indicator --> team
  indicator --> user
  map --> team
  map --> clock
  indicator --> location
  attendance --> synctime
  planning --> synctime
  linkStyle 0 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 1 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 2 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 3 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 4 stroke:#d6457a,stroke-width:1.6px
  linkStyle 5 stroke:#6b7280,stroke-width:1.6px
  linkStyle 6 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 7 stroke:#d6457a,stroke-width:1.6px
  linkStyle 8 stroke:#6b7280,stroke-width:1.6px
  linkStyle 9 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 10 stroke:#d6457a,stroke-width:1.6px
  linkStyle 11 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 12 stroke:#6b7280,stroke-width:1.6px
  linkStyle 13 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 14 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 15 stroke:#8a9a1c,stroke-width:1.6px
  linkStyle 16 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 17 stroke:#6b7280,stroke-width:1.6px
  linkStyle 18 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 19 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 20 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 21 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 22 stroke:#6b7280,stroke-width:1.6px
  linkStyle 23 stroke:#6b7280,stroke-width:1.6px
  linkStyle 24 stroke:#0369a1,stroke-width:1.6px
  linkStyle 25 stroke:#0369a1,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef event fill:#fbe0b8,stroke:#d98a1c,stroke-width:1.5px,color:#1f2328
  classDef mission fill:#ddd5fb,stroke:#7b5cd6,stroke-width:1.5px,color:#1f2328
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef user fill:#c9f0ea,stroke:#1f9e8f,stroke-width:1.5px,color:#1f2328
  classDef checkin fill:#fbd0e1,stroke:#d6457a,stroke-width:1.5px,color:#1f2328
  classDef clock fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef location fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef livelocation fill:#eef1c8,stroke:#8a9a1c,stroke-width:1.5px,color:#1f2328
  classDef synctime fill:#d4e9f7,stroke:#0369a1,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Event overview / Attendance | `EventOverviewScreen`, with `ManagerOverviewContent` for a manager; `TeamNowCard` (#529, #530), built on the shared now-card components (#514, #515), at the top of the manager's Overview (#531) | `AttendanceViewModel`; `teamNowState` and the shared `AttendanceStatus` (#528) give the card its state, read from the missions the screen already holds, and its rows check a volunteer in through the screen's own `checkIn` with its Undo: the card has no ViewModel or repository of its own | Event, Mission, Team, User, CheckIn, Clock; SyncTime, when the event's data was last synced, through a `SyncTracker` (#1055) | wired; when the event's data was last synced, said offline (#1055, PR #1085); a manual check-in the backend refuses once its screen is closed is told by the app-wide snackbar of the refused changes, naming the volunteer (#391, PR #1200); `teamNowState` and the shared status done (#528, PR #545); all five `TeamNowCard` states done (#529, PRs #564 and #578; #530, PR #582), Compose-tested, the green check-in moment preserved across Missing → Running and Missing → Arriving; shown at the top of the manager Overview with its check-in, its Undo and "View team on map" switching to the Map tab (#531, PR #629), reading the current event day alone, 04:00 to 04:00, through the `runsOnEventDay` it shares with the Planning; missions one day at a time (#532, PR #584) and pull to refresh (#526) done; followed live (#809, PR #909); marking a mission completed offline no longer hangs: it counts as done and waits to sync (#181, PR #1003) |
| Auto check-in | the shared `AutoCheckInNotices` (`ui/overview/AutoCheckInNotices.kt`), hosted by `VolunteerOverview` on the volunteer's Overview and by `ManagerAutoCheckIn` on a manager's while they have a mission they can still be checked in to, with its notices above their attendance (#319, PR #1094) | `AutoCheckInViewModel` | Mission, CheckIn, LocationProvider | wired; managers checked in to their own missions too (#319, PR #1094); GPS accuracy done (#276); resuming on its own and telling the volunteer about check-ins made offline done (#482, PRs #812, #816 and #855); a clear card when only the approximate location is allowed (#750, PR #849) |
| Planning and now card | `PlanningScreen`, on the volunteer's Overview, one day at a time (#524, #525), with the `NowCard` on top in place of the check-in card (#514 to #516, #520) | `PlanningViewModel`, which also holds the now state (#517, #519) | Mission, CheckIn, Event, Clock; SyncTime, when the event's data was last synced, through a `SyncTracker` (#1055) | wired; opening on a given day, for a tapped notification, done (#612, PR #774); when the event's data was last synced, said offline (#1055, PR #1085) |
| Map | `MapScreen`, with `MissionSheet` and `PersonSheet` raised over it in the shared `SwipeDownSheet` (#877, #886) | `MapViewModel`, with a `MapAudience` saying whose positions it shows (#873, PR #905) | Event, Mission, LiveLocation, User, LocationProvider; Clock (each mission's phase, #873, PR #900); Team (`MapAudiences.staff`: a volunteer or a manager sees the missions of their teams, the General ones and those they are assigned to, and a manager follows the volunteers of the teams they manage; the organizer sees every mission and the staff of every team, #884, PR #979; #389, PR #1031). `MapAudiences` has one source per role: `volunteer`, `staff`, `volunteerApp` and `organizer` (#882, PR #1016; #883, PRs #1032 and #1040) | wired; the managers' positions shared and a volunteer reading their team's (#873, PRs #898 and #899), aerial photos (#873, PR #897), a light map in the light theme (#846, PR #911); one button centers on the user when their position is known, another on the venue (#521); the organizer's map is located too, given the `LocationProvider` like the volunteer's (#655, PR #658), and the organizer now shares their own position as well, in the event's staff channel rather than a team, read by its managers (#889, PR #983); asking for the location on the Map tab done (#653, PR #659); each role sees its missions (#884, PR #979); people shown as dots with their initials in their role's colour, greyed when stale, above the mission pins (#390, PR #991); a chip per role hides or shows its people (#885, PR #1015); the missions sharing a place merged into one pin (#876, PR #1018); a tap raises the mission's card (#877, PR #967), swiped sideways between the missions of that pin (#878, PR #1025); the card folds, compact leaving the map around the mission visible and expanded adding its place, its staffing and its description, a swipe down folding it then closing the sheet (#880, PR #1042), with a Directions button on the expanded card that opens the route to it (#879, PR #1024); a tap on a person raises their card, with their teams, their role, how far away they are and how old their position is (#886, PR #1041); the organizer sees the staff of every team (#389, PR #1031); said when the positions cannot be read (#490, PR #1009); a Contact button on a person's card opens the chat channel where they are reached (#887, PR #1240) |
| Location sharing indicator | `LocationSharingUi`, shown on every screen (#405) | `LocationSharingViewModel` | Event, Team, User; LocationProvider (its permission status, refreshed from the sheet, #850) | wired; saying when only the approximate location is allowed, and how to allow the precise one (#850, PR #974) |

### Communication

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  channels["Chat: channels"]:::fW
  messages["Chat: messages"]:::fW
  reports["People:<br>reports"]:::fW
  blocked["Blocked<br>people"]:::fW
  notifications["Notifications<br>(Android)"]:::fW
  team["Team"]:::team
  chat["Chat"]:::chat
  user["User +<br>publicProfiles"]:::user
  readmarker["ReadMarker<br>(on the phone)"]:::readmarker
  report["Report"]:::report
  block["Block"]:::block
  membership["Membership<br>Request"]:::membership
  inbox["Notification<br>Inbox"]:::inbox
  event["Event"]:::event
  mission["Mission"]:::mission
  checkin["CheckIn"]:::checkin
  clock["Clock<br>(time interface)"]:::clock
  connectivity["Connectivity<br>(network interface)"]:::connectivity
  channels --> team
  channels --> chat
  channels --> user
  channels --> readmarker
  messages --> chat
  messages --> user
  messages --> team
  messages --> readmarker
  messages --> report
  messages --> block
  reports --> report
  reports --> chat
  reports --> membership
  reports --> user
  blocked --> block
  blocked --> user
  notifications --> inbox
  notifications --> user
  notifications --> event
  notifications --> mission
  notifications --> membership
  notifications --> team
  notifications --> checkin
  notifications --> clock
  reports --> team
  channels --> block
  reports --> connectivity
  linkStyle 0 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 1 stroke:#8a5a3c,stroke-width:1.6px
  linkStyle 2 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 3 stroke:#a35cc4,stroke-width:1.6px
  linkStyle 4 stroke:#8a5a3c,stroke-width:1.6px
  linkStyle 5 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 6 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 7 stroke:#a35cc4,stroke-width:1.6px
  linkStyle 8 stroke:#c97a7a,stroke-width:1.6px
  linkStyle 9 stroke:#4aa8b8,stroke-width:1.6px
  linkStyle 10 stroke:#c97a7a,stroke-width:1.6px
  linkStyle 11 stroke:#8a5a3c,stroke-width:1.6px
  linkStyle 12 stroke:#d0473f,stroke-width:1.6px
  linkStyle 13 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 14 stroke:#4aa8b8,stroke-width:1.6px
  linkStyle 15 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 16 stroke:#4060c8,stroke-width:1.6px
  linkStyle 17 stroke:#1f9e8f,stroke-width:1.6px
  linkStyle 18 stroke:#d98a1c,stroke-width:1.6px
  linkStyle 19 stroke:#7b5cd6,stroke-width:1.6px
  linkStyle 20 stroke:#d0473f,stroke-width:1.6px
  linkStyle 21 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 22 stroke:#d6457a,stroke-width:1.6px
  linkStyle 23 stroke:#6b7280,stroke-width:1.6px
  linkStyle 24 stroke:#2f9e47,stroke-width:1.6px
  linkStyle 25 stroke:#4aa8b8,stroke-width:1.6px
  linkStyle 26 stroke:#6b7280,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef chat fill:#eedfd2,stroke:#8a5a3c,stroke-width:1.5px,color:#1f2328
  classDef user fill:#c9f0ea,stroke:#1f9e8f,stroke-width:1.5px,color:#1f2328
  classDef readmarker fill:#efdcf7,stroke:#a35cc4,stroke-width:1.5px,color:#1f2328
  classDef report fill:#fde3e3,stroke:#c97a7a,stroke-width:1.5px,color:#1f2328
  classDef block fill:#dcf5f8,stroke:#4aa8b8,stroke-width:1.5px,color:#1f2328
  classDef membership fill:#f9d2d2,stroke:#d0473f,stroke-width:1.5px,color:#1f2328
  classDef inbox fill:#d9e2fc,stroke:#4060c8,stroke-width:1.5px,color:#1f2328
  classDef event fill:#fbe0b8,stroke:#d98a1c,stroke-width:1.5px,color:#1f2328
  classDef mission fill:#ddd5fb,stroke:#7b5cd6,stroke-width:1.5px,color:#1f2328
  classDef checkin fill:#fbd0e1,stroke:#d6457a,stroke-width:1.5px,color:#1f2328
  classDef clock fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef connectivity fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Blocked people | `BlockedPeopleScreen`, opened from Settings: the people the user blocked, each with "Unblock" (#693) | `BlockedPeopleViewModel` | Block, User | wired (#686, PR #870), on `BlockRepository` (#692, PR #803) |
| People: reports | `PeopleScreen` → a Reports tab (#694): each open report with its message, its reason and who sent it, and Dismiss, Delete message or Remove from the event | `ReportsViewModel` (#694), which groups the open reports by message and names their channels | Report, User, Team (the name of a team's channel, a dependency the plan did not show), Chat (deleting a message) and MembershipRequest (removing someone from the event); Connectivity (#1107) | wired; offline, removing someone from the event says at once that it needs a connection, in the Snackbar (#1107, PR #1205); the list and Dismiss done (#694, PRs #971 and #982); Delete message and Remove from the event done (#694, PR #1001), and the organizer removing a message in the chat (#694, PR #955) |
| Chat: channels | `ChatChannelsScreen`, with the general and admin channels (#427), restyled (#577, #697), each row with its last message and unread count (#706) | `ChatChannelsViewModel` | Team; Chat, User, ReadMarker and Block for the last message and the unread count (#704, #707) | wired; restyled list done (#697, PR #710); `ReadMarkerRepository` done (#704, PR #826); the last message, its sender and the unread count of each channel are computed from `ChatRepository.messages` (#703 was closed without a PR), the sender's name from the public profiles and the count from the read marker, the messages of the people blocked left out of both, a failing channel showing no preview until it is listened to again (#707, PR #1017); stopping these listeners while the list is not shown done (#1039, PR #1227); the row shows a removed last message as "Message deleted" |
| Chat: messages | `ChatScreen`, with announcements (#429); restyled (#698 to #702); a long press on a message reports it or blocks its author, whose messages are then hidden (#693) | `ChatViewModel`, which hides the messages of the people blocked (#686) and marks the channel read once it is seen (#705) | Chat, User, Team, Block, Report (#693), ReadMarker (#705) | wired; grouping by sender (#698, PR #709), the day chips (#699, PR #775), the announcement card (#700, PR #717) and the composer (#701, PR #713) done; a queued message shown as sent once delivered (#736, PR #808); blocking a sender from the chat done (#686, PR #869); marking a channel read once it is seen done (#705, PR #957); the pinned announcement done (#702, PR #958); the unread divider done (#715, #716); reporting a message done (#693, PR #942); the announcement filter dropped (#430, closed as not planned) |
| Notifications | no screen: Android notifications, one channel per kind (#614); a tap opens its screen through `MainActivity` and `ShifterNavHost` (#612) | no ViewModel: `NotificationEngine` (#614) formats the inbox (one `NotificationFormat` per kind) and runs the `TimedCheck`s (`OpenSpots` #608, `MissedCheckIn` #611), skipping the kinds turned off in Settings | NotificationInbox, User (the choices, #619), Event and Mission (`OpenSpots`), MembershipRequest, Event, Team, Mission, CheckIn and User (`MissedCheckIn`: the events the manager was accepted to, their teams' missions, the check-ins, the volunteers' names), Clock | running from `MainActivity` (#614); the contract (#613, PR #634), the inbox read from Firestore (#616, PR #723), `OpenSpots` (#608, PR #660), the tap that opens its screen (#612, PRs #724 and #732), the permission (#614, PR #763), the engine (#614, PR #760), opening a day and a team (#612, PR #774) and `TeamChangedFormat`, registered in the engine (#599, PR #757), the writers that fill a manager's inbox on a team change (#599, PR #832), `MissedCheckIn` (#611, PR #754), the mission notifications (#586, PRs #768 and #769), the announcements (#33, PR #778) and the decided applications (#603, PR #815), done |

### Project foundations

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 90}}}%%
flowchart TB
  refused["Refused changes<br>(Snackbar of the app)"]:::fW
  pending["Changes waiting<br>(pill on the event tabs)"]:::fW
  auth["Auth"]:::auth
  refusedwrites["RefusedWrites<br>(in memory)"]:::refusedwrites
  pendingwrites["PendingWrites"]:::pendingwrites
  refused --> refusedwrites
  refused --> auth
  pending --> pendingwrites
  linkStyle 0 stroke:#9f1239,stroke-width:1.6px
  linkStyle 1 stroke:#3b7dd8,stroke-width:1.6px
  linkStyle 2 stroke:#4d7c0f,stroke-width:1.6px
  classDef fW fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,color:#1f2328
  classDef fM fill:#ffffff,stroke:#1f2328,stroke-width:1.5px,stroke-dasharray:6 4,color:#1f2328
  classDef fP fill:#ffffff,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef auth fill:#cfe2fb,stroke:#3b7dd8,stroke-width:1.5px,color:#1f2328
  classDef refusedwrites fill:#fbd3df,stroke:#9f1239,stroke-width:1.5px,color:#1f2328
  classDef pendingwrites fill:#e3f1cc,stroke:#4d7c0f,stroke-width:1.5px,color:#1f2328
```

| Feature | Screens | ViewModel | Repositories used | State |
|---|---|---|---|---|
| Refused changes | no screen of its own: a Snackbar at the root of the app, above whatever screen is open, that names the change the backend refused after the app said it was kept on the phone (#1058) | `RefusedWritesViewModel`, built in `ShifterNavHost`, which tells the refusals one at a time, oldest first, and forgets them once the user signs out | RefusedWrites, filled by the Mission, Team, Shift and CheckIn repositories; Auth (`authState`, to forget them at sign-out) | wired; the refusals collected (#1058, PR #1070), told (#1058, PR #1126), and a manager's manual check-in among them (#391, PR #1200) |
| Changes waiting | no screen of its own: a pill on the event tabs, saying that changes made on this phone wait to be sent, then that they were sent (#1109) | `PendingWritesViewModel`, built in `ShifterNavHost`, which asks only while the event tabs are shown, and gives way to the Snackbar of a refused change | PendingWrites | wired (#1109, PR #1216) |

`User` stands for public profiles: other users' names are read from `publicProfiles/{uid}`, never
from `users/{uid}`, which only its owner reads. The user's own profile also holds their mode and
their consent to share their position.

## Domain layer

Empty for now: no use case sits between the ViewModels and the repositories, so each ViewModel
calls its repositories directly.

Sprint 7 added pure rules in `model/`, plain Kotlin functions with no repository: the slots of the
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

Deleting an event (#170) is the same kind, and stays in the data layer too:
`FirestoreEventRepository.deleteEvent` (#800, PR #912) deletes each team through
`TeamRepository.deleteTeam`, then what belongs to the event, the event last. So
`FirestoreEventRepository` takes a `TeamRepository`: the first repository built on another one,
through its interface. No use case is planned for it.

## Data layer

Where each repository keeps its data. An arrow between two repositories means the first one uses
the second. `Clock` has no backend: it is the device's time, behind an interface the tests
replace.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 80}}}%%
flowchart TB
  auth["Auth"]:::auth
  event["Event"]:::event
  eventcover["EventCover"]:::eventcover
  team["Team"]:::team
  mission["Mission"]:::mission
  checkin["CheckIn"]:::checkin
  membership["Membership<br>Request"]:::membership
  user["User +<br>publicProfiles"]:::user
  chat["Chat"]:::chat
  livelocation["LiveLocation"]:::livelocation
  shift["Shift"]:::shift
  inbox["Notification<br>Inbox"]:::inbox
  report["Report"]:::report
  block["Block"]:::block
  readmarker["ReadMarker"]:::readmarker
  theme["Theme"]:::theme
  synctime["SyncTime"]:::synctime
  refusedwrites["RefusedWrites<br>(in memory)"]:::refusedwrites
  pendingwrites["PendingWrites"]:::pendingwrites
  connectivity["Connectivity"]:::connectivity
  location["LocationProvider"]:::location
  qrscanner["QrScanner"]:::qrscanner
  qrcode["QrCodeGenerator<br>(QR drawing, UI only)"]:::clock
  fbauth["Firebase Auth"]:::backend
  firestore["Cloud Firestore<br>(rules in firestore.rules)"]:::backend
  datastore["DataStore<br>(on the phone)"]:::backend
  prefs["SharedPreferences<br>(on the phone)"]:::backend
  gps["FusedLocationProvider<br>(GPS)"]:::device
  camera["CameraX + ML Kit<br>(camera)"]:::device
  zxing["ZXing core<br>(on the device)"]:::device
  network["ConnectivityManager<br>(network)"]:::device
  auth --> fbauth
  event -- "deletes its teams through" --> team
  event & eventcover & team & mission & checkin & membership & user & chat & livelocation & shift & inbox & block & report --> firestore
  readmarker & synctime --> datastore
  pendingwrites -- "waits on its queue" --> firestore
  mission & team & shift & checkin --> refusedwrites
  team & mission & shift & chat & livelocation & eventcover --> connectivity
  connectivity --> network
  theme --> prefs
  location --> gps
  qrscanner --> camera
  qrcode --> zxing
  classDef backend fill:#fff4c2,stroke:#c9a227,stroke-width:1.5px,color:#1f2328
  classDef backendP fill:#fff4c2,stroke:#9aa0a6,stroke-width:1.3px,stroke-dasharray:3 3,color:#5f6368
  classDef device fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef auth fill:#cfe2fb,stroke:#3b7dd8,stroke-width:1.5px,color:#1f2328
  classDef event fill:#fbe0b8,stroke:#d98a1c,stroke-width:1.5px,color:#1f2328
  classDef eventcover fill:#f5d7ec,stroke:#b03a8c,stroke-width:1.5px,color:#1f2328
  classDef team fill:#c8f0cf,stroke:#2f9e47,stroke-width:1.5px,color:#1f2328
  classDef mission fill:#ddd5fb,stroke:#7b5cd6,stroke-width:1.5px,color:#1f2328
  classDef checkin fill:#fbd0e1,stroke:#d6457a,stroke-width:1.5px,color:#1f2328
  classDef membership fill:#f9d2d2,stroke:#d0473f,stroke-width:1.5px,color:#1f2328
  classDef user fill:#c9f0ea,stroke:#1f9e8f,stroke-width:1.5px,color:#1f2328
  classDef chat fill:#eedfd2,stroke:#8a5a3c,stroke-width:1.5px,color:#1f2328
  classDef livelocation fill:#eef1c8,stroke:#8a9a1c,stroke-width:1.5px,color:#1f2328
  classDef shift fill:#fde4c8,stroke:#e0781f,stroke-width:1.5px,color:#1f2328
  classDef inbox fill:#d9e2fc,stroke:#4060c8,stroke-width:1.5px,color:#1f2328
  classDef report fill:#fde3e3,stroke:#c97a7a,stroke-width:1.5px,color:#1f2328
  classDef block fill:#dcf5f8,stroke:#4aa8b8,stroke-width:1.5px,color:#1f2328
  classDef readmarker fill:#efdcf7,stroke:#a35cc4,stroke-width:1.5px,color:#1f2328
  classDef theme fill:#dde6ec,stroke:#4f7f99,stroke-width:1.5px,color:#1f2328
  classDef synctime fill:#d4e9f7,stroke:#0369a1,stroke-width:1.5px,color:#1f2328
  classDef refusedwrites fill:#fbd3df,stroke:#9f1239,stroke-width:1.5px,color:#1f2328
  classDef pendingwrites fill:#e3f1cc,stroke:#4d7c0f,stroke-width:1.5px,color:#1f2328
  classDef connectivity fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef location fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef qrscanner fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
  classDef clock fill:#e8eaed,stroke:#6b7280,stroke-width:1.5px,color:#1f2328
```

| Repository | Firebase implementation | Backend |
|---|---|---|
| `AuthRepository` | `AuthRepositoryFirebase` | Firebase Auth (Google Sign-In) |
| `UserRepository` | `UserRepositoryFirestore` | Firestore `users` (private profile, with the notification choices, #619, and the version of the terms accepted, #684), `publicProfiles` (name others see), with the deletion tombstone it carries (#688, #689); `deleteAccountData` writes that tombstone, deletes the private profile and creates the `deletionRequests` queue entry in one batch (#689, PR #852); `hasCachedDeletionTombstone` reads it from the Firestore cache alone, so a deletion this device has seen keeps the account out offline (#690, PR #1007) |
| `EventRepository` | `FirestoreEventRepository` | Firestore `events`; deleting an event with everything under it (#170): its rules (#799, PR #835) and `deleteEvent` (#800, PR #912) done, each team through `TeamRepository`; the deleted-event notices of its members, `users/{uid}/deletedEvents` (#802): `deleteEvent` writes them, `getDeletedEvents` and `removeDeletedEvent` used by My events (PR #1230), and `removeAllDeletedEvents` for an account deletion (PR #1099) |
| `EventCoverRepository` (#1011) | `FirestoreEventCoverRepository` (#1011, PR #1013) | Firestore `events/{id}/cover/image`: the event's cover photo, a JPEG of at most 700 KB, uploaded by its organizer while creating the event (#921); `getCover` reads the server, or Firestore's cache offline. It first lived in Cloud Storage (#920, PR #996); deleting it with its event or account done (#923, PR #1035) |
| `TeamRepository` | `FirestoreTeamRepository` | Firestore `events/{id}/teams`; `addMember` and `removeMember` are transactions that also write the manager's notification (#599, PR #832). Each team has a public card, `events/{id}/publicTeams/{id}`, with only its name, description and icon, written in the same batch as the team, and `ensurePublicCards` writes the ones missing (#474, PR #989); candidates read the cards through `getTeamChoices`, while the teams themselves are read only by the event's organizer and participants and the team's manager and members (#474, PR #998) |
| `MissionRepository` | `FirestoreMissionRepository` | Firestore `events/{id}/missions`; for an account deletion, `assignedMissionEvents` reads from the server the events a uid is assigned a mission in, and `leaveAssignedMissions` takes them out of each mission that records nothing of them, one transaction per mission (#689, PR #871) |
| `MembershipRequestRepository` | `MembershipRequestRepositoryFirestore` | Firestore `events/{id}/membershipRequests`, `eventParticipants`; an event's requests read once (`getMembershipRequestsByEId`) or followed (`observeMembershipRequestsByEId`, #738, PR #863), and a volunteer's own requests followed (`observeMembershipRequestsByUId`, #739, PR #961); `accept`, `reject`, `withdraw` and `moveToTeam` are transactions that also write the manager's notification (#599, PR #832), which `withdraw(notifyManager = false)` skips for an account deletion (#689); `leaveEveryEvent` takes such an account out of every event it is still part of, one commit each and telling nobody (#689, PR #871) |
| `CheckInRepository` | `FirestoreCheckInRepository` | Firestore `events/{id}/missions/{id}/checkIns` |
| `ChatRepository` | `FirestoreChatRepository` | Firestore `events/{id}/teams/{id}/messages`, with the general (#425) and admin (#426) channels and announcements (#428) |
| `LiveLocationRepository` | `FirestoreLiveLocationRepository` | Firestore, under each team of the event, and under its staff channel for the organizer's own position, who belongs to no team (#889, PR #983) |
| `ShiftRepository` (#592, PR #711) | `FirestoreShiftRepository` (#593, PRs #725 and #762) | Firestore `events/{id}/shifts`: the 2 h slots an organizer opens, read once (`getShifts`) or followed (`observeShifts`); applying adds the volunteer to the slots they chose (#594). Each shift has a public slot, `events/{id}/publicShifts/{id}`, with only its start and end, written and deleted with it, which candidates read through `getShiftSlots` (#474, PR #1006); the shifts themselves, with who chose them, are read only by the event's organizer, its participants and the volunteers each lists (#474, PR #1020) |
| `NotificationInbox` (#613, PR #634) | `FirestoreNotificationInbox` (#616, PR #723) | Firestore `users/{uid}/notifications`: the notifications waiting for their recipient's phone; `deleteAll` empties it for an account deletion, server-confirmed (#689, PR #852) |
| `ReportRepository` (#692, PR #810) | `FirestoreReportRepository` (#692, PR #857) | Firestore `events/{id}/reports`: a chat message reported, copied as it was sent, with its reason; only the event's organizer reads them, and handling a report deletes it |
| `BlockRepository` (#692, PR #803) | `FirestoreBlockRepository` (#692, PR #803) | Firestore `users/{uid}/blockedUsers`: the people a user blocked, read by that user only; `deleteAll` empties it for an account deletion, server-confirmed (#689, PR #852) |
| `ReadMarkerRepository` (#704, PR #826) | `DataStoreReadMarkerRepository` (#704, PR #826) | On the phone, not Firebase: how far the user read each channel |
| `ThemeRepository` (#1081, PR #1116) | `SharedPreferencesThemeRepository` (#1081, PR #1116) | On the phone, not Firebase: the theme the app draws itself in, which belongs to the device rather than to the account; read once, when it is built, so the first frame has it |
| `SyncTimeRepository` (#1055, PR #1069) | `DataStoreSyncTimeRepository` (#1055, PR #1069) | On the phone, not Firebase: when My Events and each event were last known to be up to date, per user, so a screen offline says how old its data is; `AccountLocalData` forgets an account's times with its other local data |
| `PendingWrites` (#1109, PR #1216) | `FirestorePendingWrites` (#1109, PR #1216) | Firestore's own queue of offline writes, through `waitForPendingWrites`, so every write of every repository counts without any of them reporting it |
| `RefusedWrites` (#1058, PR #1070) | none: a plain class, one instance for the process, built by `RepositoryProviderFactory` and given to the repositories that report into it | In memory only: the writes the backend refused after they were answered `Saved.pending`, until the user is told |
| `Connectivity` (#992) | `AndroidConnectivity` | Android's `ConnectivityManager`, not Firebase: whether the phone is known to be offline; the same instance reaches the repositories and, through `RepositoryProvider`, the People ViewModels (#1107, PR #1205) |
| `LocationProvider` | `FusedLocationProvider` | Device GPS (Fused Location), not Firebase |
| `QrScanner` (#508) | `CameraQrScanner`: CameraX, with ML Kit barcode scanning (model bundled) | Device camera, not Firebase |
| `MinuteClock` (#518), drawn as Clock | `DeviceMinuteClock`, ticks every minute | Device time, not Firebase |
| `QrCodeGenerator` (#507, PR #535) | `ZxingQrCodeGenerator` (ZXing core) | On the device, not Firebase |

`LocationProvider` is a sensor behind an interface, as `AGENTS.md` asks, so tests pass a fake
position. `QrScanner` (#508) does the same for the camera, with a `FakeQrScanner`, and `Clock`
(#518) for the time, so the now cards and today's missions are tested with a fake clock.
`QrCodeGenerator` (#507) turns a join code into the modules of a QR code, with ZXing kept inside
`model/qr/`. Only the `QrCodeImage` component uses it, taking it as a parameter
(`ZxingQrCodeGenerator` by default) so tests pass a fake: no ViewModel depends on it, so it is
only drawn in the data layer, and it is not in `RepositoryProvider`.

The slot rules of the shifts (`model/shift/ShiftSlots.kt`, #592) are plain functions, not a
repository: the 12 slots of a day, each from an even hour to the next one on the clock, and the id
of a shift, taken from its start. They take the zone as a parameter, the phone's, like `eventDays`.
`ShiftRepository` is read by the organizer's Shifts (#596), Join event (#600), My events (#601),
Create event (#1157) and the schedule proposal (#607). The volunteers' choices are written by
`MembershipRequestRepository`, in the transaction of the request (#594).

`AssigneeCandidates` (`model/mission/`) finds who may be assigned to a team's mission, with
their shifts: it reads `MembershipRequestRepository`, `TeamRepository`, `ShiftRepository` and
`UserRepository`, so it is not a repository and is not drawn; the features that use it have their
arrows to those repositories. `RepositoryProviderFactory` builds its one implementation,
`RepositoryAssigneeCandidates`, from those same four repositories, and `RepositoryProvider`
holds it, so the mission form, the Overview and the schedule proposal share it instead of
`ShifterNavHost` building one per screen (#1164, PR #1173).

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
#617); and the `send` of an announcement (#618). Nobody writes in their own inbox. The six writers
of a team change do it in a transaction (#599, PR #832), reading the event's title and the
volunteer's name before opening it, and tell nothing when the team has no manager or no name to
show by; a withdrawal can skip its notification (`notifyManager = false`), which the account
deletion (#689) uses so that it does not name what it is removing in a manager's inbox. The inbox
holds data, not text: the recipient's phone writes the text. `NotificationEngine` (#614) reads the
pending notifications through `FirestoreNotificationInbox` (#616), formats them, runs the
`TimedCheck`s, which the phone computes from the time, shows them with `AndroidNotifier`, then
deletes them. It follows the inbox while the app is open, and WorkManager runs it every 15 minutes
when the app is closed; `SeenStore`, in SharedPreferences, keeps a timed check from showing twice.
The engine is not a ViewModel, but it is drawn as the Notifications box, since notifications are a
feature of their own.

Reports and blocks (#692) answer Google Play's rules for apps where users talk to each other. A
report goes to the organizer of its event, who handles it from People (#694); a block hides the
author's messages in every channel of the person who blocked them, who alone can read whom they
blocked. `BlockRepository` is delivered by #803; `ReportRepository` and its rules by #810, and its
implementation `FirestoreReportRepository` by #857. Blocking from the chat (#869) and the list of
the people blocked in Settings (#870) are wired, as are reporting from the chat (#693, PR #942) and
the organizer's Reports tab with Dismiss (#694, PRs #971 and #982), and deleting the message and
removing its author from the event, from that tab (#694, PR #1001). A handled report is deleted, as the
privacy policy keeps a report about someone only until it is handled. Only a message can be
reported for now.

Deleting an account (#685) touches data owned by several repositories. The policy is decided in
#688 and approved in #795. The **rules** are all in (#827, #851, #871), and the repositories now
delete what the account owns of itself (#689 PR 2) and take it out of its events (#689 PR 4, PR
#871): `UserRepository.deleteAccountData` starts the deletion, `NotificationInbox.deleteAll` empties
the inbox, `BlockRepository.deleteAll` the block list,
`EventRepository.removeAllDeletedEvents` the deleted-event notices (#802, PR #1099),
`MembershipRequestRepository.leaveEveryEvent` the events and
`MissionRepository.leaveAssignedMissions` the missions that record nothing of them.
`AccountDeletion` runs them in the order the rules need (#689 PR 5, PR #932), and a deletion already
started is finished from `FinishDeletionScreen` (#690, PR #1007). **The Settings row starts one**
(#690, PR #1021), behind a confirmation that says what goes and what stays, and only once the
user has deleted the events they organize. The administrative cleanup (#817) is still to come.

| Data | What deleting the account does |
|---|---|
| private profile, Firebase Auth account, inbox, block list, deleted-event notices, live positions, local data | deleted |
| applications, team memberships, manager responsibilities, event participation, shift choices, assignments to open missions with no check-in | the uid removed |
| public profile | kept as a tombstone, named "Deleted user" |
| chat messages, completed missions, missions with a check-in and their attendance | kept, pseudonymous: they still carry the former uid |
| reports made by them | kept until the event is deleted |
| reports about them | kept while open, removed once handled and no longer needed; evidence of a serious incident kept apart, with restricted access |
| the events they organize | nothing: the deletion is refused while they own one |

**An organizer deletes their events first** (#801), or the association does at their written request ([[Account deletion requests]], #691). The check reads
the server, never the cache, and it is a precondition, not a lock: the rules cannot run a query, so
nothing promises that no event is created in the same instant. A rule refuses a new event from a
user being deleted once the deletion is irreversible (below). An event that slipped through before
that is **flagged for a maintainer to resolve**, never deleted automatically: it may already have
volunteers, and deleting an event is the organizer's decision, not the cleanup's.

**The deletion state is a tombstone**, not the absence of the private profile:
`publicProfiles/{uid}` gains `deleted: true` and the name "Deleted user". The owner may recreate
`users/{uid}`, so a permission keyed on its absence could be given up and taken back, while a
tombstone cannot be undone. It is written in **one atomic batch of three writes** — delete
`users/{uid}`, write the tombstone, create `deletionRequests/{uid}` — which the rules make
mutually dependent, so none of the three can happen without the other two.
`UserRepository.deleteAccountData` commits it. That batch is the point of no return: before it the
user may cancel and nothing is deleted; after it, only resume. Offline it does not return, and the
commit is already in Firestore's persisted queue when the wait starts, so a caller that times out
must treat the deletion as **possibly committed**, never as not started.

**The phone marks the deletion before anything irreversible** (#690, PR #1007).
`AccountLocalData` keeps those marks and clears what an account leaves on the device, its
notifications, its chat read markers and the tutorials it has seen (#748). Firestore's own cache is
marked for later: `FirestoreCacheCleanup` clears it at the next launch where no account can lose a
queued write (#999, PR #1207). The mark is dropped only once the Firebase account is gone, so a
deletion the process died in the middle of is found again at the next launch, and the launch,
sign-in and mode screens refuse the account until it is finished.

**The sweeps confirm with the server.** `NotificationInbox.deleteAll` and
`BlockRepository.deleteAll` share `model/firestore/deleteAllOnServer`: it settles the writes this
device has not had confirmed, reads the collection from the server and awaits every batch delete, so
a refusal fails the call instead of being logged, as `remove` and `unblock` let it. Settling first
matters because `Source.SERVER` still compensates latency: an unconfirmed delete would otherwise
hide a document the backend still holds and puts back when it refuses that delete. Each sweep
empties what it saw; anything written during or after it is for the cleanup. The deleted-event
notices of #802 are swept by `EventRepository.removeAllDeletedEvents` (PR #1099), listed above.

**Leaving the events is one commit each** (#689 PR 4, PR #871).
`MembershipRequestRepository.leaveEveryEvent` deletes, per event, the request whatever its status,
the participants, every team of the event the uid is in or manages, the positions shared with those
teams, their chosen shifts and `managers/{uid}` — deleted whole here, not `arrayRemove`d, which also
clears the empty entry #817 would otherwise find, and any second team of the event the uid manages.
The request is what a later run finds the event by, and a team may only be left once that request is
gone, so splitting the work would delete the anchor first and leave the rest unreachable.
`MissionRepository.assignedMissionEvents` is read **before**, since an organizer can assign a uid
that never applied, and `leaveAssignedMissions` runs **after**: creating a check-in needs the
volunteer to still be a participant, so an assignment kept for its attendance then grants no write
at all. Each mission is read again in its own transaction, with the check-in that would preserve it,
so one completed, past its end or checked in to meanwhile keeps its assignee. Nothing is notified:
the withdrawal runs with `notifyManager = false`. Every event and every mission is tried and the
first refusal reported once they all have been, so a run that was only interrupted is finished by
the next one, while one the backend keeps refusing fails alone. One commit holds 500 writes, which
leaves room for three teams of an event with the 490 shifts the rules allow; over that it is refused
and nothing of that event is written.

The **rule changes** of #689 are in. The deletion state itself (#827): those three writes, each
conditioned on the others; the state never cleared and the private profile never recreated; no new
event and no new application from a user being deleted. And the event side (#851): for that user
alone, the right to delete their own rejected application, their manager index entry, and their
assignment to a mission that is still open, not yet over and recording no check-in by them — what a
user being deleted needs to clean up after themselves. #871 adds the last of them: that user may
take itself off an event's participants, and write that list empty where the event has none, since a
mission assignment reaches it without a request. The next list must be the stored one minus that uid
and nothing else — `arrayRemove` computes it on the server, so the roster stays unreadable — and
taking out nothing is allowed, so an event never joined, or a sweep running again, is not refused. A
modified client gains each of them as soon as the rules are deployed, before any repository uses
them. Deleting a manager index entry leaves the team it named still pointing at the deleted uid, and
an organizer reorganising teams later recreates the entry empty, which grants nothing: both are
residue for the cleanup (#817).

**An interrupted deletion is resumed, never undone.** It spans several events and cannot be one
transaction, so every step after the batch is either discoverable from the server or atomic, and
trying again finishes it. The Firebase Auth account is deleted **last**: once it is gone, signing
in again gives a new uid and the deletion can no longer be resumed. A user who signs in meanwhile,
on this device or another, is recognised by the tombstone and asked to finish (#690).

**The administrative cleanup (#817) is required for a complete deletion**; only automating it
(#819) is left open. What the rules guarantee is narrow: a user being deleted cannot undo the
deletion state, recreate their private profile, create an event or apply to one. They do **not**
stop every write that user can still make — until their Firebase account is gone they remain a
participant of each event not yet processed, and can still write there from another device — and
they do not stop what other people write about them: an assignment to a mission, a notification
dropped in their inbox, a deleted-event notice, a block, a report. Some data is reachable by
nobody at all, such as a position left under a deleted team.

So a maintainer runs an Admin SDK script, within 30 days, over the `deletionRequests` queue: it
reads the queue as a list of leads rather than as permission, re-checks the tombstone and every
ownership relation before writing, finishes a deletion the app abandoned, and removes the
references the client could not — filtering them exactly as the rules do, so the attendance and
the reports the policy keeps are not swept away with the rest. **A late write must be either
prevented or caught by a later pass**: one pass does not prove that nothing comes back, since a
write landing after it leaves residue again. The script is therefore repeatable and the queue
entry is kept until a pass finds nothing left to do.

Deleting an event (#170): the organizer deletes it from its overview (#801), and `EventRepository`
removes everything under it (#800). Its rules (#799, PR #835) refuse every write under an event
marked `deleting`, except those of the deletion itself, and let the event go only once marked. The members of an upcoming or ongoing event keep a
deleted-event notice in their own space, `users/{uid}/deletedEvents`, which My events shows until
the event's end (#802); deleting an account removes these notices with the user's other data (#689).

`ReadMarkerRepository` (#704, PR #826) is the app's first local store: how far the user read each
channel, in DataStore on the phone, since nobody else needs it. `RepositoryProviderFactory` builds
it with `DataStoreReadMarkerRepository.of(context)`, and the channel list counts the unread messages from it (#707, PR #1017); the chat will mark a channel read once it is seen (#705).

`TutorialProgress` (#748, PR #1033) keeps the modes whose tutorial has opened, so each opens by
itself once. It is in SharedPreferences on the phone, one file per account, so it works offline and
needs no Firestore field or rule; an account that chooses the mode again on another phone sees its
tutorial there again. It is a plain class, not a repository: `MainActivity` builds it and passes it
to `ShifterNavHost`, with no ViewModel in between, so it is not drawn.

Encrypting the messages (#407) will add a component next to `ChatRepository`; it is drawn once
the issue has decided who holds the keys.

`RepositoryProviderFactory` builds the Firestore implementations once, in `MainActivity`, and
puts them in a `RepositoryProvider`. `ShifterNavHost` takes each ViewModel's repositories out of
it and passes them to the ViewModel's factory, so a ViewModel never sees Firebase and tests can
pass fakes instead.

Offline writes never hang (#181). Firestore keeps a `set`, `update`, `delete` or batch on the
phone until the server has it, so awaiting the write would never return offline. The writes of the
missions, teams, shifts and a mission's completion wait for the server at most
`WRITE_CONFIRMATION_TIMEOUT`, 10 s (`confirmedWithin`, `model/firestore/WriteConfirmation.kt`),
then answer a `Saved<T>` (`model/Saved.kt`) whose `pending` says the write is kept on the phone and
goes out once back online (PRs #948, #1003, #1005). The caller treats it as done, and the screens
label what is not synced yet from `metadata.hasPendingWrites()` (`Mission.pending`, `Team.pending`,
PR #949). A new mission or team gets its id from the form, so a retry rewrites the same document
rather than adding a second one. A write the backend refuses on reconnection is rolled back from
the cache and the listeners show it. The Mission, Team, Shift and CheckIn repositories also report
it to `RefusedWrites` (#1058, PR #1070; a manual check-in, #391, PR #1200), and
`RefusedWritesViewModel` names it in a Snackbar at the root of the app, on whatever screen is open,
as the refusal can come once the screen of the change is closed (PR #1126). While changes wait to
be sent, a pill on the event tabs says so, read from Firestore's queue through `PendingWrites`
(#1109, PR #1216). Transactions and server reads cannot be queued: saving a generated schedule and
deleting a team say they need a connection instead of failing with a generic error (PR #950).
Assigning volunteers from the Overview is no longer one of them: it reads the mission, from the
cache offline, then writes the assignees and their notifications in one batch (#1077, PR #1098).
The People actions, which stay transactions, check `Connectivity` first and say at once that they
need a connection when the phone is known to be offline (#1107, PR #1205).

Each screen that shows the essentials offline says how old they are: My Events, the Organizer and
manager Overviews and the Planning pass each read to a `SyncTracker` (`model/sync/`), which marks
the time in `SyncTimeRepository` on a read from the server, and on the first read from the cache
after one, when the connection was lost (#1055, PRs #1069, #1085 and #1188).

Accepting a request writes, in one transaction (#599, PR #832), the request's status, the event's
participants and the requested team's members, so the three always agree; the security rules check
it. It reads the request first, so an acceptance no longer lands offline.

The collections, their fields and the security rules are described in
[`docs/firestore-schema.md`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md).

## Updating the diagrams

- **At the start of each sprint, the Scrum Master** draws what the sprint's issues plan, in grey
  and updates the tables above with the issue numbers, so the sprint can rely on it.
- **Once the PR that delivers a planned item is merged**, its author turns its grey box and
  arrows dashed or solid, and links the wiki commit in a comment on the PR. They do the same when
  a merged PR adds a feature nobody planned, or wires a screen in `ShifterNavHost.kt`.

The diagrams are Mermaid blocks written in this page, which GitHub draws: there is no image to
export. Edit the page in the web editor, whose Preview shows the drawing, or in a clone of the wiki
(`git clone https://github.com/Shifter-Swent/shifter.wiki.git`). To see a block while you edit it,
paste it into https://mermaid.live.

In a block:

- a box is a line `id["Label"]:::class`. A feature takes `fW` (wired), `fM` (on `main`, no
  route) or `fP` (planned); a repository takes its own class (`event`, `team`, ...), defined at
  the end of the block with its colors;
- an arrow is `feature --> repository` when wired, `feature -.-> repository` otherwise;
- each arrow has a `linkStyle N` line, where N is its rank among the arrows of the block, from 0:
  the repository's color, plus `stroke-dasharray:6 4` when dashed, or grey `#9aa0a6` with
  `stroke-dasharray:2 4` when planned.

Turning a planned arrow solid only changes its line and its `linkStyle`. Add a new arrow after the
last one, with the next number; when you remove one, renumber the `linkStyle` lines after it.

What to draw:

- one box per feature on `main` or planned in the current sprint, and nothing further ahead, in
  the diagram of its epic;
- an arrow from a feature to each repository its ViewModel takes, in the repository's color;
- solid once the screen has a route in `ShifterNavHost.kt`, dashed before, grey dotted while
  planned;
- nothing else: details and issue numbers go in the tables.

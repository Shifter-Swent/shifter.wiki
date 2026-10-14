# Architecture

Shifter follows MVVM: Compose screens and their ViewModels form the UI layer, and they only talk
to repository interfaces in the data layer. Firebase is only used behind those interfaces.

This diagram shows what is on `main` today, not what is planned.

![Architecture diagram](images/architecture.png)

Each arrow means "the ViewModel of this feature depends on this repository".

- **Solid arrow**: the screen is built with its ViewModel in `ShifterNavHost`, so it uses the
  repository in the app.
- **Dashed arrow**: the ViewModel and its tests exist, but the navigation still shows the
  stateless screen with an empty state ("No repositories are wired yet").
- **Dashed box**: a ViewModel without a screen yet.

When a screen gets wired in `ShifterNavHost`, turn its dashed arrows into solid ones.

## UI layer

| Feature | Screens | ViewModel | Repositories used | Wired |
|---|---|---|---|---|
| Sign in | `SignInScreen` | `SignInViewModel` | Auth, User | yes |
| Settings | `SettingsScreen` | `SettingsViewModel` | Auth | yes |
| Create event | `CreateEventScreen`, `EventCreatedScreen` | `CreateEventViewModel`, `EventCreatedViewModel` | Event | no |
| My events | `OrgaEventsScreen`, `StaffEventsScreen` | `MyEventsViewModel`, `StaffEventsViewModel` (fed by `OrganizerEventsLoader`, `StaffEventsLoader`, `MembershipEventWithdrawer`) | Event, MembershipRequest | yes |
| Join event | `JoinEventScreen` | `JoinEventViewModel` | Event, MembershipRequest | yes |
| Create team | none yet | `CreateTeamViewModel` | Event, Team | no screen |
| Add mission | `AddMissionScreen` | `AddMissionViewModel` | Event, Team, Mission | no |
| People | `PeopleScreen` | `MembershipRequestVM` | MembershipRequest, User | no |

## Domain layer

Empty for now: no use case is shared between ViewModels yet.

## Data layer

| Repository | Firebase implementation | Backend |
|---|---|---|
| `AuthRepository` | `AuthRepositoryFirebase` | Firebase Auth (Google Sign-In) |
| `UserRepository` | `UserRepositoryFirestore` | Firestore `users` |
| `EventRepository` | `FirestoreEventRepository` | Firestore `events` |
| `TeamRepository` | `FirestoreTeamRepository` | Firestore `events/{id}/teams` |
| `MissionRepository` | `FirestoreMissionRepository` | Firestore `events/{id}/missions` |
| `MembershipRequestRepository` | `MembershipRequestRepositoryFirestore` | Firestore `events/{id}/membershipRequests`, `eventParticipants` |

`RepositoryProviderFactory` builds the Firestore implementations once, in `MainActivity`, and
puts them in a `RepositoryProvider`. `ShifterNavHost` takes each ViewModel's repositories out of
it and passes them to the ViewModel's factory, so a ViewModel never sees Firebase and tests can
pass fakes instead.

The collections and their fields are described in
[`docs/firestore-schema.md`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md).

## Updating the diagram

Update it in the same PR that adds a feature or wires a screen in `ShifterNavHost.kt`.

The PNG embeds its Excalidraw scene, so it is its own source: everything happens in the browser.

1. Save the image of this page (right click, save image).
2. Drag it into https://excalidraw.com: the diagram opens, editable.
3. Change the boxes and arrows, then export as PNG with **Embed scene** checked.
4. Edit this page, delete the image line, and drag the new PNG into the editor: GitHub uploads it
   and inserts the link.
5. Update the tables above, then save the page.

What to draw:

- one box per feature merged on `main`, and only those: nothing planned;
- an arrow from a feature to each repository its ViewModel takes;
- solid once the screen is built with its ViewModel in `ShifterNavHost.kt`, dashed before.

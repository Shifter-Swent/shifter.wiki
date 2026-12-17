# Hard parts

This page is the short version of the parts of Shifter that are hard to get right. Each section says why the part is hard, what we chose, and where to read more. The details live in the code's KDoc and in [`docs/firestore-schema.md`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md); this page only points to them.

New here? Start with "Your first contribution" in the [README](https://github.com/Shifter-Swent/shifter#your-first-contribution), then the [[Architecture]] page.

## Contents

- [Offline writes and their confirmation](#offline-writes-and-their-confirmation)
- [The GPS check-in](#the-gps-check-in)
- [Sharing the live location, and when it stops](#sharing-the-live-location-and-when-it-stops)
- [The schedule proposal](#the-schedule-proposal)
- [Deleting an account, and deleting an event](#deleting-an-account-and-deleting-an-event)
- [The notifications](#the-notifications)
- [Why the source folders and the packages differ](#why-the-source-folders-and-the-packages-differ)

## Offline writes and their confirmation

**Why it is hard.**
- Volunteers and managers work on site, often without network.
- Firestore keeps a write on the phone and sends it once back online. But awaiting a `set`, `update` or batch offline never returns: it only completes once the server has the write.
- A write the rules refuse at reconnection is silently rolled back from the cache.

**What we do.**
- **A write that must work offline is a `set`, `update` or `WriteBatch`, never a transaction.** A transaction needs the network. The few transactions left, as in `MembershipRequestRepositoryFirestore`, are where atomicity matters more.
- **The repositories that support it wait for the confirmation for a bounded time** (`WRITE_CONFIRMATION_TIMEOUT`, 10 s), with `Task.confirmedWithin` in [`model/firestore/WriteConfirmation.kt`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/firestore/WriteConfirmation.kt):
  - Today: the chat, the live location, the missions, the shifts, the teams and the event cover. The other repositories do not use this bound.
  - `true`: the server confirmed the write;
  - `false`: the write is queued, which is **saved, not failed**, and must not be sent again; when `Connectivity` knows the phone is offline, that answer comes at once rather than after the bound (#992);
  - a refusal in time still throws.
- **What the caller gets back is a [`Saved<T>`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/Saved.kt)`(value, pending)`**, and a listener marks a document `pending` from `metadata.hasPendingWrites()`. The screens show such a write as waiting to sync.
- **A refusal after the wait is not lost.** `confirmedOrReported` reports it to [`RefusedWrites`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/RefusedWrites.kt), one list for the process, which the screens read to tell the user it was not saved after all (#1058).
- **A replayed write lands in the same place.** A write that must be idempotent is keyed by a natural id (`checkIns/{uid}`, `membershipRequests/{uid}`) and uses field updates or `arrayUnion`/`arrayRemove`.
- **What the app reads offline comes from the cache.** It is wrapped in [`Synced<T>`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/Synced.kt)`(value, fromCache)`, so a screen can say the data may be out of date.

**Read more.**
- What each write does offline, and what happens when two people change the same data: the table "Offline writes and conflicts" of the schema (added by [#1171](https://github.com/Shifter-Swent/shifter/pull/1171)).
- The rules of `AGENTS.md`, "Offline and sync".

## The GPS check-in

**Why it is hard.**
- A volunteer must be checked in at the right place and time, also offline, with a GPS that is imprecise indoors.
- The rules cannot check a position, which comes from the client and could be forged.

**What we do.**
- **The app decides whether the volunteer may check in.** [`checkInEligibility`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/checkin/CheckInEligibility.kt) (`model/checkin/CheckInEligibility.kt`) answers `Eligible`, or why not:
  - `NO_LOCATION`: the mission has no point, so its manager checks them in by hand;
  - `TOO_EARLY` or `TOO_LATE`: the window opens 15 minutes before the start (`OPENS_BEFORE_START`) and closes at the end;
  - `NO_POSITION`: no position yet, or one less precise than 30 m (`MAX_ACCURACY_METERS`), which is ignored;
  - `TOO_FAR`: further than 50 m from the point (`RADIUS_METERS`).
- **[`AutoCheckInViewModel`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/ui/checkin/AutoCheckInViewModel.kt) (`ui/checkin/`) checks them in as soon as they are eligible**, while the screen is open, with retries and back-off when something fails.
- **The rules check what they can:**
  - one check-in per volunteer and mission, keyed by uid;
  - never changed nor deleted;
  - `checkedInAt` and `checkedInBy` set by the server and the signed-in user.
- **A check-in has two times (#341).**
  - `checkedInAt` is the server's: offline, it is the time of the sync.
  - `occurredAt` is the device's: the real arrival, which the app shows.
  - The rules bound `occurredAt` from below only, so a phone whose clock runs fast never has a queued check-in refused.
- **The manager's check-in by hand** is the fallback when GPS fails. It works offline too.

**Read more.**
- [`checkIns/{uid}`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md#eventseventidmissionsmissionidcheckinsuid) in the schema, with "Why two times".
- `CheckInFirestoreMapper`, for how a pending check-in is read with an estimated server time.

## Sharing the live location, and when it stops

**Why it is hard.**
- A volunteer's position is personal. It must be shared only while they consent, only during the event, only with the people who need it, and stop **at once** when they turn it off.

**What we do.**
- **[`LiveLocationPublisher`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/location/LiveLocationPublisher.kt) (`model/location/`) writes the position** to `events/{eventId}/teams/{teamId}/liveLocations/{uid}`:
  - one document per user and team, overwritten;
  - only while a screen collects it, so only in the foreground;
  - the organizer shares theirs under the reserved team id `staff`.
- **The rules check the consent again on every write** (`locationSharingEnabled`), so a stale `true` is refused rather than shared.
- **Turning sharing off stops the GPS before anything is written.** [`LocalSharingConsent`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/location/LocalSharingConsent.kt) forces sharing off in memory until Firestore reports the change back, so neither a fail-closed `false` nor a stale `true` can restart it in between.
- **At the event's `endAt`, the client stops starting new writes.** A write already queued offline may still land; the rules keep a read margin, and the map greys a position older than 10 minutes (`MapViewModel.STALE_AFTER`), then hides it after an hour (`HIDDEN_AFTER`).
- **Only a delete removes a position earlier:** sharing turned off, leaving the team, or the event deleted.
- **Who reads it:**
  - teammates read each other one document at a time, except someone who blocked them;
  - the manager and the organizer read the whole team.

**Read more.** [`liveLocations/{uid}`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md#eventseventidteamsteamidlivelocationsuid) in the schema, whose list of "five things, kept deliberately separate" says what becomes of a position after the event.

## The schedule proposal

**Why it is hard.**
- Filling every mission from the shifts the volunteers chose must be fair and never book anyone twice.
- It must also be the same whatever the order of the data, and safe to run again.

**What we do.**
- **[`proposeSchedule`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/schedule/ScheduleProposal.kt) (`model/schedule/ScheduleProposal.kt`) is a pure function**, tested on its own:
  - the missions are gone through by start, then by id;
  - a completed mission is skipped;
  - a started one gets nobody, but its empty spots are reported.
- **A candidate is proposed only if all of these hold:**
  - they are in the mission's team (General missions are never filled);
  - their chosen slots, merged, cover the whole mission;
  - no mission they are on, or proposed for in this run, overlaps it.
- **The candidate with the fewest hours goes first**; a tie goes to the smallest user id.
- **Nobody is ever removed**, and running it again after accepting proposes nobody new.
- **The organizer sees the proposal and accepts it in one tap.** What is left empty is listed as `unfilled`.

**Read more.** The KDoc of `proposeSchedule` and its tests.

## Deleting an account, and deleting an event

**Why it is hard.**
- We have no Cloud Functions (free plan), so the client deletes everything, and Firestore does not cascade.
- The rules must let the deletion through without opening a hole, and a deletion cut halfway must be possible to resume.

**What we do for an event (#170, #799).**
1. The organizer marks the event `deleting: true`. From then on nothing under it may change, except what its deletion needs.
2. Everything under it is deleted, reading from the server each time (`EventRepository.deleteEvent`, #800):
   - first the notice of each accepted volunteer and pending applicant, unless the event is over (#802);
   - each team, with its missions, check-ins, messages, positions and pending applications;
   - the missions left, which belong to no team by then, with their check-ins;
   - then the shifts, the channels, the reports, the requests and the managers index.
3. The event goes **last**, with its participants list (`eventParticipants`), its join code and its cover: once it is gone, the rules no longer know its organizer, and nobody could delete what is left.

The repository deletes collections on the server with [`deleteAllOnServer`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/firestore/DeleteAllOnServer.kt) (`model/firestore/DeleteAllOnServer.kt`), which settles the writes still queued on the phone first.

**What we do for an account.** [`AccountDeletion`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/user/AccountDeletion.kt) (`model/user/AccountDeletion.kt`) runs in an order that is not free:
1. An account that still organizes an event is refused: nobody could run or delete that event.
2. A **tombstone** on the public profile is committed. That is what opens the deletion's writes in the rules, and stops the account from creating an event meanwhile.
3. Participation goes before the missions, then the inbox, the blocks and the leftovers.

What no client may reach is left to the administrative cleanup (#817), through the `deletionRequests/{uid}` entry the tombstone writes.

**Read more.**
- "Deleting an event" and "Deleting a team" under [`events/{eventId}`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md#eventseventid) in the schema.
- [`deletionRequests/{uid}`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md#deletionrequestsuid) in the schema.
- [[Account deletion requests]], for requests sent by email.

## The notifications

**Why it is hard.**
- Without Cloud Functions there is no server to send a push.
- A phone must still learn what happened to its user, in their language, also when the app is closed, and never twice.

**What we do.**
- **The inbox.** The app of the person who acts writes a notification in the recipient's inbox, `users/{uid}/notifications/{id}`, **in the same batch or transaction** as the action, with `InboxDocs.documents`.
  - It holds data, not text, so the recipient's phone writes it in its own language.
  - Nobody writes in their own inbox.
- **The engine.** [`NotificationEngine`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/notification/NotificationEngine.kt) (`model/notification/`) reads the inbox, shows what the user did not turn off, and deletes what it handled.
  - It runs with the app open, on each inbox change and each minute.
  - It runs with the app closed every 15 minutes, through WorkManager (`NotificationWork`).
  - Its runs never overlap.
- **The timed checks.** Some notifications have no sender: they come from the phone itself, which computes them from the data it can read. Examples are a missed check-in told to the manager 10 minutes after the start ([`MissedCheckIn`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/notification/MissedCheckIn.kt)) and the open spots ([`OpenSpots`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/notification/OpenSpots.kt)).
  - [`WorkManagerNotificationScheduler`](https://github.com/Shifter-Swent/shifter/blob/main/app/src/main/java/com/android/shifter/model/notification/WorkManagerNotificationScheduler.kt) plans a run for the next moment one is due.
  - Android may delay that run while the phone sleeps (Doze).
  - Each check remembers what it already told, so nothing is shown twice.

**Read more.** [`users/{uid}/notifications/{id}`](https://github.com/Shifter-Swent/shifter/blob/main/docs/firestore-schema.md#usersuidnotificationsid) in the schema.

## Why the source folders and the packages differ

**What you see.** The files live under `app/src/main/java/com/android/shifter/…` (and the matching `test/` and `androidTest/` trees), but each declares `package com.swent.shifter.…`, the module's `namespace` and `applicationId` in `app/build.gradle.kts`.

**Why.**
- The project started from the course's template, under `com.android.…`.
- The application id became `com.swent.shifter` when Firebase was set up, and the folders kept their place.
- Kotlin does not require the folder to match the package, so it builds and runs as is.
- Renaming now would touch every file and conflict with every open pull request, for no gain.

**What to do.**
- Put a new file in the `com/android/shifter/` tree, and declare `package com.swent.shifter.…`.
- Do not "fix" the mismatch. `AGENTS.md`, "Package names", says the same.

# Account deletion requests

How the association handles a request to delete an account sent by email, without the app (#691). The user's side is the public page [Delete your account](https://shifter-swent.github.io/shifter/delete-account.html) ([French](https://shifter-swent.github.io/shifter/fr/delete-account.html)). What a deletion removes or keeps is decided in #688 and set out in section 10 of the [privacy policy](https://shifter-swent.github.io/shifter/privacy.html); the deletion in the app is #689 and #690.

## Who handles them

- **The committee** of the association designates who handles the requests. The names are added here once the association is founded (#777).
- **Check and answer**: any member the committee designates reads the association's address (`shifter.swiss@gmail.com`), checks each request and answers it.
- **Carry out the deletion**: only the members with the **Firebase admin access**, at least **two** of them, so an absence never breaks the delay. No more than needed: this access can read and delete everything. Its credentials are **never** in the repository, an issue, a PR, this wiki or a chat.

## The delay

The public page promises:

- an **answer within 30 days** of the request, counted from the day the email arrives (also section 9 of the privacy policy);
- the **deletion within 30 days of the user's confirmation** (step 1), or, for an organizer, within 30 days of the deletion of their events;
- the cleanup of what the app cannot delete itself **within 30 days of the deletion** (section 10 of the privacy policy).

## Handling a request

1. **Check the sender.** The email must come from the address of the Google account used to sign in to Shifter: find it in **Firebase Console → Authentication**. If no account has that address, or the email comes from another address, answer that the request must be sent from the account's address, and delete nothing.
   
   Then **write a new email to the account's address** (not "Reply", which could go to a forged sender) and ask the user to confirm. A sender's address can be forged, and the deletion cannot be undone: **delete nothing until the confirmation comes back from that address**.
2. **Check the events.** If the user organizes events that still exist, the account cannot be deleted yet. Answer with their two choices:
   - delete the events themselves in the app;
   - or confirm in writing that the association deletes them.

   In both cases, tell them first what deleting an event removes: its teams, shifts, missions, assignments, check-ins, messages, applications and reports, and that, for an event not over yet, a notice is recorded for its volunteers and applicants, which My events shows as a deleted-event card until the event's end (#802).
3. **Delete the organizer's events, if asked.** Only the events they confirmed in writing, and with the **same effects as in the app** (#800), including the deleted-event notices of its members (#802). **Never by hand in the Firebase console**: it would leave data under the event and the volunteers without a notice.
4. **Delete the account** with the same effects as in the app (#688): deleted, removed, kept under a pseudonym, as section 10 says. This goes through the administrative script of #817.
5. **Confirm** to the user by email that the account is deleted.
6. **Clean up** within 30 days what the app could not delete itself, with the same script (#817).

The email thread is the record of the request: keep it until the cleanup is done.

## Until the tools exist

Deleting an event is done (#800, #801), and its members are told (#802), so step 3 can be carried out in the app. The script of #817 is not done, so steps 4 and 6 cannot be carried out as written. Shifter is not on the Play Store yet (#777), so few requests are expected before then. If one comes, answer it and tell the team at once, so it is carried out within the 30 days.

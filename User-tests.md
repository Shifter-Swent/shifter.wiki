# User tests

Who tested Shifter, what they found, and what we changed or plan to change because of it. Each test session is added here, and each Sprint Retrospective links this page (#752).

## How to add a session

- Add a section **at the end**, with the template below.
- Name a **role** (e.g. "a volunteer at a student association"), never a name.
- Give each finding its status: **Changed** in a PR, **Planned** in an issue, or **Not kept**, with the reason. A finding not handled yet becomes a user story or a task (`.github/ISSUE_TEMPLATE/`), whose Context links this page.

```markdown
## <Month year>: <role(s)>

- **Who:** <role, and why their view matters>
- **Build:** <e.g. the M2 APK, or `main` on <date>>
- **What they did:** <mode and flows tried>
- **Ran by:** <team member>

| Finding | Status |
|---|---|
| <what they found, in their terms> | Changed in #N / Planned in #N / Not kept: <why> |
```

## Early November 2026: a singer, a student, two parents

- **Who:**
  - a singer who performs at events, who knows how events are run;
  - a student, new to the app;
  - two parents, not fluent in English, tested together.
- **Build:** `main` just before M2 (13 November 2026).
- **What they did:** used the app freely, on the main flow of M2: create an event, join it, teams and managers.
- **Ran by:** Mehdi.

| Finding | Who | Status |
|---|---|---|
| The icon does not suggest an events app: nothing in it shows an event, so it does not match what the app does. | The singer | Planned in #828 |
| An event cannot be changed once created: a typo or a new date means starting again. | The student | Planned in #829 |
| A volunteer made manager has no say: only the organizer can appoint or remove a manager, so they cannot refuse the role. | The student | Planned in #830: the volunteer accepts or declines |
| The app is only in English, which the parents do not read fluently. | The parents | Planned in #831 |

## Sessions still to add

- Liam's sessions.
- Yuael's sessions.

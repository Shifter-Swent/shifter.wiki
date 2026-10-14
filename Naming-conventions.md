# Naming conventions

The rules the team agreed on. Agents follow them too (see `AGENTS.md`).

## Branches

`feature/<issue>-short-name`, `fix/<issue>-short-name`, `refactor/...`, `docs/...`
— e.g. `feature/150-mission-teams-and-roles`.

## Commits

Imperative subject, capitalized, at most 50 characters (`Add user authentication`). Add a body
wrapped at 72 characters when the subject is not enough.

## Code

- Classes, interfaces, objects: `PascalCase`.
- Functions, variables, properties: `camelCase`.
- Constants: `UPPER_SNAKE_CASE`.
- Packages: `com.swent.shifter...`, in the `com/android/shifter/...` source folders.

## Tests

- **File and class**: the class under test followed by `Test` — `AddMissionViewModelTest`.
- **Fakes**: `Fake` followed by the interface — `FakeTeamRepository`.
- **Test functions**: `method_behavior`, or `method_condition_expected` when a condition matters.

  ```kotlin
  @Test fun addMission_withValidForm_createsTheMission()
  @Test fun onTeamChange_withUnknownTeam_isIgnored()
  @Test fun getMissionsByEvent_returnsAnEmptyListForAnEventWithoutMissions()
  ```

  For a screen or a flow, the first part names the action or the situation:
  `submit_withEmptyTitle_showsTheError`.

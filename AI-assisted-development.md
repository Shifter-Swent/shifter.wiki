<!-- Co-authored-by: Claude Opus 5 (1M context) <noreply@anthropic.com> -->
# AI-assisted development

Most of Shifter is written with AI agents, under human ownership. This page is the workflow around
them: what we use, the loop from an issue to a merge, and who answers for the result.

The rules the agents follow live in
[`AGENTS.md`](https://github.com/Shifter-Swent/shifter/blob/main/AGENTS.md), and the review
checklist in
[`.github/skills/SKILL.md`](https://github.com/Shifter-Swent/shifter/blob/main/.github/skills/SKILL.md).
Nothing those two already state is repeated here.

## What we use

Everyone picks their own agent: the team agreed on the rules, not on the tool. What the history
shows, from the `Co-authored-by` trailers, is Claude (Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5,
Fable 5.1), OpenAI Codex and GitHub Copilot.

Three things in the repository are shared, and together they are the whole of our agent setup:

| What | Where | What it is for |
|---|---|---|
| Durable rules | `AGENTS.md` | The MVVM boundaries, the offline and security rules, the naming, the strings and colors, the definition of done, and the commit, branch and PR conventions agreed in #334 |
| Review checklist | `.github/skills/SKILL.md` | A `code-review` skill: what to check in a diff, by area, and the severities to report it under |
| Acknowledgement | `.github/pull_request_template.md` | The section of every PR that says which AI did what |

The review skill is loaded on request; nothing discovers it on its own. `AGENTS.md` is what tells
the agent to read it before opening a PR, so it is always invoked deliberately, by name.

## Two rules bound everything else

- **You own what you merge.** Whoever opens the PR answers for every line in it, whether they or an
  agent wrote it, and explains it in review. An agent that cannot explain a change is a reason to
  drop the change, not to merge it.
- **Say what the AI did.** Each PR ends with an `## Acknowledgement` section naming the AI and the
  model and what it did — code, tests, investigation, the description — or "None.". Commits and
  files an agent wrote carry a `Co-Authored-By:` trailer. The convention is followed: a check of
  the twenty most recent merged PRs found the section in every one.

## From an issue to a merge

1. **Read before writing.** The issue and its acceptance criteria, which become the PR's Definition
   of Done; `AGENTS.md`; the [[Architecture]] page, for the repositories the feature's ViewModel
   already takes; and the Figma frames of any screen the issue touches.
2. **Check what it waits for.** [[Sprint Dependencies]] says who waits for whom, and which issues
   have to be merged first. If the plan needs a dependency the Architecture page does not show, say
   so in the issue or the PR instead of diverging from it silently.
3. **Work in isolation.** One branch per issue, `<type>/<issue>-<slug>`, branched from `main`. Some
   of us also give each issue its own `git worktree`, so that several agents can run in parallel
   without sharing a checkout; that is a personal setup, not a team rule.
4. **Implement with the tests, not after them.** Unit, Compose, instrumented and end-to-end tests
   as the definition of done requires. A failing test is read and fixed, never weakened to pass.
5. **Review your own diff first.** Invoke the review skill on your own diff before anyone else
   sees it, and fix what it finds. This is the step that keeps a PR reviewable: one bounded change,
   no leftover debug logs, no unrelated reformatting, commits that each do one kind of thing.
6. **Open the PR.** Filled from the template. "Design choices" says how the change fits the
   architecture — that is what makes the PR explainable in review. Only check a Definition of Done
   box that was actually verified.
7. **Get it reviewed.** See *Reviewing* below.
8. **Merge.** Rebased on `main` (never by merging `main` into the branch), the CI green, the
   SonarCloud gate passed, and at least one approval on the version that is merged. Merge commit,
   then the branch is deleted.
9. **After the merge.** Update the [[Architecture]] page when the PR delivers a planned item, adds
   a feature nobody planned, or wires a screen in `ShifterNavHost.kt`, then link the wiki commit in
   a comment on the PR.

The Figma is updated **before** the merge, the Architecture page **after** it: the design is what
the PR is reviewed against, and the architecture page is what the next issue is planned against.

## Reviewing

Agreed in the Sprint 8 retrospective:

- **Every PR has an assigned reviewer**, so no PR waits on nobody in particular.
- **Spread the load.** Before assigning someone, look both at the reviews they already have waiting
  and at the ones they have already done this sprint.
- **Aim to answer within 24 hours**, without trading the quality of the review for the speed of it.
- **Rebased on `main` and the CI green before the merge.**

A reviewer may run the review skill on the PR themselves, independently of the author's own pass:
the same checklist, read against a diff the reviewer did not write, catches what the author's agent
talked itself into.

Two habits make that useful rather than noisy:

- **Check a finding before posting it.** A problem you can point at in the diff is a change
  request, reported under its severity: *Blocking*, *Should fix* or *Nit*. One you cannot confirm
  is a question, not a change request — an agent's finding is a lead, and an unverified lead posted
  as a defect costs the author more time than it saves.
- **Fix with the smallest diff that answers the finding.** The approval has to stand on the version
  that is merged, so a review fix stays a review fix; anything larger belongs to its own issue and
  goes in "Out of scope".

You approve because you understand the code, not because a tool was quiet about it.

## What an agent does not decide

- **The shared data model.** A change to a Firestore collection, a document field or a model class
  affects everyone: it is agreed with the team first, and `docs/firestore-schema.md` and
  `firestore.rules` move in the same PR.
- **A Sonar finding it would rather suppress.** Issues are fixed, not suppressed. A genuine false
  positive is marked *Accepted* in Sonar with the reason given in the PR (#744).
- **What gets staged.** Only the files the change touches; never `git add .`, which picks up local
  configuration such as `local.properties`.
- **Scope.** If the change sprawls across unrelated files, it is split into separate PRs.

# Agent activity

**Status:** Discussing (started 2027-01-01) · **Projects:** host, hub, client (to be confirmed)

## Goal
Let people see what the project's agents are doing, so a running build or a busy lead no longer looks the same as nothing happening.

## What the owner said (2027-01-01)
- "I answered all questions for the puyacraft in the huddle, but the build haven't started yet and I do not have any feedback to say what it is going on."

## Where it starts (2027-01-01)
- The builder had started three minutes earlier: it had made the feature branch and was reading the code it builds on. Nothing in the apps showed it.
- What the apps show today:
  - **Owner > Build jobs** lists only the build queue's runs (Gradle and the like), not the builder's work between them;
  - **Progress** shows each feature's status as the lead sets it;
  - **Messages** shows what the lead writes to you.
- What the host already knows but doesn't show:
  - whether the lead or the builder is in a turn, and since when;
  - each tool call (the host's log has them: reading files, editing, running a build, committing);
  - the builder's `report_progress` notes, which go only to the lead;
  - token use per session.
- The hub already gets a `busy` flag from each host (for idle stops), but shows it nowhere.

## Decisions
| # | Decision | Why |
|---|---|---|

## Open questions
- Who sees the activity: everyone on the project, or owners only?
- What is shown: a status line ("Builder: building mod 0008 since 22:49, now running the tests"), the builder's progress notes, a live log of tool calls, the lead's turns too?
- Where in the apps: the status bar, Progress (on the feature being built), a section of its own, the phone?
- Notifications: when a build finishes, fails, is waiting for someone, or has been quiet for long?
- Privacy and noise: tool calls can show file contents and commands; how much detail, and how long is it kept?
- Stalls: should Huddle tell the owner when the builder hasn't done anything for a while, or hit a usage limit?

## Sub-features
To be decided at the breakdown.

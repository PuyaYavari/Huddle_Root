# Agent activity

**Status:** In progress (agreed 2027-01-01) · **Projects:** host, hub, client (to be confirmed)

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
| 1 | **Everyone on the project sees the agents' status and the builder's progress notes; owners also see the detailed log of steps.** Dropped: everyone sees everything; owners only | Recommended and chosen (2027-01-01): developers stay informed without commands and file paths going to everyone |
| 2 | **Shown: a live status line per agent** (lead and builder: what it's doing, the feature, since when), **the builder's progress notes** as a timeline on the feature, **a live log of steps** in plain words (owners), and **token use and cost per run, for owners only** (the owner's addition) | Chosen (2027-01-01) |
| 3 | **Where: the status bar, always visible** (desktop: bottom; phone: under the title), opening the details when clicked, **and on the feature in Progress** while it's being built. Dropped: a new Activity section; a tab in Owner | Recommended and chosen (2027-01-01) |
| 4 | **Notifications** (tray on the PC, push on the phone): **the build is done and waiting for someone to try it**, to whoever is asked to confirm; **something stopped** (the builder ending without finishing, the usage limit pausing the agents, with when it resumes), to owners. Dropped: a notice when the builder is quiet for long; one per progress note; a notice for builds failing repeatedly (changed 2027-01-01 after the first real build: failing builds are normal while the builder iterates; the Build tab says why each failed) | Recommended and chosen (2027-01-01); failing builds dropped by the owner the same day |
| 5 | **The step log is in plain words with the key detail, made by the host from each tool call** (no extra model use): "read Mind.java", "edited Needs.java (+40 −3)", "ran build: gradlew test (passed, 212 tests)", "committed 3 files to feature/0008". Long commands are shortened; file contents, command output and secrets never appear. Dropped: the raw tool calls; only builds, commits and notes | Recommended and chosen (2027-01-01) |
| 6 | **Kept: the step log and status history of a run for 7 days** in the host's store; **the builder's progress notes stay with the feature for good** (they are its history). Dropped: only the current run; everything for good | Recommended and chosen (2027-01-01) |
| 7 | **Clicking the status bar opens a details panel over the current screen** (from the right; full screen on the phone): both agents' status, the feature's progress notes, and for owners the step log and the run's token use and cost. Closing it returns to where you were. Dropped: jumping to Progress | Recommended and chosen (2027-01-01) |
| 8 | **A silent agent shows "thinking" with the time since its last step** ("Builder: thinking (3 min since the last step) · mod 0008"), with no notification. Dropped: keep showing the last step | Recommended and chosen (2027-01-01) |
| 9 | **Project cards show activity**: a small "Building" or "Lead working" on each card in the picker and switcher, from what the hub gets from each host. Dropped: only inside an open project | Recommended and chosen (2027-01-01) |
| 10 | **Protocol 2.2 (minor)**: an `activity` field in the host's status push (throttled to about once a second) carries the status lines; a request fetches the details (notes, and for owners the log and usage) when the panel opens, with live additions while it's open. The host's `state` to the hub carries what is working, for the cards. 2.1 apps ignore the new fields. Dropped: a separate stream of every step to every app | Recommended and chosen (2027-01-01) |
| 11 | **Breakdown: host 0009 Agent activity, hub 0003 Activity on cards, client 0008 Activity view** (details under Sub-features). Dropped: host and client only | Recommended and chosen (2027-01-01) |
| 12 | **Testing**: host tests with a scripted builder (tool calls in; status, the plain-words log with nothing secret in it, notes, usage and retention out; no Claude calls); client tests and an end-to-end run on the desktop and the phone (status bar, panel for a developer and an owner, Progress, card badge); then watching a real builder run on the owner's hub before Done | Recommended and chosen (2027-01-01) |

## Database
- **host**: a new migration. `agent_runs` (one per lead turn or builder run: agent, feature, started, ended, tokens in and out, cost) and `agent_steps` (run, time, kind, the plain-words text); rows older than 7 days are deleted at start and daily. `progress_notes` (feature key, time, text), kept for good. Existing data is untouched; an older host ignores the new tables.
- **hub**: no database change; the card activity comes live from the hosts.

## Rollout
- Host and hub first (protocol 2.2 is minor, so 0.5 apps keep working), then app 0.6.0 with the status bar, the panel and the cards.
- Restarting the hub restarts the project hosts: do it when no builder is in the middle of a run, or after asking the owner.

## Open questions
None left.

## Sub-features
- **[host 0009 Agent activity](../../host/features/0009-agent-activity/README.md)**: the status of the lead and the builder from their turns and tool calls (including "thinking" and the time since the last step, waiting for someone, paused by the usage limit); the plain-words step log; the builder's progress notes kept on the feature; token use and cost per run; 7-day retention; protocol 2.2 (status field, details request, live additions); the `notify` events for "built, try it" and "stopped".
- **[hub 0003 Activity on cards](../../hub/features/0003-activity-on-cards/README.md)**: what is working, per project, on the project cards; phone pushes for the new notify kinds; desktop tray notices come from the app.
- **[client 0008 Activity view](../../client/features/0008-activity-view/README.md)**: the status bar line (desktop bottom, phone under the title), the details panel (developer and owner views), the building feature in Progress with its notes, the card badges, the tray notices.

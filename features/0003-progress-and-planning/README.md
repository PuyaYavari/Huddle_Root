# Progress and planning

**Status:** Done (2027-01-01; agreed 2026-12-30; confirmed by the owner after using app 0.3.0–0.3.3 on the first project) · **Projects:** host, client

## Goal
Give the team a strategic view of the codebase's features next to the question-by-question work: where each feature stands, what comes next and why, and a place for the owner to shape the plan and the project's future together with the lead.

## What the owner asked for (2026-12-30, after the first real use on the first project)
1. **Owner → Open questions grouped by feature:** each feature a collapsible box, its header with the feature's name and *unanswered / total* questions.
2. **A Progress section everyone can see:** the features, each with a progress bar; expanded, a description of that feature. Three tabs: **In progress**, **Not started yet**, **Complete**.
3. **A Planning tab for the owner:** the order of the features; discuss the order with Claude and reorder if needed; discuss the future of the project and the details of each feature, and see the changes in action. Not like submitting answers: a strategic, overall view and discussion.

## Decisions
| # | Decision | Why |
|---|---|---|
| 1 | **The lead keeps a feature overview from the codebase's docs** (feature indexes, the plan, groups, each feature document): per feature its name, status, a short description, what's done and what's left; it refreshes the overview when the docs change. The host adds the live question counts (unanswered / total per feature) from its store. Dropped: the host parsing the docs itself (exact and free, but tied to one doc layout and without descriptions) | Recommended and chosen (2026-12-30); keeps Huddle usable with any codebase's docs |
| 2 | **A progress bar is milestones done out of total,** a short checklist per feature kept by the lead (e.g. discussed, documents agreed, built, tested, confirmed, plus the build steps the document lists); the expanded box shows the checklist. Dropped: status stages only (too coarse); the lead's own percentage (hard to check) | Recommended and chosen (2026-12-30) |
| 3 | **Product features, with their project features inside,** each with its own bar; feature groups shown as a label. Dropped: project features only; product features only | Recommended and chosen (2026-12-30) |
| 4 | **Tabs:** *In progress* = started features (Discussing, Agreed, In progress); *Not started yet* = the plan's items without a folder yet, in plan order (agreed first, then unscheduled); *Complete* = Done, with Postponed and Dropped marked as such. Dropped: Agreed counted as not started | Recommended and chosen (2026-12-30) |
| 5 | **Planning is conversation threads with the lead, plus proposals:** threads by subject ("Feature order", "Future of the project", one per feature when the owner opens it); the lead replies in full text (lists, tables); when it suggests a change (a new order, a new feature, a changed scope) it shows a proposal card (before → after) with Apply / Reject; Apply makes it update the docs and commit. Dropped: one chat without proposals; the lead changing docs directly | Recommended and chosen (2026-12-30) |
| 6 | **The lead itself answers in Planning,** with planning messages first in its queue. Dropped: a separate planning session (would split who owns the plan docs) | Recommended and chosen (2026-12-30) |
| 7 | **The owner can drag to reorder the plan;** the lead applies the new order to the docs, commits, and comments in the order thread if it breaks a dependency. Dropped: reordering only through the discussion | Recommended and chosen (2026-12-30) |
| 8 | **The owner discusses; developers see the order read-only** (as in Progress → Not started yet), not the planning threads. Dropped: owner only; everyone reading the threads | Recommended and chosen (2026-12-30) |
| 9 | **"See the changes in action":** when the lead applies a proposal or a reorder, Planning and Progress change in front of the owner, with the changed items highlighted for a while; a plan history lists each applied change (when, why, its commit), and each can be opened to see the documents' text before and after (a diff). Not included: running the game from a feature's thread | Recommended and chosen (2026-12-30) |
| 10 | **Owner → Open questions grouped by feature:** a collapsible box per feature (in plan order, "General" last) with the feature's name and *unanswered / total* in the header; boxes with unanswered questions start open; inside, the unanswered questions with who has them, how long and hand on (as today), and the answered ones folded under "Answered (n)" with who answered and the answer. Dropped: listing only the unanswered | Recommended and chosen (2026-12-30) |
| 11 | **The overview is refreshed after doc changes:** the lead updates the features it changed when it commits docs; when the host pulls others' changes (e.g. a merged branch) it asks the lead to refresh those; the owner has a Refresh button for a full refresh. Dropped: only after doc changes; on a schedule | Recommended and chosen (2026-12-30); each refresh uses some of the subscription |
| 12 | **Progress and Planning are sidebar sections:** Progress for everyone; Planning for the owner, where developers see the plan's order read-only; Owner keeps the operational tabs. Dropped: both inside Owner | Recommended and chosen (2026-12-30) |

## Risks
- **The lead's context:** long planning discussions go into the same session as the question work and fill its context sooner (more compaction, higher usage). Mitigation: threads are stored on the host, so the lead can be given a thread's history again instead of keeping it all in mind; watch it in the first weeks.
- **A stale overview:** if the lead is busy or paused, Progress shows the last overview with its time ("updated 2 h ago"); the question counts stay live.
- **Proposals racing other changes:** a proposal applied after the docs changed underneath it (e.g. a developer's merged branch) could undo something; the lead re-reads the docs before applying and refuses or rewrites a proposal that no longer fits.
- **Doc layout differences:** another codebase may keep its plan elsewhere; the lead's overview (decision 1) absorbs that, but reordering (decision 7) needs the lead to know where the order lives.

## Open questions
None.

## Sub-features
| Project | Feature | What |
|---|---|---|
| host | [0006 Feature overview and planning](../../host/features/0006-feature-overview-and-planning/README.md) (Discussing) | The overview store (per feature: name, level, parent, group, status, description, milestones, updated), question counts per feature, planning threads and messages, proposals (before/after, Apply/Reject, the commit and diff once applied), plan history; the lead's tools to write the overview, reply in threads and make proposals; refresh after doc changes and on request; protocol additions |
| client | [0005 Progress and planning](../../client/features/0005-progress-and-planning/README.md) (Discussing) | Progress (tabs, product features with project features inside, bars, expanded description and checklist, question counts); Planning (order with drag to reorder, threads, proposal cards, history with diffs; read-only order for developers); Owner → Open questions grouped by feature |

## Commits
| Commit | Date | Release | What |
|---|---|---|---|

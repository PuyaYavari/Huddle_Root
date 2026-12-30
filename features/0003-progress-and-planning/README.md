# Progress and planning

**Status:** Discussing (started 2026-12-30) · **Projects:** host, client (to be confirmed in the breakdown)

## Goal
Give the team a strategic view of the codebase's features next to the question-by-question work: where each feature stands, what comes next and why, and a place for the owner to shape the plan and the project's future together with the lead.

## What Puya asked for (2026-12-30, after the first real use on PuyaCraft)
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

## Open questions
- What "see the changes in action" means.
- Grouping open questions by feature for the owner: details.
- Updates of the overview: when, cost, what if the lead is busy or paused.

## Sub-features
To be decided at the breakdown.

## Commits
| Commit | Date | Release | What |
|---|---|---|---|

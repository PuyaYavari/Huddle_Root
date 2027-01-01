# Mobile app

**Status:** Discussing (started 2027-01-01) · **Projects:** to be decided (likely a new mobile project, plus hub, host and client changes)

## Goal
A Huddle app for the phone, so people can take part in a project away from their PC: everything that doesn't need the codebase works on the phone; what needs a PC and the codebase waits for the PC app, and the person is told what is waiting and why.

## What Puya said (2027-01-01)
- The phone is on Tailscale too, like the PCs, so it reaches the hub the same way.
- The phone has no codebase, so it can't run commands (named commands, builds, the game), send recommended changes or anything else that needs the working copy.
- It is used for everything else (e.g. answering questions, messages, progress and planning).
- Things that need the PC wait until the person's PC app comes up. **The lead has to know the person is on the phone.**
- When something needs the PC and the codebase, the person must be told that they need to be on the PC app to do it, and what it is.

## Decisions
| # | Decision | Why |
|---|---|---|

## Open questions
- Platforms (Android, iOS) and how the app is built and installed.
- Accounts and devices: a phone next to the PC (the hub allows one device per person today, hub 0001 decision 7).
- What the phone shows and does, screen by screen; what the hub owner can do from it.
- How the lead knows who is on a phone, and how work that needs a PC is marked, routed and waited for.
- How the person is told about PC-only work (on the phone and when the PC app opens).
- Notifications on the phone.
- Security: a lost or stolen phone.
- Rollout, testing, and the projects it breaks down into.

## Sub-features
To be listed when the discussion is done.

## Commits
| Commit | Date | Release | What |
|---|---|---|---|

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
| 1 | **Android first, iOS later.** Built so iOS stays possible. Dropped: both from the start; Android only | Puya (2027-01-01), reason not recorded |
| 2 | **One device at a time: the phone takes over from the PC while it's used.** The hub's one-device rule (hub 0001 decision 7) stays; signing in on one ends the other's connection. Dropped: one PC and one phone online at once; any number of devices | Puya (2027-01-01), reason not recorded |
| 3 | **A phone joins from the person's PC app with a QR code** (hub address and a one-time code), so the owner needn't make an invite. Dropped: an owner invite; both | Recommended and chosen (2027-01-01) |
| 4 | **Both devices stay signed in; only one is connected at a time.** The phone and the PC each keep their own sign-in; opening the app on one connects it and puts the other on "in use on your phone/PC" with "Use here". Refines decision 2. Dropped: the newest sign-in replacing the other | Recommended and chosen (2027-01-01); nothing to redo when switching |
| 5 | **The QR code is needed only the first time.** After that the phone opens and connects on its own sign-in, without the PC app | Puya (2027-01-01): "no need to open the pc app on each connection" |
| 6 | **The PC takes over when you use it**, and whatever waited for the PC is shown first there. Dropped: the PC always winning while it runs | Recommended and chosen (2027-01-01) |

## Open questions
- How the app is built and installed (PWA served by the hub or Flutter; Puya asked for the downsides of each, then what turning on HTTPS in Tailscale changes and costs: free, nothing changes for other services like E-Care, machine and tailnet names show in public certificate logs).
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

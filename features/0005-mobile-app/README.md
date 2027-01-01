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
| 7 | **A PWA served by the hub, with HTTPS through Tailscale.** The hub serves the mobile app and HTTPS on its `.ts.net` name with a Tailscale certificate (Puya turns on HTTPS certificates once in the Tailscale admin console: free; other services such as E-Care are unaffected; machine and tailnet names appear in public certificate logs). It shares the protocol, logic and components with the desktop app; notifications through Web Push. Dropped: Flutter (a second protocol implementation to keep in step, its own updater, notifications through Firebase or an always-on connection); React Native | Recommended and chosen (2027-01-01) after comparing the downsides |
| 8 | **Huddle knows PC-only work by kind; the lead marks questions.** Commands, trying a build and recommended changes always need a PC, and Huddle holds them for a PC by itself. A question gets `needsPc` with a short reason from the lead when answering it needs the codebase or the game. The lead's events say who is on a phone. Dropped: the lead deciding everything | Recommended and chosen (2027-01-01) |
| 9 | **PC-only work meant for someone on the phone waits for their PC**, kept as "waiting for your PC"; when the hand-on time runs out and another developer is on a PC, a question is handed on as today; a command meant for a specific person stays theirs. Dropped: always waiting; going straight to anyone on a PC | Recommended and chosen (2027-01-01) |
| 10 | **The person is told in three ways:** a "Waiting for your PC" list on the phone (what it is and why, read-only, with a count); the PC app opens on what waited for it with a banner; a phone notification for each new item. Dropped: a daily summary | Recommended and chosen (2027-01-01) |
| 11 | **The phone does everything that doesn't need the codebase:** question batches (answer, skip, clarify; not `needsPc` ones), Messages, Progress, Planning (topics, proposals, reordering), the owner's approvals, and the whole Hub section (projects incl. adding one and its huddle.json editor, start/stop, users, invites, access, activity). Not: commands, trying builds, recommended changes, the folder and checks | Puya (2027-01-01): "everything in hub that do not need the codebase" |
| 12 | **HTTPS through `tailscale serve` in front of the hub**: Tailscale terminates HTTPS on `https://<machine>.<tailnet>.ts.net` and forwards to the hub on 7420, getting and renewing the certificate itself; the hub has no certificate code; PC apps keep using `http://<Tailscale IP>:7420`. Dropped: the hub running `tailscale cert` itself; moving the PC apps to HTTPS | Recommended and chosen (2027-01-01) |
| 13 | **Phone notifications:** new questions for you (when you aren't connected anywhere, at most one every few minutes), something needs your PC, and for owners an approval waiting or a Planning reply/proposal. Dropped: every message from the lead | Recommended and chosen (2027-01-01) |
| 14 | **A lost phone:** the phone's sign-in is its own device, revocable alone from Hub > Users or the person's PC app (the PC stays signed in); Tailscale is the first lock (removing the phone from the tailnet cuts it off); and **the app is locked with a PIN or fingerprint** | Puya (2027-01-01) chose all three |

## Open questions
- Installing the PWA and its updates; HTTPS details (the hub's name, certificate renewal, plain http for the PC apps).
- The phone's layout, screen by screen.
- The app lock in detail (PIN or fingerprint, when it asks).
- Rollout, testing, and the projects it breaks down into.

## Sub-features
To be listed when the discussion is done.

## Commits
| Commit | Date | Release | What |
|---|---|---|---|

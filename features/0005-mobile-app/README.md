# Mobile app

**Status:** Done (2027-01-01; confirmed by the owner on the phone); agreed and started 2027-01-01 · broken down into the project features below · **Projects:** hub, host, client

## Goal
A Huddle app for the phone, so people can take part in a project away from their PC: everything that doesn't need the codebase works on the phone; what needs a PC and the codebase waits for the PC app, and the person is told what is waiting and why.

## What the owner said (2027-01-01)
- The phone is on Tailscale too, like the PCs, so it reaches the hub the same way.
- The phone has no codebase, so it can't run commands (named commands, builds, the game), send recommended changes or anything else that needs the working copy.
- It is used for everything else (e.g. answering questions, messages, progress and planning).
- Things that need the PC wait until the person's PC app comes up. **The lead has to know the person is on the phone.**
- When something needs the PC and the codebase, the person must be told that they need to be on the PC app to do it, and what it is.

## Decisions
| # | Decision | Why |
|---|---|---|
| 1 | **Android first, iOS later.** Built so iOS stays possible. Dropped: both from the start; Android only | The owner (2027-01-01), reason not recorded |
| 2 | **One device at a time: the phone takes over from the PC while it's used.** The hub's one-device rule (hub 0001 decision 7) stays; signing in on one ends the other's connection. Dropped: one PC and one phone online at once; any number of devices | The owner (2027-01-01), reason not recorded |
| 3 | **A phone joins from the person's PC app with a QR code** (hub address and a one-time code), so the owner needn't make an invite. Dropped: an owner invite; both | Recommended and chosen (2027-01-01) |
| 4 | **Both devices stay signed in; only one is connected at a time.** The phone and the PC each keep their own sign-in; opening the app on one connects it and puts the other on "in use on your phone/PC" with "Use here". Refines decision 2. Dropped: the newest sign-in replacing the other | Recommended and chosen (2027-01-01); nothing to redo when switching |
| 5 | **The QR code is needed only the first time.** After that the phone opens and connects on its own sign-in, without the PC app | The owner (2027-01-01): "no need to open the pc app on each connection" |
| 6 | **The PC takes over when you use it**, and whatever waited for the PC is shown first there. Dropped: the PC always winning while it runs | Recommended and chosen (2027-01-01) |
| 7 | **A PWA served by the hub, with HTTPS through Tailscale.** The hub serves the mobile app and HTTPS on its `.ts.net` name with a Tailscale certificate (the owner turns on HTTPS certificates once in the Tailscale admin console: free; other services such as another project are unaffected; machine and tailnet names appear in public certificate logs). It shares the protocol, logic and components with the desktop app; notifications through Web Push. Dropped: Flutter (a second protocol implementation to keep in step, its own updater, notifications through Firebase or an always-on connection); React Native | Recommended and chosen (2027-01-01) after comparing the downsides |
| 8 | **Huddle knows PC-only work by kind; the lead marks questions.** Commands, trying a build and recommended changes always need a PC, and Huddle holds them for a PC by itself. A question gets `needsPc` with a short reason from the lead when answering it needs the codebase or the game. The lead's events say who is on a phone. Dropped: the lead deciding everything | Recommended and chosen (2027-01-01) |
| 9 | **PC-only work meant for someone on the phone waits for their PC**, kept as "waiting for your PC"; when the hand-on time runs out and another developer is on a PC, a question is handed on as today; a command meant for a specific person stays theirs. Dropped: always waiting; going straight to anyone on a PC | Recommended and chosen (2027-01-01) |
| 10 | **The person is told in three ways:** a "Waiting for your PC" list on the phone (what it is and why, read-only, with a count); the PC app opens on what waited for it with a banner; a phone notification for each new item. Dropped: a daily summary | Recommended and chosen (2027-01-01) |
| 11 | **The phone does everything that doesn't need the codebase:** question batches (answer, skip, clarify; not `needsPc` ones), Messages, Progress, Planning (topics, proposals, reordering), the owner's approvals, and the whole Hub section (projects incl. adding one and its huddle.json editor, start/stop, users, invites, access, activity). Not: commands, trying builds, recommended changes, the folder and checks | The owner (2027-01-01): "everything in hub that do not need the codebase" |
| 12 | **HTTPS through `tailscale serve` in front of the hub**: Tailscale terminates HTTPS on `https://<machine>.<tailnet>.ts.net` and forwards to the hub on 7420, getting and renewing the certificate itself; the hub has no certificate code; PC apps keep using `http://<Tailscale IP>:7420`. Dropped: the hub running `tailscale cert` itself; moving the PC apps to HTTPS | Recommended and chosen (2027-01-01) |
| 13 | **Phone notifications:** new questions for you (when you aren't connected anywhere, at most one every few minutes), something needs your PC, and for owners an approval waiting or a Planning reply/proposal. Dropped: every message from the lead | Recommended and chosen (2027-01-01) |
| 14 | **A lost phone:** the phone's sign-in is its own device, revocable alone from Hub > Users or the person's PC app (the PC stays signed in); Tailscale is the first lock (removing the phone from the tailnet cuts it off); and **the app is locked with a PIN or fingerprint** | The owner (2027-01-01) chose all three |
| 15 | **The mobile app lives in the client repo**, as a second target next to the desktop app: `client/` builds the Electron app and a `mobile` web build from the same React components and the core parts that need no Node or git; the hub serves the mobile build. Dropped: a new `mobile` project | Recommended and chosen (2027-01-01) |
| 16 | **The app lock asks for the fingerprint (or the phone's screen lock) every time the app opens**, through WebAuthn (a passkey made at pairing). Dropped: a 5-minute grace period; a Huddle PIN | The owner (2027-01-01), reason not recorded |
| 17 | **The layout is a menu drawer like the desktop sidebar**: the same sections as the PC app behind ☰, one column. Dropped: bottom tabs | The owner (2027-01-01), reason not recorded |
| 18 | **Installing and updates:** the pairing QR opens `https://<machine>.<tailnet>.ts.net/m/` with the one-time code; Chrome offers "Install app"; `huddle-hub publish-app` also publishes the mobile build, and the phone loads the new version the next time it opens. Dropped: typing the address by hand | Recommended and chosen (2027-01-01) |
| 19 | **Switching mid-batch: the batch follows you; unsent drafts stay on the device that has them.** The open batch appears on the other device (without `needsPc` questions, which wait); the other device says "You have unsent answers on your PC/phone". Dropped: drafts synced through the hub | Recommended and chosen (2027-01-01) |
| 20 | **Breakdown:** hub 0002 Phones (a phone sign-in per person next to the PC's, one connection at a time, pairing codes, serving `/m/`, Web Push, revoking the phone alone), host 0008 PC-only work (the device kind of each connection, `needsPc` on questions, holding commands, builds and questions for a PC, the lead's events), client 0007 Mobile (the mobile web target: drawer, lock, push, "Waiting for your PC"; on the PC the "Add a phone" QR and the "waited for your PC" banner). Dropped: one feature for hub and host together | Recommended and chosen (2027-01-01) |
| 21 | **Testing:** Playwright in a phone-sized Chromium against a real hub (pairing, the lock with a virtual authenticator, batches, waiting for the PC, switching devices, the Hub section); host and hub tests for PC-only routing, the phone sign-in, revoking and push sending; trying it on the owner's Android phone before Done | Recommended and chosen (2027-01-01) |
| 22 | **Rollout:** host and hub first, then app 0.5.0 with the mobile build; protocol 2.1 (minor, so 0.4 apps keep working). The owner turns on HTTPS certificates in the Tailscale admin console; Claude asks before running `tailscale serve` on the hub's machine. Dropped: all at once | Recommended and chosen (2027-01-01) |

**Changes an agreed decision:** hub 0001 decision 7 (one device per person) becomes one PC sign-in and one phone sign-in per person, with one connection at a time (decisions 2, 4).

## Flows
- **Pairing (once):** PC app > Settings > Add a phone → a QR with the hub's HTTPS address and a one-time code → the phone opens `/m/`, redeems the code for its own phone sign-in, makes a passkey for the lock, offers "Install app" and asks for notifications.
- **Opening the phone app:** fingerprint → connect with the phone's sign-in → the PC (if connected) shows "In use on your phone" with "Use here" → the lead hears that the person is on the phone.
- **PC-only work while on the phone:** a command, a build to try or a `needsPc` question for the person is held as "waiting for your PC" → a notification, and the item in the phone's list with its reason → a question is handed on to a developer on a PC after the hand-on time; a command for this person stays theirs → when the PC takes over, it opens on what waited, with a banner.
- **Lost phone:** revoke the phone in Hub > Users or from the PC app → its connection ends, its sign-in and push subscription are deleted; removing it from the tailnet also cuts it off.

## Open questions
None.

## Project features
- [hub 0002 Phones](../../hub/features/0002-phones/README.md): Done
- [host 0008 PC-only work](../../host/features/0008-pc-only-work/README.md): Done
- [client 0007 Mobile](../../client/features/0007-mobile/README.md): Done

## Commits
| Commit | Date | Release | What |
|---|---|---|---|

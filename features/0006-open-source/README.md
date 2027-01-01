# Open source

**Status:** Done (agreed and built 2027-01-01; the owner confirmed the repos on 2027-01-01) · **Projects:** root, host, hub, client

## Goal
Make Huddle an open-source project anyone can use: the documents someone needs to understand it, set it up and contribute, a licence, and the repos protected so nobody but the owner changes `master` without review.

## What the owner said (2027-01-01)
- "I am planning to make huddle an open source project that anyone can use. Add all the necessary documents to the repo so one can easily understand and use it."
- "Also I guess we need to protect the repo so anyone can not push stuff to it."

## Where it starts (2027-01-01)
- The four repos (Huddle_Root, huddle_host, huddle_client, huddle_hub) are already public on GitHub, with no licence (so nobody may legally use the code yet), READMEs of a few lines, no branch protection or rulesets, and the owner as the only collaborator.
- The current files carry some of the owner's own details: the Tailscale name and IP of the owner's machine (root and hub CLAUDE.md, a test, an example in an error message); the commit history carries the owner's commit email (already public).

## Decisions
| # | Decision | Why |
|---|---|---|
| 1 | **MIT licence** in every repo. Dropped: Apache-2.0, AGPL-3.0, GPL-3.0 | Recommended and chosen (2027-01-01): short, permissive, the usual choice for developer tools |
| 2 | **Keep the four repos with submodules**; the docs explain cloning with submodules, and each repo gets its own licence and README. Dropped: one repo with the history merged in and the old repos archived | The owner (2027-01-01), reason not recorded |
| 3 | **`master` protected in every repo: changes from others only through a pull request the owner approves, with the tests passing; no force-push or deletion; the owner can bypass** (so the owner, and Claude working for the owner, keep pushing to `master` directly). Dropped: pull requests for everyone, the owner too; only blocking force-push and deletion | Recommended and chosen (2027-01-01) |
| 4 | **Documents:** a README with a quick start and a full setup guide; a user guide and architecture docs; CONTRIBUTING, SECURITY, CODE_OF_CONDUCT and issue/PR templates. Not now: a CHANGELOG and GitHub releases with the installer | Recommended and chosen (2027-01-01); releases not picked, reason not recorded |
| 5 | **The committed CLAUDE.md files are generic** (the project's rules and structure); each machine's own notes (paths, Tailscale name and IP, disk space, the live hub's setup, the developers) go in a `CLAUDE.local.md` that git ignores (Claude Code reads it too). Examples use `100.x.y.z` and `<machine>.<tailnet>.ts.net`. The public history isn't rewritten. Dropped: rewriting the history (it would break every commit link and submodule pointer); leaving the details | Recommended and chosen (2027-01-01) |
| 6 | **No personal or project names in the current files: the project is generic.** Docs and feature logs say "the owner", "a developer", "the first project" ("What the owner said"); tests and code examples use Alice (owner), Bob (developer) and projects "Game" and "Notes". The GitHub owner stays in the clone URLs; old commit messages keep their wording (decision 5). Dropped: keeping the logs as they are; roles as names in tests too | The owner (2027-01-01): "These names should not be in the project itself, the project needs to be generic"; the replacement scheme recommended and chosen |
| 7 | **Guides in `docs/` of the root repo** (setup, user guide, architecture, protocol, huddle.json); each project's README says what it is, how to build and test it, and links there. Dropped: a GitHub wiki (outside the code's history and reviews) | Recommended and chosen (2027-01-01) |
| 8 | **CI: GitHub Actions on `windows-latest` in each project repo, on pushes and pull requests:** typecheck and Vitest (the client also builds the phone app). The Electron and phone end-to-end tests stay local. These are the checks the protection rule (decision 3) requires. Dropped: Linux too; the end-to-end tests in CI | Recommended and chosen (2027-01-01): Windows is the platform Huddle targets |
| 9 | **Security reports through GitHub's private vulnerability reporting**, turned on in every repo; SECURITY.md says never to use a public issue. Dropped: an email address | Recommended and chosen (2027-01-01) |
| 10 | **Contributor Covenant 2.1**, reports to the maintainer privately through GitHub. Dropped: an email address; no code of conduct | Recommended and chosen (2027-01-01) |
| 11 | **Contributing: a feature starts as an issue to discuss (the discussion-first process), becomes a feature document once agreed, then code; bug fixes and docs go straight to a pull request with tests.** Issue templates for a bug and a feature proposal, a PR template. Dropped: pull requests only | Recommended and chosen (2027-01-01) |

## Open questions
None left.

## Sub-features
None: built as one piece across the four repos (agreed 2027-01-01), as it is docs, renames, CI and settings, with no change in how the apps behave.

## What was built

- **Privacy split (decision 5):** every committed CLAUDE.md is generic; each machine's notes are in a `CLAUDE.local.md` (root, hub, client), listed in each repo's `.gitignore`.
- **Names removed (decision 6):** docs and feature logs say the owner, the developer, the first project; tests and code use Alice, Bob, Game, Notes, the example address 100.101.102.103 and pc.example.ts.net. Pronouns for people are they/them. All tests passed afterwards (host 245, hub 34, client 66, end to end 7).
- **Root:** `README.md` (what it is, how it works, requirements, quick start, docs, repositories), `LICENSE` (MIT), `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), `CONTRIBUTING.md`, `SECURITY.md`, `.github/` (issue forms for a bug and a feature proposal, links to private reporting and the guides, a pull request template).
- **`docs/`:** `setup.md`, `user-guide.md`, `huddle-json.md`, `architecture.md`, `protocol.md`, and `images/` (screenshots from the end-to-end tests, with the example names).
- **host, hub, client:** a README each (what it is, build and test, links to the root), `LICENSE`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, a short `CONTRIBUTING.md` pointing to the root's, the same `.github/` templates, and `.github/workflows/ci.yml` (decision 8): Node 24 on windows-latest; the hub and client check the host (and hub) out beside them, as they depend on them by path; the client skips Electron's download and also builds the phone app.
- **Found by CI:** adding a project failed when the folder's path was a short (8.3) Windows name, as on GitHub's runners: the hub compared it with git's long path. Both now go through `realpath` (hub `checkRoot`).
- **Found on the way:** the phone's Next button in a question batch wrapped inside its label ("N / ex / t"); the actions of a batch now wrap as whole buttons (client `src/mobile/mobile.css`).
- **GitHub settings** (decisions 3 and 9, applied 2027-01-01 with the owner's go-ahead): a ruleset "Protect master" on the default branch of all four repos: a pull request with 1 approval (stale approvals dismissed on push), no deletion, no force-push, and in the three code repos the CI check `test` must pass (the root has no CI). Repository admins bypass it always, so the owner, and Claude working for the owner, still push directly. Private vulnerability reporting is on in all four.

## Commits
| Commit | Repo | Date | Release | What |
|---|---|---|---|---|
| [d5a3c82](https://github.com/PuyaYavari/Huddle_Root/commit/d5a3c8244fe7c081bd0e1eda36b8795bd2785b02) | Huddle_Root | 2027-01-01 | | Discussion started |
| [3d48058](https://github.com/PuyaYavari/Huddle_Root/commit/3d48058f331f7ec3b300ba1eee6acd7e1a4008a6) | Huddle_Root | 2027-01-01 | | Decisions 5-11 |
| [129e03d](https://github.com/PuyaYavari/huddle_host/commit/129e03d5008bfb0416f85b5b7b300a073ec8fc91) | huddle_host | 2027-01-01 | | host: licence, README, community files, CI, generic names |
| [cff7ff4](https://github.com/PuyaYavari/huddle_hub/commit/cff7ff416c18b1ddf1d33e9ee58437b7059f565e) | huddle_hub | 2027-01-01 | | hub: licence, README, community files, CI, generic names |
| [3c1b648](https://github.com/PuyaYavari/huddle_hub/commit/3c1b64852b7f8cf4e24ac0a7caff8b2f8f004a73) | huddle_hub | 2027-01-01 | | hub: short Windows paths when adding a project |
| [6ac49a3](https://github.com/PuyaYavari/huddle_client/commit/6ac49a3fe7acc6fd51400cd7abdeb56913a12407) | huddle_client | 2027-01-01 | | client: the phone's Next button no longer wraps |
| [20b1bda](https://github.com/PuyaYavari/huddle_client/commit/20b1bda41f9a882b7a935827a156f0ac1b3768a8) | huddle_client | 2027-01-01 | | client: licence, README, community files, CI, generic names |
| [4333045](https://github.com/PuyaYavari/Huddle_Root/commit/43330454982036a8fcdb1de80a9f728a24653578) | Huddle_Root | 2027-01-01 | | Root: README, docs/, licence, community files, templates |

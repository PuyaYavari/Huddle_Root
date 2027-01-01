# Open source

**Status:** Discussing (started 2027-01-01) · **Projects:** root, host, hub, client

## Goal
Make Huddle an open-source project anyone can use: the documents someone needs to understand it, set it up and contribute, a licence, and the repos protected so nobody but the owner changes `master` without review.

## What Puya said (2027-01-01)
- "I am planning to make huddle an open source project that anyone can use. Add all the necessary documents to the repo so one can easily understand and use it."
- "Also I guess we need to protect the repo so anyone can not push stuff to it."

## Where it starts (2027-01-01)
- The four repos (Huddle_Root, huddle_host, huddle_client, huddle_hub) are already public on GitHub, with no licence (so nobody may legally use the code yet), READMEs of a few lines, no branch protection or rulesets, and Puya as the only collaborator.
- The current files carry some of Puya's own details: the Tailscale name and IP of Puya's machine (root and hub CLAUDE.md, a test, an example in an error message); the commit history carries Puya's commit email (already public).

## Decisions
| # | Decision | Why |
|---|---|---|
| 1 | **MIT licence** in every repo. Dropped: Apache-2.0, AGPL-3.0, GPL-3.0 | Recommended and chosen (2027-01-01): short, permissive, the usual choice for developer tools |
| 2 | **Keep the four repos with submodules**; the docs explain cloning with submodules, and each repo gets its own licence and README. Dropped: one repo with the history merged in and the old repos archived | Puya (2027-01-01), reason not recorded |
| 3 | **`master` protected in every repo: changes from others only through a pull request Puya approves, with the tests passing; no force-push or deletion; Puya can bypass** (so Puya, and Claude working for Puya, keep pushing to `master` directly). Dropped: pull requests for everyone, Puya too; only blocking force-push and deletion | Recommended and chosen (2027-01-01) |
| 4 | **Documents:** a README with a quick start and a full setup guide; a user guide and architecture docs; CONTRIBUTING, SECURITY, CODE_OF_CONDUCT and issue/PR templates. Not now: a CHANGELOG and GitHub releases with the installer | Recommended and chosen (2027-01-01); releases not picked, reason not recorded |

## Open questions
- Puya's own details in the current files, and the machine-specific parts of the CLAUDE.md files.
- Where the docs live; CI for "tests passing"; how vulnerabilities and conduct reports reach Puya.

## Sub-features
To be decided at the breakdown.

# Contributing to Huddle

Thanks for your interest. Bug reports, fixes, docs and feature ideas are all welcome.

## How changes are made here
Huddle is built **discussion first**: every feature is talked through and written down as a feature document before any code is written. The documents record each decision, the reason for it, and the alternatives that were dropped. They are in `features/` of each repository. Reading the feature logs is the fastest way to learn why something works the way it does.

So:
- **A new feature or a change in behaviour** starts as an issue (**Feature proposal**). We discuss it there. Once it's agreed, it gets a feature document, and then code. Please don't open a large pull request for a feature nobody has discussed: it may not fit, and the work would be lost.
- **A bug fix, a docs fix, a test, or a small clean-up** can go straight to a pull request. If the fix changes behaviour in a way people would notice, open an issue first.
- **A security problem** never goes in a public issue. See [SECURITY.md](SECURITY.md).

Every pull request needs the maintainer's approval and passing checks before it's merged.

## Where the code is
Huddle is four repositories: this root repository (the product docs) and three code repositories, included as git submodules. Open an issue or pull request in the repository the change belongs to:

| Change | Repository |
|---|---|
| The agent, questions and routing, commands, git, the protocol | [huddle_host](https://github.com/PuyaYavari/huddle_host) |
| Accounts, access, projects, forwarding, phones' sign-in and notifications | [huddle_hub](https://github.com/PuyaYavari/huddle_hub) |
| The desktop app and the phone app | [huddle_client](https://github.com/PuyaYavari/huddle_client) |
| Product docs, guides, product-wide features | [Huddle_Root](https://github.com/PuyaYavari/Huddle_Root) (this one) |

A change that spans several repositories goes in one pull request per repository, linked to each other. Merge order: host, then hub, then client, then the root's submodule pointers.

## Building and testing
You need Node.js 24 or newer and git. On Windows, all the tests can run. The host and the hub also build elsewhere.
```powershell
git clone --recurse-submodules https://github.com/PuyaYavari/Huddle_Root.git Huddle
cd Huddle\host;   npm install; npm test                 # the protocol and the host
cd ..\hub;        npm install; npm test                 # needs the host built
cd ..\client;     npm install; npm test                 # needs the host and the hub built
npm run build:app; npm run build:mobile; npx playwright test   # end to end (Windows, Edge)
```
The tests don't call Claude: the lead is replaced by a scripted stand-in. You don't need a Claude account to contribute.

Each repository's `CLAUDE.md` describes its code structure and conventions. It is written for Claude Code, but it is a good map for people too.

## Conventions
- **TypeScript, strict, ESM.** Follow the style of the surrounding code. There is no formatter config: keep diffs small and don't reformat files you aren't changing.
- **Tests with every change.** Vitest for the host, the hub and the client core; React Testing Library for screens; Playwright end to end.
- **Protocol changes** go in `host/protocol` first. A new field or message type is a minor version change, and anything that breaks older apps is a major one.
- **Database changes** are a new numbered migration. Never edit one that has shipped.
- **No tokens or invite codes in logs.** Text from the lead is shown as text, never as HTML.
- **Docs are part of the change**: update the `CLAUDE.md` and the guides in `docs/` when behaviour changes.
- **Examples and test data** use neutral names (Alice, Bob, Game, Notes), never real people or projects.

## Pull requests
- Keep one change per pull request and describe what it changes and why.
- Link the issue it fixes or the feature it belongs to.
- Say how you tested it.
- Use commit messages that say what changed, in the present tense ("Fix the Next button wrapping on phones").

By contributing, you agree that your contributions are licensed under the [MIT licence](LICENSE).

## Code of conduct
Everyone taking part is expected to follow the [code of conduct](CODE_OF_CONDUCT.md).

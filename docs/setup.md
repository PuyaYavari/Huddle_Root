# Setting up Huddle

This guide sets up a hub on one machine, adds a project, and brings a team in. It takes about half an hour, most of it spent on builds.

**Words used here**
- The **hub machine** runs Huddle: the hub, one host per project, and the agents. It is usually the owner's PC.
- The **hub owner** runs the hub: they add projects and people.
- Each project has **owners**, who approve the lead's outward steps, and **developers**, who answer questions and run commands.

## 1. Before you start
On the hub machine:
- **Node.js 24 or newer** (`node --version`). Huddle uses Node's built-in SQLite.
- **git** on the PATH.
- **Claude access** for the agents, one of:
  - a **Claude subscription**: install Claude Code and run `claude login` once on this machine. This is the default.
  - an **Anthropic API key** in the `ANTHROPIC_API_KEY` environment variable (see [Billing](#billing) to switch).
- **Tailscale**, installed and signed in. Note the machine's Tailscale address (`tailscale ip -4`, something like `100.x.y.z`).

Every teammate installs Tailscale and joins your tailnet, or you share the hub machine with them from the Tailscale admin console.

## 2. Build Huddle
```powershell
git clone --recurse-submodules https://github.com/PuyaYavari/Huddle_Root.git Huddle
cd Huddle\host
npm install
npm run build              # the host and the protocol; the hub and the client use them
cd ..\hub
npm install
npx tsc -p .
cd ..\client
npm install
npm run dist               # the Windows installer in client\release
npm run build:mobile       # the phone app in client\out\mobile
```
If `npm install` in `client` leaves Electron without its binary, run `node node_modules/electron/install.js`.

## 3. Publish the app to the hub
```powershell
cd ..\hub
node dist/cli.js publish-app
```
This copies the installer and the phone app into the hub's data folder. The hub serves them from then on. Run it again after each new build: connected desktop apps are offered the update, and phones load the new version the next time they open.

## 4. Start the hub
```powershell
node dist/cli.js start --owner <your name>
```
The hub listens on port 7420, on `127.0.0.1` and on the machine's Tailscale address. On the first start, nobody is at the hub yet, so it prints a **single-use invite code for you**. Keep the window open, or run the hub in the background.

Options:
- `--local-only`: listen on `127.0.0.1` only (for trying it alone).
- `--https-name <machine>.<tailnet>.ts.net`: the phones' address, if the hub can't find it on its own (see [Phones](#phones)).
- `--no-lead`: start the hosts without Claude (for testing).

`node dist/cli.js status` lists the projects, the people and their access.

Its data is in `%LOCALAPPDATA%\Huddle\hub` (or `HUDDLE_HUB_HOME`). Each project's data (its record, the lead's notes, `host.json`) is in a folder of its own under `%LOCALAPPDATA%\Huddle\host`.

## 5. Install the app and sign in
On the hub machine (or any machine in the tailnet), open `http://<the hub's Tailscale address>:7420/download` and install Huddle.

The installer isn't signed, so Windows may say "Windows protected your PC" the first time. Choose **More info → Run anyway**.

Start Huddle, enter the hub's address and your invite code. You are now the hub owner, and the app shows **Hub** in its sidebar.

## 6. Start or add a project

### A new project
In **Hub > Projects**, choose **Start a project** and give it a name. The app suggests a folder on the hub's computer. Then:
1. You talk the project through with its lead: what it is, who it's for, and its parts.
2. The lead shows a setup card. You can change the folder and repository names there; for anything else, tell the lead. **Show the setup** asks for the card at any time.
3. **Create the project** makes the structure: a root repository with the product's documents, and a submodule for each part (or one repository, if you chose that). Documents only, no code.
4. The lead writes what you discussed into the documents. The project then opens, and the lead asks about its first feature.

**Create on GitHub** uses the [GitHub command line](https://cli.github.com) (`gh`) on the hub's computer: install it there and run `gh auth login`. Git there also needs your name and email. Without GitHub the project stays on the hub's computer and works fully; **Publish to GitHub** on its card creates the repositories later.

If a step fails, the app says why and lets you try again. Huddle never deletes anything on GitHub.

### An existing project
It must be a git repository **with a remote**. The lead pulls, commits and pushes there, after the owner approves the push.

In **Hub > Projects**, choose **Add an existing project**. Give it a name and its root folder.

If the folder has no `huddle.json` yet, the hub offers a starter. Edit it to list the commands developers may be asked to run, and save it. [huddle.json](huddle-json.md) explains the fields. Commit it to the repository, so everyone's copy has it.

### Each project's settings
The project's card sets:
- **Stop after _N_ min idle**, or **Always on**. A stopped project starts again when someone opens it.
- **Model** and **Effort** for the lead and the builder (empty: the defaults).
- **Builder**: whether the lead may hand implementation work to a second agent.

**The project's `CLAUDE.md` steers the lead.** The lead and the builder follow it for the development process: how features are discussed and documented, branches, tests, commits, and which outward steps (pushes, releases) it hands over. Any step it doesn't hand over needs an owner's approval in the app. Without a `CLAUDE.md`, the agents start from Huddle's built-in instructions only. A `CLAUDE.md` that describes a discussion-first process works best. The root `CLAUDE.md` of this repository is an example: it is the process Huddle itself is built with.

## 7. Invite people
In **Hub > Users**, choose **Invite someone**. Enter their name and pick their role per project: *no access*, *developer* or *owner*. The app creates an invite message with the hub's address and a single-use code. Send it to them however you like.

They install the app from the download page and paste the message. **Hub > Access** changes who may open which project later. **Hub > Users** revokes a person or one of their devices.

When a developer opens a project for the first time, the app asks for a folder. It clones the codebase there from the hub and keeps it in step with the lead's commits. Developers try changes in that copy and send them to the lead as recommended changes. They never push from it.

## Phones
The phone app is a PWA. Browsers allow its fingerprint lock and notifications only over HTTPS. Tailscale provides the HTTPS for free, inside your tailnet:
1. In the Tailscale admin console, under **DNS**, turn on **MagicDNS** and **HTTPS certificates**. Certificates are published in public certificate logs, so your machine's name and your tailnet's name become public. Nothing else does.
2. On the hub machine, forward HTTPS to the hub:
   ```powershell
   tailscale serve --bg --https=443 http://127.0.0.1:7420
   ```
   The desktop apps keep using `http://<address>:7420`.
3. **Hub > Projects** shows whether phones are ready.

Each person adds their phone from the desktop app: **Settings > Phone > Add a phone** shows a QR code, valid for 10 minutes. Scanning it opens `https://<machine>.<tailnet>.ts.net/m/`. The phone needs Tailscale connected and a screen lock, for the fingerprint. Then install it with **Install app** in Chrome.

A person is connected from one device at a time. Opening the app on the other device offers **Use here**. Work that needs a PC waits for their PC and is listed on the phone as **Waiting for your PC**.

## Billing
Each project's agents use Claude through the hub machine. Set this in the project's `host.json` (in its data folder, see step 4):
```json
{ "billing": "subscription" }
```
- `"subscription"` (the default): the machine's Claude login (`claude login`).
- `"apiKey"`: the `ANTHROPIC_API_KEY` environment variable of the hub's process.

When a usage limit is reached, the hub pauses the agents and resumes them when the limit resets. The owner sees the usage in the app.

## Updating Huddle
```powershell
git pull; git submodule update --init
cd host; npm install; npm run build
cd ..\hub; npm install; npx tsc -p .
cd ..\client; npm install; npm run dist; npm run build:mobile
cd ..\hub; node dist/cli.js publish-app
```
Then restart the hub. Projects that are running are stopped and start again when opened. Each host keeps its data across versions: store changes are numbered migrations.

## Troubleshooting
- **The app can't reach the hub**: check that Tailscale is connected on both machines and that the address is the hub machine's Tailscale address. On the hub machine itself, `http://127.0.0.1:7420` works too.
- **A project fails to start**: its card in Hub > Projects shows the error. Common causes: the folder isn't a git repository with a remote, or `huddle.json` doesn't parse.
- **The lead doesn't answer**: check the Claude login on the hub machine (`claude login`), or the API key if `billing` is `apiKey`.
- **The phone shows "Waiting for Tailscale"**: Tailscale isn't connected on the phone.
- **The hub's window stops showing new lines** and its title starts with "Select": someone clicked in it, and Windows holds its output. The hub keeps working; press Esc in the window to see the lines.
- The hub's log is `hub.log` in its data folder.

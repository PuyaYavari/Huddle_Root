# Using Huddle

This guide is for the people who work with a project's lead: **developers**, and **owners**, who can also approve the lead's outward steps. Setting up a hub is in [Setup](setup.md).

## Joining
You get an invite message from the hub owner with the hub's address and a single-use code.
1. Install Tailscale and join the tailnet you were invited to.
2. Open the download page from the message (`http://<hub>:7420/download`) and install Huddle. If Windows says "Windows protected your PC", choose **More info → Run anyway**. The installer isn't signed.
3. Start Huddle and paste the invite message.

The app shows the projects you may open. The first time you open a project, pick a folder for your copy of its codebase. The app clones it from the hub and keeps it at the lead's latest commit.

Closing the window keeps Huddle running in the tray, so you are told when questions arrive. Quit from the tray icon's menu. The app updates itself from the hub.

## The sidebar
| Section | What's there |
|---|---|
| **Questions** | The lead's questions for you, in batches |
| **Commands** | Commands the lead wants to run on your machine, their output, and your test notes |
| **Changes** | Send the edits you made in your copy to the lead |
| **Messages** | Messages between you and the lead |
| **Progress** | The project's features and their status |
| **Planning** | Topics to discuss with the lead, and the plan order |
| **Owner** | Approvals, open questions, activity, build jobs (owners only) |
| **Hub** | Projects, users, access and activity (the hub owner only) |

The bottom bar shows the project, who is online, your role, failed checks, **Settings** and the app's version.

## Answering questions
The lead asks in small batches of related questions. For each question:
- pick an option (the lead's recommendation is marked **Recommended**), or write your own under **Other**. Some questions allow several options;
- **Skip** it with a reason, if you can't answer it;
- **Ask someone else** to hand it on to another person;
- **Ask the lead about this**, when the question is unclear. The lead answers, and may change the question.

**Review** shows all your answers before you send the batch. **Stop here…** sends what you have answered and returns the rest. If you leave a batch unanswered too long (60 minutes by default), its questions become available to everyone again. You can still get them yourself until someone else takes them, and the answers you had chosen on that device are filled in again.

Questions that build on an earlier answer usually come to the person who gave it. Unrelated questions go to whoever is free, so several people can work on one feature at once.

## Commands
When the lead needs something run on your machine, such as starting the game or running the tests, **Commands** shows the command, the folder and why. Nothing runs until you allow it:
- **Run** runs it once. For a named command from `huddle.json`, you can also choose to always allow it. If its text changes later, the app asks again.
- **Decline…** tells the lead why not.

The output streams in. When the command ends, the output and the files it lists go back to the lead. While you test, write what you see into the notes box and send it as often as you like.

Commands run in your copy at the commit the lead asked for. The app stashes your local edits first.

## Recommending changes
Edit files in your copy to try things. Then, in **Changes**, review the diff, say what it does and **send** it. The lead decides what to take, and the outcome shows under **Past recommendations**. Never commit or push from your copy: the app blocks it. The lead commits.

If you run the app on the hub machine itself, it works in the codebase directly, so there is nothing to send.

## Progress and planning
**Progress** lists the features the lead keeps track of, grouped, with their status and description. Select one to see its questions.

**Planning** has:
- **Topics**: conversations with the lead about the project's direction ("Feature order", "Future of the project", or a new topic). The lead can answer with a **proposal** that an owner applies or rejects.
- **Plan order**: the agreed next features. Owners reorder them by dragging the grip, or with the arrows on a phone. Select a feature to discuss it.

## What the agents are doing
While the builder or the lead works, the status bar (on a phone: the line under the title) says what it is doing, such as "Builder: edited Needs.java · 0008 offline villager life". It says "thinking" when the agent has taken no step for a while, and "waiting for …" when it waits for an answer, an approval or someone to try a build. Select the line to open the details: both agents, and the builder's progress notes. Owners also see each step and the token use and cost of each run of the last 7 days.

While nothing waits for you, **Questions** shows what is being built instead of the batch button. In **Progress**, the feature being built shows **Building**, with its progress notes. Project cards show **Building** or **Lead working**. You get a notification when a build is ready to try; owners also get one when the agents stop (the builder ends without finishing, or the usage limit). In **Owner > Build jobs**, a failed job says why, and opens to the end of its output.

## For owners
**Owner** has four tabs:
- **Approvals**: outward steps the lead wants to take that the project's `CLAUDE.md` doesn't hand over, such as a push or a release. Approve or decline each one, with a note.
- **Open questions**: every open question by feature, who has it, and since when. You can hand a question on.
- **Activity**: what happened and who did it.
- **Build jobs**: the builder's and the test queue's work.

## For the hub owner
**Hub** has four tabs:
- **Projects**: start a new project (you discuss it with its lead, then Huddle creates it; only you see it until it is ready) or add an existing one, start or stop one, idle time, model, effort, builder; whether phones are ready.
- **Users**: invite people, see each person's PC and phone, revoke a device or a person.
- **Access**: who may open which project, and as what.
- **Activity**: the hub's log of sign-ins, invites and changes.

## On your phone
In the desktop app, open **Settings > Phone > Add a phone** and scan the QR code with your phone. It is valid for 10 minutes. Tailscale must be connected on the phone. Install the app with Chrome's **Install app** and allow notifications.

<img src="images/phone.png" alt="A question batch on the phone, with what waits for the PC above it" width="300" align="right">

The phone app has the same sections in a menu. It locks with your fingerprint or screen lock each time it opens. It can answer questions, read and write messages, follow progress, take part in planning, handle approvals and do the hub owner's work.

Anything that needs your codebase or a build waits for your PC: commands, trying a build, recommended changes, and questions the lead marked as needing a PC. These are listed under **Waiting for your PC**. When you next open Huddle on your PC, it shows what waited. If you stay on the phone, someone else on a PC can take such a question after the hand-on time.

You are connected from one device at a time. Opening Huddle on the other device offers **Use here**. If you lose your phone, remove it in **Settings > Phone** on your PC, or ask the hub owner to revoke it.

## Settings
**Settings** has your identity and role, the checks from `huddle.json` (tools and versions), the folder of your copy (**Open folder**, move it), the theme, starting with Windows, the phone, and **Sign out of the hub**.

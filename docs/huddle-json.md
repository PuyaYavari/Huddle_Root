# huddle.json

A project's shared Huddle settings, in `huddle.json` at the root of its codebase. It is committed with the code, so everyone works from the same settings. The host reads it each time it needs it, so a committed change takes effect without a restart.

When you add a project that has none, the hub offers a starter guessed from the folder (Gradle, npm, Flutter, Python). You edit the starter before it's saved.

## Example
```json
{
  "commands": {
    "build": "gradlew build",
    "test": { "run": "gradlew test", "cwd": "game", "files": ["build/reports/tests/"] },
    "run-game": { "run": "gradlew runClient", "cwd": "game", "files": ["run/logs/latest.log"] }
  },
  "requires": { "java": ">=21" },
  "handOnMinutes": 60,
  "ageLimitMinutes": 15
}
```

## Fields
### `commands`
The named commands the lead may ask a developer's app to run. Each entry is either a command line as a string, or an object:

| Field | Meaning |
|---|---|
| `run` | The command line. It runs in a shell on the developer's machine (cmd on Windows). |
| `cwd` | Optional: the folder inside the codebase to run it in. The default is the root. |
| `files` | Optional: files or folders, relative to `cwd`, to send back to the lead after the command ends (logs, test reports). |

The lead can also ask for a one-off command that isn't listed. The developer's app shows every command before it runs. For a named command, the developer can choose to always allow it. That choice holds only while the command's text stays the same, so a changed command asks again.

Commands run in the developer's copy of the codebase, at the commit the lead asked for. The app stashes the developer's local changes first.

### `requires`
The tools the commands need on a developer's machine, with a minimum version. The app checks them when the project opens and shows what's missing.

| Tool | Checked with |
|---|---|
| `java` | `JAVA_HOME`'s `java` first, then `java` on the PATH |
| `node` | `node` |
| `python` | `python` |
| `dotnet` | `dotnet` |

Versions are written as `">=<version>"`, e.g. `">=17"` or `">=3.13"`.

### `handOnMinutes`
Default **60**. A batch of questions that isn't answered within this time is taken back, and its questions are offered to everyone again, including the person who had them. A question kept for a person who is away is handed on after this time too. Questions addressed to one person by name wait for them instead; only an owner can hand those on.

### `ageLimitMinutes`
Default **15**. Questions are normally routed to the person already working on that topic. A question that has waited longer than this goes to whoever is free first.

## Settings that aren't here
Settings that are only about the hub machine stay out of the repository:
- In **Hub > Projects**: idle stop, always on, model, effort, builder.
- In the project's `host.json`, in its data folder: `billing` (`"subscription"` or `"apiKey"`). See [Setup](setup.md#billing).

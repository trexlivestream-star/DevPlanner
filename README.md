# Dev Planner

Dev Planner is a desktop app for building software with a coding agent. It keeps your plans, decisions and progress in the project folder so you can pick up where you left off, even in a fresh chat.

Suppose you're building a recipe app. You decided it should work offline, finished the recipe editor and still need to test search. Open Dev Planner to see that progress. Open the same folder in your coding agent and it can read those decisions before suggesting the next step.

**[Download Dev Planner](https://github.com/trexlivestream-star/DevPlanner/releases/latest)** · [Installation guide](INSTALLATION.md) · [Start your first project](#start-your-first-project)

## Choose your download

Open **Assets** on the latest release and pick the file for your computer.

| Your computer | File to choose |
| --- | --- |
| Windows 11 (x64) | The installer ending in `Windows-x64-Setup.exe` |
| macOS 14 or later (Apple Silicon) | The disk image ending in `macOS-arm64.dmg` |

Read the [installation guide](INSTALLATION.md) before opening the file. It covers checksums, system requirements and signing. The other downloads support updates and verification.

## Start your first project

1. **Create your first profile** in Dev Planner, then choose **New Project**.
2. Name your project, choose its type and select separate parent folders for the project and backups. You can leave **Work with an advisor** unchecked to start with just your coding agent.
3. Choose **Review project**, check the folder paths and select **Create project**.
4. Open the newly created project folder in a coding agent such as Codex. Choose the folder that contains `AGENTS.md`. Paste this into a new chat.

```text
Read AGENTS.md and the project files it points to. In plain language,
explain what Dev Planner does, how we'll work together and which
decisions are mine. Show me where to see progress in the app.
Then ask me what I want to build. Don't change any files yet.
```

You can start with a rough idea. The folder already includes instructions, project templates and skills that help your agent work with the files. You can use the **Development Guide** to see what comes next.

## How you work together

- **You** choose the goal, approve changes and decide when the work is ready.
- **Your coding agent** reads the project, asks questions, makes the changes you authorize and records what it checked. Use your own agent separately from Dev Planner.
- **Dev Planner** shows your project files, decisions and progress. Open **Passes** to see what changed during each round of work.

If you prefer to discuss ideas in a separate chat, select **Work with an advisor** when creating the project. Attach `Framework/ADVISOR.md` to that chat. The advisor helps you prepare a prompt for your coding agent. You choose what to share between them.

## Your files and updates

You can work with local project files offline. Dev Planner doesn't run an AI or create backups for you. Your coding agent has its own data settings. Optional local network pairing shares account labels, status and timers. It leaves projects on each computer.

The installed app checks GitHub daily by default. Change this setting or select **Check now** under **App Settings → This device**. You decide when to install an update.

Dev Planner is a personal project, shared for anyone who wants to try it. This repository hosts downloads and guides. It comes without a support commitment or warranty.

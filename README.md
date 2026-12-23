# Dev Planner

**Dev Planner is a desktop hub for managing software projects with AI coding agents.** It combines a project overview with a versioned **Development Framework** that guides how agents plan, implement and verify changes.

[Download for Windows or Mac](https://github.com/trexlivestream-star/DevPlanner/releases/latest) · [Installation guide](INSTALLATION.md) · [Start your first project](#start-your-first-project)

I built Dev Planner because the longer a project ran, the harder it was to pick up where I left off. The code showed me what we'd built. The reasons behind our decisions, test results and next steps were scattered across conversations.

## Pick up where you left off

You review and edit project records in the app. In a fresh chat, your coding agent can follow `AGENTS.md` to the same plans, decisions and reports in your local project folder. You can also share a snapshot with an advisor.

| Your question | Where to look |
| --- | --- |
| Where does the project stand? | **Overview** shows progress and open issues. |
| What's next? | **Development Guide** walks you through the current phase and what to review. |
| Why did we choose this approach? | **Workflow → Decisions** shows the reasoning behind each choice. |
| What changed and how was it tested? | **Passes** lists the original work reports. |

## A repeatable workflow for coding agents

The framework includes reusable prompts, agent skills and seven editable phases. The first five include checklists from initial idea through project setup. You define what counts as done for implementation and maintenance.

Each round of work is called a **pass**. The same guardrails apply across sessions.

- **Stay within scope.** If you ask for a plan, the agent waits for approval before implementing it. Adding dependencies or deleting data also requires your permission.
- **Match checks to risk.** For documentation, the agent checks examples and links. For storage changes, it tests whether existing data survives.
- **Record the outcome.** The agent documents changes, test results and outstanding work. You decide when to accept a milestone.

You can customize the framework and reuse named versions across projects. **App updates preserve your project's rules.** You review and approve rule changes separately in **Project Settings → Framework**.

> **How I use this to build Dev Planner**
>
> In [version 1.1.1](https://github.com/trexlivestream-star/DevPlanner/releases/tag/v1.1.1), I updated the advisor instructions. The pass report shows exactly what happened in older projects. Canceling left every file untouched. A local edit blocked replacement. Approving the update on an unchanged project affected only the advisor instructions and framework metadata.

## Start your first project

1. [Install Dev Planner](INSTALLATION.md) on Windows 11 (x64) or macOS 14 or later (Apple Silicon).
2. Create a profile and choose **New Project**. Name your Desktop or Mobile project and choose separate parent folders for the project and backups.
3. Choose **Review project**, check the paths and select **Create project**.
4. Open the folder containing `AGENTS.md` in a coding agent such as Codex. Try this in a fresh chat.

```text
Read AGENTS.md and the files it points to. Explain Dev Planner in
plain language. How is this project organized? What can you do on
your own, and when do you need my approval? Show me how we'll track
progress, then ask what I want to build. Don't change any files yet.
```

### Optional advisor

Start with one coding agent or select **Work with an advisor** during setup. Attach `Framework/ADVISOR.md` to a separate chat. Use **Export context → Current state** to preview what you share.

The advisor helps you weigh alternatives and prepares a planning or implementation prompt. You can bring the coding agent's questions back in one copyable block.

---

Dev Planner works offline. You manage backups and run your agents separately. The framework provides written instructions. Your agent's tools control access to files and commands.

Dev Planner is a personal project shared with anyone interested. This repository hosts downloads and guides without a support commitment or warranty.

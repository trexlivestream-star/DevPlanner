# Dev Planner

**Start, build and manage software projects with your coding agent.**

Dev Planner is a desktop workspace for developing software from the first idea through release and maintenance. As the **Product Owner**, you decide what to build, set priorities and review the results. Your coding agent uses the **Dev Planner Framework** to turn those decisions into a plan, implement features, test them and keep the project records up to date.

**Keep using your preferred coding agent.** Describe what you need in plain language. The agent works directly in your project folder, even when the desktop app is closed. Dev Planner reads the same files to show what's ready, what's still open and why decisions were made. There's no separate tracker to maintain.

[Download for Windows or Mac](https://github.com/trexlivestream-star/DevPlanner/releases/latest) · [Installation guide](INSTALLATION.md) · [Start your first project](#start-your-first-project)

## How a project takes shape

When you create a project, Dev Planner sets up the local folder, templates and agent instructions. The standard workflow has seven editable phases. Each phase has goals, expected deliverables and a prompt that includes the current project context.

| Project phases | How you and your coding agent work together |
| --- | --- |
| **Ideation** and **Product Concept** | Start with a rough idea. Your agent asks questions and helps you define who the product serves, how it should work and what belongs in the first version. |
| **Visual Design** and **Technical Planning** | Review screen flows, design rules and technical choices. Your agent records the decisions and breaks the agreed scope into manageable pieces of work. |
| **Development Setup** and **Implementation** | Your agent sets up the development environment, builds features and tests them against agreed requirements. Review the results before approving a release. |
| **Maintenance** | Use earlier decisions, reports and open issues to plan fixes and new versions. Your agent checks that changes preserve existing behavior. |

## The Dev Planner Framework

The framework gives coding agents a consistent process to follow across projects and sessions. It includes **skills**, reusable instructions for tasks such as reviewing an interface or verifying a change. It also sets **guardrails** for each agreed round of work, called a **pass**.

- **Before making changes**, the agent reads the current project state, relevant decisions and acceptance criteria. If you ask for a plan, the agent waits for approval before implementing it.
- **During implementation**, the agent follows the project's design and technical standards. It needs your approval to add dependencies, change the architecture or delete data.
- **During testing**, the agent checks the changed behavior and anything that depends on it. Changes that could affect stored data or several features require additional checks.
- **At the end of the pass**, the agent updates the project records and writes a report covering what changed, which checks passed or failed and what remains unverified.

**Framework versions** let you customize the rules and reuse them across projects. Each project keeps its chosen version when you update the desktop app. You review and approve rule changes separately in **Project Settings → Framework**.

### Example of a feature request

> Add autosave to the editor. Drafts should stay on this device and still be there after the app restarts.

Your agent checks the existing storage design and asks what should happen if a save fails. You decide to keep the draft open and offer a retry. The agent records that decision, implements the feature and tests both restart and failure recovery.

Weeks later, **Workflow → Decisions** explains why the editor offers a retry. **Passes** shows which scenarios the agent tested. A new coding session can start from the same records, even if the original conversation is gone.

## Your workspace as Product Owner

You can review the whole project in one place. When work meets your criteria, mark it complete in the app or ask your agent to update the checklist. You decide when to accept a milestone.

| Workspace area | What you can review |
| --- | --- |
| **Overview** and **Development Guide** | Current progress, the latest work, outstanding issues and the next step. |
| **Workflow** | The criteria for each phase, the reasons behind decisions and the status of each milestone. |
| **Passes** | The original report for each round of work, including test results and remaining issues. |
| **Resources** | Product specifications, technical choices, project files, design standards, reference images and agent skills. |
| **Management** | Integrations, costs, issues, obligations and backup records. |

## Start your first project

1. [Install Dev Planner](INSTALLATION.md) on Windows 11 (x64) or macOS 14 or later (Apple Silicon).
2. Create a profile and select **New Project**. Choose **Desktop** or **Mobile**, name the project and select separate parent folders for the project and backups.
3. Choose **Review project**, check the paths and select **Create project**.
4. Open the new folder containing `AGENTS.md` in your coding agent. Paste this into a new conversation.

```text
Use Dev Planner for this project. Read AGENTS.md and the project
files it points to. Explain what Dev Planner does, how you'll use
the framework, which decisions need my approval and where to see
progress. Use plain language. Then ask what I want to build.
Leave the project files unchanged for now.
```

### Optional advisor

You can work directly with your coding agent or select **Work with an advisor** during project setup. Attach `Framework/ADVISOR.md` to a separate chat. Use **Export context → Current state** to preview and share the project context you choose.

The advisor helps you compare options and prepares a prompt for planning or implementation. The prompt asks your coding agent to return any questions in one copyable block. You can take them back to the advisor and discuss alternatives before deciding.

### Local files and permissions

Dev Planner works offline. Your coding agent runs separately and needs access to the project folder. The framework sets working rules, while your agent's tools control file and command permissions. You can track backups in Dev Planner and use your own tools to create them.

This repository hosts Dev Planner downloads and guides. The software is provided without a support commitment or warranty.

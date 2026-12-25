**AI Transformation** is a delivery workbench built as an extension of official VS Code. It brings a project's
living wiki, backlog, repositories, pipelines and evidence into one place, for developers and project managers
alike. Later, project intelligence comes from Causal Companion, where every claim links to its evidence.

It is early work. Today the extension reads GitHub and Azure DevOps wikis in their own page order and edits their pages as
they look, gives VS Code the
Causality Tools look with a Home page and a one-click setup, and has a Studio side bar, an Overview dashboard and a
made-up demo project. From a project file, which says what a project is made of, the Overview shows the project's
repositories and, once the person signs in, its sprint and pipelines from Azure DevOps and its pull requests from Azure
DevOps and GitHub. **New project** makes that file from pasted addresses, clones what is missing and sets up Claude Code, so
that Claude knows where everything is. It can also ask Claude Code for a report on the team's work. The other sections are shown as not available until each has a data source. Code: [Causality-Tools/AI-Transformation](https://github.com/Causality-Tools/AI-Transformation).

## Principles

- **Official VS Code, never a fork.** Only the public extension API, so Microsoft's updates keep flowing.
- **Useful without AI.** Opening a project, reading its wiki and seeing its status need no model. Setting up Claude and Team
  Skills are for those who use it.
- **Honest data.** Every figure shows its source and when it was read. Nothing planned is shown as live, and
  nothing made up is shown as real.
- **Public repository.** Fixtures and demo data are made up; deployment details live elsewhere.

## Pages

- [Backlog](Backlog): the epics and tickets, in order, with their state.
- [Decisions](Decisions): the architecture decisions.
- [Project Setup](Project-Setup): from pasted addresses to a folder that the person and Claude can both work in.
- [Wiki Backlog](Wiki-Backlog): how a backlog kept in a wiki is written, and how it is tracked.
- [Studio](Studio): the look, Home and setup, the side bar, the Overview, repositories, the backlog, pull requests, pipelines, Status, the demo
  project, the project file and their messages.
- [Agent Skills](Agent-Skills): the Claude Code skills a project has and could be given, switched off and on, improved and written with Claude.
- [Design System](Design-System): tokens, contrast and colour themes.
- [Publishing](Publishing): how a version reaches people.
- [Baseline](Baseline): the Wiki Viewer as the product started from it, and what must keep working.

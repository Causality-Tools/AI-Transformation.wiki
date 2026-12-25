The one ordered backlog. Work goes in arcs, each built end to end before the next starts.

## Epics

| Epic | Priority | Exit condition |
|---|---|---|
| E0 Baseline | P0 | The starting point recorded and protected by tests ([Baseline](Baseline)) |
| E1 Brand and shell | P0 | Design tokens, themes, the Studio entry, Home and setup, Overview and Wiki, a made-up demo project |
| E2 Project composition | P0 | Project manifest and schema, safe checkout planning, a real multi-folder workspace opens, developer and PM modes |
| E3 Delivery connectors | P0 | Read-only Azure DevOps backlog, repositories and pipelines, and pull requests from Azure DevOps and GitHub, each with its source and freshness |
| E4 Installer | P0/P1 | A verified launcher that installs, repairs and updates |
| E5 Production workbench | P1 | A real project pilot, authorised backlog edits, quality evidence, search, accessibility, reporting |
| E6 Security and rollout | P1 | Threat model, policy, cache and revocation, audit, release rings, support |
| E7 Companion integration | P2 | A pinned contract with Causal Companion; deterministic and System 1 routing; grounded answers; wiki proposals |
| E8 Project graph | P2 | Traceability, impact analysis and provenance, scoped to one project |
| E9 Client-facing experience | P2 | Approved report export, then an authenticated web view with its own data boundary |

## Where each ticket stands

Nobody types it: it is worked out from the line under each ticket's title ([Wiki Backlog](Wiki-Backlog)). **Done** names the
commits, once the tests pass and the documentation is current. What a person or a real system must still show is its **Then**,
and until somebody has tried it and **Checked** says who, the ticket is *in test*. A ticket nobody has agreed yet waits for the
owner's yes.

<!-- order -->

| # | Story | Milestone | Where it stands |
| --- | --- | --- | --- |
| 1 | [AT-001 Capture baseline](#at-001-capture-baseline) | – | Done 747c4e9 |
| 2 | [AT-002 Architecture ADR](#at-002-architecture-adr) | – | Done 945d325 |
| 3 | [AT-003 Design system](#at-003-design-system) | – | In test 953f49d, 9996a6c |
| 4 | [AT-004 Studio navigation](#at-004-studio-navigation) | – | In test 28a6b1c, 3137ef2 |
| 5 | [AT-005 Overview vertical slice](#at-005-overview-vertical-slice) | – | In test 123fa86, b8722c4 |
| 6 | [AT-021 Brand shell and setup](#at-021-brand-shell-and-setup) | – | In test de891f6, 7bcb138, 90fe08f, 9e02ca6 |
| 7 | [AT-006 Manifest contract](#at-006-manifest-contract) | – | Done 08db935, 64f51ad |
| 8 | [AT-022 Project and repositories on the Overview](#at-022-project-and-repositories-on-the-overview) | – | Done 78c6746, 5e35869 |
| 9 | [AT-009 Provider contract](#at-009-provider-contract) | – | Done a32394b |
| 10 | [AT-010 Azure DevOps sign-in and backlog](#at-010-azure-devops-sign-in-and-backlog) | – | In test 1282b8c, 5e35869, bcc301a |
| 11 | [AT-023 Team report from Claude Code](#at-023-team-report-from-claude-code) | – | Done d1d39bd |
| 12 | [AT-024 Team Skills section](#at-024-team-skills-section) | – | In test d1d39bd |
| 13 | [AT-011 Azure DevOps pull requests](#at-011-azure-devops-pull-requests) | – | In test 1ba4bfd |
| 14 | [AT-025 Azure DevOps pipelines](#at-025-azure-devops-pipelines) | – | In test e04043a |
| 15 | [AT-026 GitHub pull requests](#at-026-github-pull-requests) | – | In test 94014f4 |
| 16 | [AT-027 Set Up Claude](#at-027-set-up-claude) | – | In test 4cf9f31, 7a7c5d1 |
| 17 | [AT-028 New Project](#at-028-new-project) | – | In test 99b7825 |
| 18 | [AT-007 Clone what is missing](#at-007-clone-what-is-missing) | – | In test 99b7825, 5ac3a8e |
| 19 | [AT-029 Marketplace release](#at-029-marketplace-release) | – | In test fdc2494, 7a7c5d1 |
| 20 | [AT-030 Edit a wiki page](#at-030-edit-a-wiki-page) | – | In test 1595b45, 5ed9e6a |
| 21 | [AT-031 Overview in columns](#at-031-overview-in-columns) | – | Done 3429d0d |
| 22 | [AT-032 Agent Skills section](#at-032-agent-skills-section) | – | In test 5dd6f78 |
| 23 | [AT-033 Switch skills off and on](#at-033-switch-skills-off-and-on) | – | In test bb5965c |
| 24 | [AT-034 Improve or write a skill with Claude](#at-034-improve-or-write-a-skill-with-claude) | – | In test cd9aed5 |
| 25 | [AT-035 Skills AI Transformation offers](#at-035-skills-ai-transformation-offers) | – | In test cf19b5e |
| 26 | [AT-037 Skills by category](#at-037-skills-by-category) | – | Done 38c13a4 |
| 27 | [AT-038 One switch for every skill](#at-038-one-switch-for-every-skill) | – | In test cd389b4 |
| 28 | [AT-039 A switch for a category](#at-039-a-switch-for-a-category) | – | Done 3171d40 |
| 29 | [AT-040 Skills library folder](#at-040-skills-library-folder) | – | Done 198cfef |
| 30 | [AT-041 A copy remembers where it came from](#at-041-a-copy-remembers-where-it-came-from) | – | In test f9b9173, 289e4dd |
| 31 | [AT-042 The table at library size](#at-042-the-table-at-library-size) | – | Done f978585 |
| 32 | [AT-043 One page per Studio row](#at-043-one-page-per-studio-row) | – | Done 2e3a9b5, 5914ab0, 93878e3 |
| 33 | [AT-044 Agent Skills as tables](#at-044-agent-skills-as-tables) | – | Done 319bf5f, 5760910 |
| 34 | [AT-045 The skills library on GitHub](#at-045-the-skills-library-on-github) | – | In test f3aea11, 6da1754 |
| 35 | [AT-046 Park the team level](#at-046-park-the-team-level) | – | Done 486f040 |
| 36 | [AT-047 The public library, with no sign-in](#at-047-the-public-library-with-no-sign-in) | – | Done 122b7b5 |
| 37 | [AT-048 Categories as cards that fold](#at-048-categories-as-cards-that-fold) | – | Done dc42860, b6cc4ec |
| 38 | [AT-049 A switch for a whole category](#at-049-a-switch-for-a-whole-category) | – | Done dc42860 |
| 39 | [AT-050 AI Transformation's own skills in the library](#at-050-ai-transformations-own-skills-in-the-library) | – | Done b231fa0, 65c0705 |
| 40 | [AT-051 A wiki skill for each kind of workspace](#at-051-a-wiki-skill-for-each-kind-of-workspace) | – | Done 322c99e, 3af6c94 |
| 41 | [AT-053 A backlog of GitHub issues](#at-053-a-backlog-of-github-issues) | – | In test e5b8c32, 48ab3e0 |
| 42 | [AT-052 Choose the backlog on the Backlog page](#at-052-choose-the-backlog-on-the-backlog-page) | – | Done 46dfc3c, 6d84879 |
| 43 | [AT-054 The library's backlog skill on GitHub issues](#at-054-the-librarys-backlog-skill-on-github-issues) | – | Waits for the owner's yes |
| 44 | [AT-056 A backlog kept in a wiki](#at-056-a-backlog-kept-in-a-wiki) | – | In test 9e52b4e |
| 45 | [AT-057 A `wiki-backlog` skill](#at-057-a-wiki-backlog-skill) | – | In test c65c569, 12f8868 |
| 46 | [AT-058 Next up, and build with Claude](#at-058-next-up-and-build-with-claude) | – | **Ready** |
| 47 | [AT-059 One backlog skill, where a project had a checker of its own](#at-059-one-backlog-skill-where-a-project-had-a-checker-of-its-own) | – | In test 208d935, 212bca2 |
| 48 | [AT-060 Skills already switched on are kept up to date with less work](#at-060-skills-already-switched-on-are-kept-up-to-date-with-less-work) | – | In test fa15806 |
| 49 | [AT-055 What Claude is told](#at-055-what-claude-is-told) | – | In test 65ccd72 |
| 50 | [AT-036 Team Skills renamed Status](#at-036-team-skills-renamed-status) | – | Done 1f099cd |
| 51 | [AT-008 Launcher spike](#at-008-launcher-spike) | – | **Ready** |
| 52 | [AT-012 Role presentation](#at-012-role-presentation) | – | **Ready** |
| 53 | [AT-013 Secure distribution](#at-013-secure-distribution) | – | Needs AT-008, AT-012 |
| 54 | [AT-014 Pilot readiness](#at-014-pilot-readiness) | – | Needs AT-013 |
| 55 | [AT-015 Deterministic evidence links](#at-015-deterministic-evidence-links) | – | **Ready** |
| 56 | [AT-016 Companion contract spike](#at-016-companion-contract-spike) | – | **Ready** |
| 57 | [AT-017 System 1 impact evaluation](#at-017-system-1-impact-evaluation) | – | Needs AT-015, AT-016 |
| 58 | [AT-018 Wiki proposal review](#at-018-wiki-proposal-review) | – | Needs AT-017 |
| 59 | [AT-019 Graph exploration](#at-019-graph-exploration) | – | Needs AT-015, AT-017 |
| 60 | [AT-020 Grounded project assistance](#at-020-grounded-project-assistance) | – | Needs AT-016, AT-017, AT-018, AT-019 |

<!-- /order -->

## Tickets

### AT-001 Capture baseline
*Needs: – · Done: 747c4e9*

Baseline `caefb8a` recorded; host suite on made-up wikis

### AT-002 Architecture ADR
*Needs: AT-001 · Done: 945d325*

[ADR 0001](Decisions)

### AT-003 Design system
*Needs: AT-002 · Then: a brand review of the palette · Done: 953f49d, 9996a6c*

Tokens, contrast test, two colour themes, placeholder icon.

Owes: brand review of the palette

### AT-004 Studio navigation
*Needs: AT-002, AT-003 · Then: the buttons, high contrast and a screen reader, by hand · Done: 28a6b1c, 3137ef2*

Activity bar entry, sections, shared wiki tree, React Overview.

Owes: the Overview's buttons, high contrast and a screen reader checked by hand

### AT-005 Overview vertical slice
*Needs: AT-004 · Then: the keyboard, high contrast and a screen reader, by hand · Done: 123fa86, b8722c4*

Project Atlas, a made-up demo in its own panel, marked as a demo throughout; cards counted from their lists, drill-down to items, pull requests, runs, wiki pages and read-only files; error and empty states ([Studio](Studio#the-demo-project)).

Owes: the demo by keyboard alone, in high contrast and with a screen reader, checked by hand

### AT-021 Brand shell and setup
*Needs: AT-004, AT-005 · Then: the keyboard, a screen reader and a Mac set to Dark, by hand · Done: de891f6, 7bcb138, 90fe08f, 9e02ca6*

Our colours, title and Home by default, the Causality Tools mark, Complete Setup and Undo Setup, a light and dark switch on the Overview ([Studio](Studio#the-look-home-and-setup)).

Owes: Home by keyboard alone and with a screen reader, its Open a folder button, and setup on a Mac set to Dark, checked by hand

### AT-006 Manifest contract
*Needs: AT-002 · Done: 08db935, 64f51ad*

A project file, `*.ai-project.json`: suggestions and checks while writing, **Check Project File**, a made-up example, and 61 bad files refused ([Studio](Studio#the-project-file))

### AT-022 Project and repositories on the Overview
*Needs: AT-006 · Done: 78c6746, 5e35869*

The project file at the top of the folder gives the Overview its name and repositories: branch, uncommitted files, commits to push and pull, read through VS Code's own Git support ([Studio](Studio#repositories))

### AT-009 Provider contract
*Needs: AT-006 · Done: a32394b*

One shape for live data, with its source, its time and whether it is live, out of date or refused; a made-up provider for tests ([ADR 0003](Decisions#adr-0003-live-data-is-read-only-dated-and-fetched-as-the-person))

### AT-010 Azure DevOps sign-in and backlog
*Needs: AT-009 · Then: the sign-in, by a person with an account · Done: 1282b8c, 5e35869, bcc301a*

Sign-in through VS Code, the current sprint or the open items, and each item's details, read-only ([Studio](Studio#the-backlog)). A real project's items read right, through another tool.

Owes: the sign-in, checked by a person with an account

### AT-023 Team report from Claude Code
*Needs: AT-022 · Done: d1d39bd*

**Assess team** picks repositories and a period, writes the brief and opens Claude Code with the request filled in; the report's data has a fixed form that is checked ([ADR 0004](Decisions#adr-0004-claude-code-writes-team-reports-and-the-person-sends-the-request))

### AT-024 Team Skills section
*Needs: AT-023 · Then: the keyboard and a screen reader, by hand · Done: d1d39bd*

A card, a comparison table and a profile of each person, marked as unchecked until a person checks it; a made-up report in the demo ([Studio](Studio#status)).

Owes: the screens by keyboard alone and with a screen reader, checked by hand

### AT-011 Azure DevOps pull requests
*Needs: AT-010 · Then: a real project, by a person with an account · Done: 1ba4bfd*

One sign-in for every card; open, awaiting review and merged, each with its reviewers, work items and the runs that checked it ([Studio](Studio#pull-requests)).

Owes: a real project's answers, checked by a person with an account, and the branch name its runs are found by

### AT-025 Azure DevOps pipelines
*Needs: AT-011 · Then: a real project, by a person with an account · Done: e04043a*

Each pipeline's latest run and last success, what failed first; a run's stages, with its definition file kept apart ([Studio](Studio#pipelines)).

Owes: a real project's answers, checked by a person with an account

### AT-026 GitHub pull requests
*Needs: AT-011 · Then: the sign-in and a real project, by a person with an account · Done: 94014f4*

On the same card as Azure DevOps', with GitHub's own sign-in; either can be connected alone ([Studio](Studio#pull-requests)).

Owes: the sign-in and a real project's answers, checked by a person with an account

### AT-027 Set Up Claude
*Needs: AT-006 · Then: a real project · Done: 4cf9f31, 7a7c5d1*

From the project file: a map for Claude, a connection to Azure DevOps, rules that make it ask before a change, and a start for `CLAUDE.md` ([Project Setup](Project-Setup#set-up-claude)).

Owes: the connection approved and used on a real project

### AT-028 New Project
*Needs: AT-006, AT-010 · Then: a real organisation, by a person with an account · Done: 99b7825*

Pasted addresses and one list to tick become a project file ([Project Setup](Project-Setup#new-project)).

Owes: a real organisation, checked by a person with an account

### AT-007 Clone what is missing
*Needs: AT-006 · Then: a clone that needs a sign-in, and Windows · Done: 99b7825, 5ac3a8e*

Ticked parts are cloned through VS Code's Git and moved into place whole; nothing there is touched; wikis alone for someone who needs no code ([Project Setup](Project-Setup#clone-what-is-missing)).

Owes: a real clone that needs a sign-in, and Windows

### AT-029 Marketplace release
*Needs: AT-021 · Then: the first upload, by the product owner · Done: fdc2494, 7a7c5d1*

Microsoft's packing tool, an icon, the ID `causality-tools.ai-transformation` and a way over from the old one ([Publishing](Publishing)).

Owes: the publisher and the first upload, by the product owner

### AT-030 Edit a wiki page
*Needs: AT-004 · Then: a real wiki, and Windows · Done: 1595b45, 5ed9e6a*

A pencil opens the page in VS Code's own Markdown editor, and **Done** saves it and goes back to reading ([Studio](Studio#editing-a-wiki-page)).

Owes: use on a real wiki, and Windows. Links, images and contents of Azure DevOps pages inside the editor only if people ask

### AT-031 Overview in columns
*Needs: AT-005, AT-021 · Done: 3429d0d*

Cards of one width in three, two or one columns, with no gaps, on the Overview and in the demo ([Design System](Design-System#layout))

### AT-032 Agent Skills section
*Needs: AT-027 · Then: the keyboard and a screen reader, by hand · Done: 5dd6f78*

A card and a table of the skills Claude Code finds for the project, the person's own included, and those offered by the team folder, a skills library or AI Transformation ([Agent Skills](Agent-Skills)).

Owes: the table by keyboard alone and with a screen reader, checked by hand

### AT-033 Switch skills off and on
*Needs: AT-032 · Then: a real Claude Code session · Done: bb5965c*

The person's own switch, for this project, in Claude Code's `skillOverrides` in `.claude/settings.local.json`; nothing deleted ([Agent Skills](Agent-Skills#one-switch-for-every-skill), [ADR 0007](Decisions#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request)).

Owes: a switch seen to take effect in a real Claude Code session

### AT-034 Improve or write a skill with Claude
*Needs: AT-032 · Then: a real Claude Code session · Done: cd9aed5*

A request filled in, that the person sends; Claude asks before changing anything ([Agent Skills](Agent-Skills#improving-and-writing-skills-with-claude)).

Owes: one request sent and followed in a real Claude Code session

### AT-035 Skills AI Transformation offers
*Needs: AT-032 · Then: a real project · Done: cf19b5e*

Five: project map, wiki page, backlog, pull request review, pipeline failure; each reads first and asks before a change ([Agent Skills](Agent-Skills#ai-transformations-own-skills)).

Owes: each tried on a real project

### AT-037 Skills by category
*Needs: AT-032 · Done: 38c13a4*

A category read from `metadata` at the top of `SKILL.md`, a column and a filter; none guessed ([Agent Skills](Agent-Skills#categories))

### AT-038 One switch for every skill
*Needs: AT-032, AT-033 · Then: the keyboard and a screen reader, by hand · Done: cd389b4*

A real switch on each row; switching on a skill the project lacks copies it in, asked once for each project; no Add button ([Agent Skills](Agent-Skills#one-switch-for-every-skill)).

Owes: the switch by keyboard and screen reader, checked by hand

### AT-039 A switch for a category
*Needs: AT-038 · Done: 3171d40*

Built, then **parked** by AT-044. Switch on all and Switch off all for the chosen category, as one change to the settings file; the page names only the category

### AT-040 Skills library folder
*Needs: AT-032 · Done: 198cfef*

Built, then **parked** by AT-046: the library is the GitHub repository (AT-045). A top-level `skills` folder in the team folder is a library: offered, never copied whole by Set Up Claude ([Agent Skills](Agent-Skills#where-skills-come-from))

### AT-041 A copy remembers where it came from
*Needs: AT-038, AT-040 · Then: an update on Windows · Done: f9b9173, 289e4dd*

`.skill-origin.json` with a fingerprint and no path; Update for an unchanged copy, Compare with Claude for a changed one ([Agent Skills](Agent-Skills#a-copy-remembers-where-it-came-from)).

Owes: an update on Windows

### AT-042 The table at library size
*Needs: AT-037, AT-040 · Done: f978585*

A category list with counts, Find, a long description by its first sentence, and 200 skills a place where 50 were

### AT-043 One page per Studio row
*Needs: AT-004, AT-032 · Done: 2e3a9b5, 5914ab0, 93878e3*

Each Studio row switches the one Studio editor to its page alone, titled with its name; Show all switches it too, and the way back stays inside the feature ([Studio](Studio#what-it-has-today))

### AT-044 Agent Skills as tables
*Needs: AT-043 · Done: 319bf5f, 5760910*

Directly installed first, then a table for each category, each titled with its count; one switch a row, with room for its word at any width; Find across them all; no From or Category column; the category switch parked ([Agent Skills](Agent-Skills#the-card-and-the-page))

### AT-045 The skills library on GitHub
*Needs: AT-041, AT-044 · Then: a real GitHub sign-in · Done: f3aea11, 6da1754*

Offered skills from `Causality-Tools/Agentic-Skills-Library`, read with when it was read; switching on fetches the text files at that commit ([Agent Skills](Agent-Skills#the-skills-library-on-github)).

Owes: a read through a real GitHub sign-in, now only the way round a refusal (AT-047)

### AT-046 Park the team level
*Needs: AT-045 · Done: 486f040*

Set Up Claude and Agent Skills read no team folder, and no page or card names one; the code stays, switched off, and the setting is marked unused, not deleted ([Agent Skills](Agent-Skills#where-skills-come-from))

### AT-047 The public library, with no sign-in
*Needs: AT-045 · Done: 122b7b5*

The library is public, so every skill in it is listed with no GitHub account: two questions of GitHub's API and each `SKILL.md` from where GitHub serves files, checked against Git's names and kept; switching on fetches the same way. Through the person's GitHub sign-in only when GitHub will not answer without one ([Agent Skills](Agent-Skills#the-skills-library-on-github))

### AT-048 Categories as cards that fold
*Needs: AT-044 · Done: dc42860, b6cc4ec*

Each category of Agent Skills is a card whose heading folds it; Directly installed and AI Transformation open at first, the rest folded; Find opens the cards it finds in; folds kept while the window is open; a narrow card stacks each skill ([Agent Skills](Agent-Skills#the-card-and-the-page))

### AT-049 A switch for a whole category
*Needs: AT-039, AT-048 · Done: dc42860*

Un-parks AT-039. One switch in each category's heading: On, Off or Some on; on copies in what the workspace lacks after a yes, naming them; never switches what was installed directly ([Agent Skills](Agent-Skills#one-switch-for-every-skill))

### AT-050 AI Transformation's own skills in the library
*Needs: AT-035, AT-047 · Done: b231fa0, 65c0705*

The five move to the library's AI Transformation category, shown first after Directly installed; the extension ships none; a copy is listed under its source's category ([Agent Skills](Agent-Skills#ai-transformations-own-skills)). Needs the library pushed before the extension shows them

### AT-051 A wiki skill for each kind of workspace
*Needs: AT-050 · Done: 322c99e, 3af6c94*

Each followed blind on a made-up workspace, three of them twice. In the library: `software-workspace-wiki` (from `wiki-setup` and `living-wiki`), `rfp-workspace-wiki`, `direct-sales-workspace-wiki`, `marketing-website-workspace-wiki` (from `marketing-wiki`); each builds the wiki and keeps it true ([Agent Skills](Agent-Skills#ai-transformations-own-skills))

### AT-053 A backlog of GitHub issues
*Needs: AT-026 · Then: a real repository · Done: e5b8c32, 48ab3e0*

`backlog` may name one of the file's GitHub repositories; the open milestone due next is the sprint, else the open issues; open or closed only, closed as not planned or a duplicate left out; GitHub's own sign-in and words ([Studio](Studio#the-backlog)).

Owed: a first read of a real repository

### AT-052 Choose the backlog on the Backlog page
*Needs: AT-053 · Done: 46dfc3c, 6d84879*

**Choose a backlog**, then **Change the backlog** and **Remove it**: a GitHub repository from the file, or an Azure DevOps organisation, project and team from lists; written after a yes, `backlog` and at most one new provider ([ADR 0002](Decisions#adr-0002-a-project-is-described-by-one-plain-file))

### AT-054 The library's backlog skill on GitHub issues
*Needs: AT-053 · Waits for: the owner's yes*

The library's `backlog` skill reads Azure DevOps only; teach it GitHub issues and milestones

### AT-056 A backlog kept in a wiki
*Needs: AT-053 · Then: a person on a real project · Done: 9e52b4e*

`backlog` may name one of the file's wikis; stories with one line of facts, where each stands worked out from it, the first milestone with something to build; read from this computer with no sign-in, and again when a page is saved ([Wiki Backlog](Wiki-Backlog), [ADR 0003](Decisions#adr-0003-live-data-is-read-only-dated-and-fetched-as-the-person)). Read right on a real wiki of 278 stories.

Owed: the pages looked at by a person on a real project

### AT-057 A `wiki-backlog` skill
*Needs: AT-056 · Then: a real project · Done: c65c569, 12f8868*

In the library: starts a backlog in this form, turns another into it with every number and commit counted before and after, keeps it true while building, and checks it by the extension's own rules ([Wiki Backlog](Wiki-Backlog#the-skill)). Followed blind once on a made-up project; this page was the first turned into this form with it, 58 tickets before and after.

Owed: the skill used on a real project

### AT-058 Next up, and build with Claude
*Needs: AT-056, AT-057*

What can be started now, across milestones; a request to Claude for one story, that the person sends; a warning when a `Done` commit is in none of the project's repositories

### AT-059 One backlog skill, where a project had a checker of its own
*Needs: AT-057 · Then: the project's own checker switched off · Done: 208d935, 212bca2*

`wiki-backlog` 0.2 and the Backlog page agree that a milestone is built when nothing in it can still be built, and say how many of its stories are still to be tried or wait for somebody ([Wiki Backlog](Wiki-Backlog#where-a-story-stands)). Epics, the next free number in any list the wiki keeps, a build order with links, and `--take-over` for a build order that another tool wrote.

* A project of 279 stories gets the same answer from the skill as from its own checker, for every milestone, the ready list, the waiting list and the build order, on 12 copies with stories built at random.
* The skill and the extension place every story and milestone alike, on 1,500 made-up backlogs.

### AT-060 Skills already switched on are kept up to date with less work
*Needs: AT-041 · Then: a real project's skills updated from the notice · Done: fa15806*

Asked for on 2026-12-25, after a skill changed twice in a day. A newer version was found only by opening **Agent Skills**, and taken one skill at a time; a project whose pages lean on a skill had to be changed by hand to match ([Agent Skills](Agent-Skills#told-of-newer-versions-and-one-update-for-all), [ADR 0007](Decisions#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request)).

* Given a project with copied skills that are newer in the library, when it opens, then the person is told once which, from which version to which, and the page says what changed in each.
* Given several are newer, when the person says yes once, then all are updated, but for any changed here, which is named and left as it is.
* Given an update that changes a skill's commands, when it is done, then the person is offered a request for Claude Code to find the project's pages that name them.
* Given Python has left its cache beside a skill's script, when the copies are compared, then the skill does not read as changed, and can be updated.

### AT-055 What Claude is told
*Needs: – · Then: a person's own folder · Done: 65ccd72*

The Claude page lists every instruction and memory file Claude Code reads here, by where it comes from, with files pulled in by `@path`; Open, and Delete after a yes ([Project Setup](Project-Setup#what-claude-is-told), [ADR 0006](Decisions#adr-0006-wiki-pages-are-edited-in-vs-codes-own-markdown-editor)).

Owed: Jon's own folder

### AT-036 Team Skills renamed Status
*Needs: AT-024 · Done: 1f099cd*

Every label, command and page says Status; reports keep their folder, `team-skills`, so none is lost ([Studio](Studio#status))

### AT-008 Launcher spike
*Needs: AT-007*

`assumption`: smaller now that the Marketplace installs and updates. Command-line bootstrap that picks a profile and opens the real workspace

### AT-012 Role presentation
*Needs: AT-005, AT-010, AT-011, AT-025*

Developer and PM modes; a made-up client presentation with nothing hidden leaking

### AT-013 Secure distribution
*Needs: AT-008, AT-012*

A verified artifact channel; install, update and rollback tested

### AT-014 Pilot readiness
*Needs: AT-013*

Test matrix, security review, supported platforms, documentation, a real project owner's approval

### AT-015 Deterministic evidence links
*Needs: AT-009, AT-011, AT-025*

Requirement to code to build, from exact links first

### AT-016 Companion contract spike
*Needs: AT-002*

Pin a Causal Companion commit, list the gaps, a null adapter, an integration ADR

### AT-017 System 1 impact evaluation
*Needs: AT-015, AT-016*

A labelled dataset, a baseline, measured recall and precision, shadow mode

### AT-018 Wiki proposal review
*Needs: AT-017*

Cited sources, base revision, diff, explicit review, stale proposals rejected, hand-off as a pull request

### AT-019 Graph exploration
*Needs: AT-015, AT-017*

A bounded graph with provenance, candidate labels and access revocation

### AT-020 Grounded project assistance
*Needs: AT-016, AT-017, AT-018, AT-019*

Policy-bound answers, the route reported, citations checked, a degraded mode

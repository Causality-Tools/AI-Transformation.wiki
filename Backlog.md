The one ordered backlog. Work goes in arcs, each built end to end before the next starts. A ticket is done when
its tests pass, its documentation is current and what is still owed is said on its line.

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

## Tickets

| Ticket | Depends on | State |
|---|---|---|
| AT-001 Capture baseline | — | **Done** (`747c4e9`). Baseline `caefb8a` recorded; host suite on made-up wikis |
| AT-002 Architecture ADR | 001 | **Done** (`945d325`). [ADR 0001](Decisions) |
| AT-003 Design system | 002 | **Done** (`953f49d`, `9996a6c`). Tokens, contrast test, two colour themes, placeholder icon. Owes: brand review of the palette |
| AT-004 Studio navigation | 002, 003 | **Done** (`28a6b1c`, `3137ef2`). Activity bar entry, sections, shared wiki tree, React Overview. Owes: the Overview's buttons, high contrast and a screen reader checked by hand |
| AT-005 Overview vertical slice | 004 | **Done** (`123fa86`, `b8722c4`). Project Atlas, a made-up demo in its own panel, marked as a demo throughout; cards counted from their lists, drill-down to items, pull requests, runs, wiki pages and read-only files; error and empty states ([Studio](Studio#the-demo-project)). Owes: the demo by keyboard alone, in high contrast and with a screen reader, checked by hand |
| AT-021 Brand shell and setup | 004, 005 | **Done** (`de891f6`, `7bcb138`, `90fe08f`, `9e02ca6`). Our colours, title and Home by default, the Causality Tools mark, Complete Setup and Undo Setup, a light and dark switch on the Overview ([Studio](Studio#the-look-home-and-setup)). Owes: Home by keyboard alone and with a screen reader, its Open a folder button, and setup on a Mac set to Dark, checked by hand |
| AT-006 Manifest contract | 002 | **Done** (`08db935`, `64f51ad`). A project file, `*.ai-project.json`: suggestions and checks while writing, **Check Project File**, a made-up example, and 61 bad files refused ([Studio](Studio#the-project-file)) |
| AT-022 Project and repositories on the Overview | 006 | **Done** (`78c6746`, `5e35869`). The project file at the top of the folder gives the Overview its name and repositories: branch, uncommitted files, commits to push and pull, read through VS Code's own Git support ([Studio](Studio#repositories)) |
| AT-009 Provider contract | 006 | **Done** (`a32394b`). One shape for live data, with its source, its time and whether it is live, out of date or refused; a made-up provider for tests ([ADR 0003](Decisions#adr-0003-live-data-is-read-only-dated-and-fetched-as-the-person)) |
| AT-010 Azure DevOps sign-in and backlog | 009 | **Built** (`1282b8c`, `5e35869`, `bcc301a`). Sign-in through VS Code, the current sprint or the open items, and each item's details, read-only ([Studio](Studio#the-backlog)). A real project's items read right, through another tool. Owes: the sign-in, checked by a person with an account |
| AT-023 Team report from Claude Code | 022 | **Done** (`d1d39bd`). **Assess team** picks repositories and a period, writes the brief and opens Claude Code with the request filled in; the report's data has a fixed form that is checked ([ADR 0004](Decisions#adr-0004-claude-code-writes-team-reports-and-the-person-sends-the-request)) |
| AT-024 Team Skills section | 023 | **Done** (`d1d39bd`). A card, a comparison table and a profile of each person, marked as unchecked until a person checks it; a made-up report in the demo ([Studio](Studio#status)). Owes: the screens by keyboard alone and with a screen reader, checked by hand |
| AT-011 Azure DevOps pull requests | 010 | **Built** (`1ba4bfd`). One sign-in for every card; open, awaiting review and merged, each with its reviewers, work items and the runs that checked it ([Studio](Studio#pull-requests)). Owes: a real project's answers, checked by a person with an account, and the branch name its runs are found by |
| AT-025 Azure DevOps pipelines | 011 | **Built** (`e04043a`). Each pipeline's latest run and last success, what failed first; a run's stages, with its definition file kept apart ([Studio](Studio#pipelines)). Owes: a real project's answers, checked by a person with an account |
| AT-026 GitHub pull requests | 011 | **Built** (`94014f4`). On the same card as Azure DevOps', with GitHub's own sign-in; either can be connected alone ([Studio](Studio#pull-requests)). Owes: the sign-in and a real project's answers, checked by a person with an account |
| AT-027 Set Up Claude | 006 | **Built** (`4cf9f31`, `7a7c5d1`). From the project file: a map for Claude, a connection to Azure DevOps, rules that make it ask before a change, and a start for `CLAUDE.md` ([Project Setup](Project-Setup#set-up-claude)). Owes: the connection approved and used on a real project |
| AT-028 New Project | 006, 010 | **Built** (`99b7825`). Pasted addresses and one list to tick become a project file ([Project Setup](Project-Setup#new-project)). Owes: a real organisation, checked by a person with an account |
| AT-007 Clone what is missing | 006 | **Built** (`99b7825`, `5ac3a8e`). Ticked parts are cloned through VS Code's Git and moved into place whole; nothing there is touched; wikis alone for someone who needs no code ([Project Setup](Project-Setup#clone-what-is-missing)). Owes: a real clone that needs a sign-in, and Windows |
| AT-029 Marketplace release | 021 | **Built** (`fdc2494`, `7a7c5d1`). Microsoft's packing tool, an icon, the ID `causality-tools.ai-transformation` and a way over from the old one ([Publishing](Publishing)). Owes: the publisher and the first upload, by the product owner |
| AT-030 Edit a wiki page | 004 | **Built** (`1595b45`, `5ed9e6a`). A pencil opens the page in VS Code's own Markdown editor, and **Done** saves it and goes back to reading ([Studio](Studio#editing-a-wiki-page)). Owes: use on a real wiki, and Windows. Links, images and contents of Azure DevOps pages inside the editor only if people ask |
| AT-031 Overview in columns | 005, 021 | **Done** (`3429d0d`). Cards of one width in three, two or one columns, with no gaps, on the Overview and in the demo ([Design System](Design-System#layout)) |
| AT-032 Agent Skills section | 027 | **Built** (`5dd6f78`). A card and a table of the skills Claude Code finds for the project, the person's own included, and those offered by the team folder, a skills library or AI Transformation ([Agent Skills](Agent-Skills)). Owes: the table by keyboard alone and with a screen reader, checked by hand |
| AT-033 Switch skills off and on | 032 | **Built** (`bb5965c`). The person's own switch, for this project, in Claude Code's `skillOverrides` in `.claude/settings.local.json`; nothing deleted ([Agent Skills](Agent-Skills#one-switch-for-every-skill), [ADR 0007](Decisions#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request)). Owes: a switch seen to take effect in a real Claude Code session |
| AT-034 Improve or write a skill with Claude | 032 | **Built** (`cd9aed5`). A request filled in, that the person sends; Claude asks before changing anything ([Agent Skills](Agent-Skills#improving-and-writing-skills-with-claude)). Owes: one request sent and followed in a real Claude Code session |
| AT-035 Skills AI Transformation offers | 032 | **Built** (`cf19b5e`). Five: project map, wiki page, backlog, pull request review, pipeline failure; each reads first and asks before a change ([Agent Skills](Agent-Skills#the-skills-ai-transformation-offers)). Owes: each tried on a real project |
| AT-037 Skills by category | 032 | **Built** (`38c13a4`). A category read from `metadata` at the top of `SKILL.md`, a column and a filter; none guessed ([Agent Skills](Agent-Skills#categories)) |
| AT-038 One switch for every skill | 032, 033 | **Built** (`cd389b4`). A real switch on each row; switching on a skill the project lacks copies it in, asked once for each project; no Add button ([Agent Skills](Agent-Skills#one-switch-for-every-skill)). Owes: the switch by keyboard and screen reader, checked by hand |
| AT-039 A switch for a category | 038 | **Built** (`3171d40`), **parked** by AT-044. Switch on all and Switch off all for the chosen category, as one change to the settings file; the page names only the category |
| AT-040 Skills library folder | 032 | **Built** (`198cfef`), **parked** by AT-046: the library is the GitHub repository (AT-045). A top-level `skills` folder in the team folder is a library: offered, never copied whole by Set Up Claude ([Agent Skills](Agent-Skills#where-skills-come-from)) |
| AT-041 A copy remembers where it came from | 038, 040 | **Built** (`f9b9173`, `289e4dd`). `.skill-origin.json` with a fingerprint and no path; Update for an unchanged copy, Compare with Claude for a changed one ([Agent Skills](Agent-Skills#a-copy-remembers-where-it-came-from)). Owes: an update on Windows |
| AT-042 The table at library size | 037, 040 | **Built** (`f978585`). A category list with counts, Find, a long description by its first sentence, and 200 skills a place where 50 were |
| AT-043 One page per Studio row | 004, 032 | **Built** (`2e3a9b5`, `5914ab0`, `93878e3`). Each Studio row switches the one Studio editor to its page alone, titled with its name; Show all switches it too, and the way back stays inside the feature ([Studio](Studio#what-it-has-today)) |
| AT-044 Agent Skills as tables | 043 | **Built** (`319bf5f`, `5760910`). Directly installed first, then a table for each category, each titled with its count; one switch a row, with room for its word at any width; Find across them all; no From or Category column; the category switch parked ([Agent Skills](Agent-Skills#the-card-and-the-page)) |
| AT-045 The skills library on GitHub | 041, 044 | **Built** (`f3aea11`, `6da1754`). Offered skills from `Causality-Tools/Agentic-Skills-Library`, read with when it was read; switching on fetches the text files at that commit ([Agent Skills](Agent-Skills#the-skills-library-on-github)). Owes: a read through a real GitHub sign-in, now only the way round a refusal (AT-047) |
| AT-046 Park the team level | 045 | **Built** (`486f040`). Set Up Claude and Agent Skills read no team folder, and no page or card names one; the code stays, switched off, and the setting is marked unused, not deleted ([Agent Skills](Agent-Skills#where-skills-come-from)) |
| AT-047 The public library, with no sign-in | 045 | **Built** (`122b7b5`). The library is public, so every skill in it is listed with no GitHub account: two questions of GitHub's API and each `SKILL.md` from where GitHub serves files, checked against Git's names and kept; switching on fetches the same way. Through the person's GitHub sign-in only when GitHub will not answer without one ([Agent Skills](Agent-Skills#the-skills-library-on-github)) |
| AT-036 Team Skills renamed Status | 024 | **Done** (`1f099cd`). Every label, command and page says Status; reports keep their folder, `team-skills`, so none is lost ([Studio](Studio#status)) |
| AT-008 Launcher spike | 007 | Next. `assumption`: smaller now that the Marketplace installs and updates. Command-line bootstrap that picks a profile and opens the real workspace |
| AT-012 Role presentation | 005, 010, 011, 025 | Developer and PM modes; a made-up client presentation with nothing hidden leaking |
| AT-013 Secure distribution | 008, 012 | A verified artifact channel; install, update and rollback tested |
| AT-014 Pilot readiness | 013 | Test matrix, security review, supported platforms, documentation, a real project owner's approval |
| AT-015 Deterministic evidence links | 009, 011, 025 | Requirement to code to build, from exact links first |
| AT-016 Companion contract spike | 002 | Pin a Causal Companion commit, list the gaps, a null adapter, an integration ADR |
| AT-017 System 1 impact evaluation | 015, 016 | A labelled dataset, a baseline, measured recall and precision, shadow mode |
| AT-018 Wiki proposal review | 017 | Cited sources, base revision, diff, explicit review, stale proposals rejected, hand-off as a pull request |
| AT-019 Graph exploration | 015, 017 | A bounded graph with provenance, candidate labels and access revocation |
| AT-020 Grounded project assistance | 016–019 | Policy-bound answers, the route reported, citations checked, a degraded mode |

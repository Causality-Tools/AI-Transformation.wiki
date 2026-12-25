The architecture decisions, newest last. Each is in force until a later one replaces it.

## ADR 0001: An extension of official VS Code, growing from the Wiki Viewer

**Status:** accepted, 14 December 2026 (ticket AT-002).

**Context.** AI Transformation is a delivery workbench: a project's living wiki, backlog, repositories and
pipelines together in VS Code. It is for developers and project managers. Microsoft must keep shipping the editor's
security and feature updates, and people's own extensions and habits must keep working. The repository already
ships the Wiki Viewer, which has users; [Baseline](Baseline) records what it contributes.

**Decision.**

1. **No fork.** AI Transformation is an extension of the official VS Code distribution and uses only the
   public extension API. That means contribution points, tree views, webviews, commands, colour and icon themes,
   settings and profiles. It does not patch VS Code's files, inject CSS, call internal commands, or write
   VS Code's own settings stores.
2. **Identity is kept, but for one change.** The extension is `causality-tools.ai-transformation` since 0.10.0. It was
   `causality-tools.wiki-viewer`, changed once before it was first published (amended 16 December 2026, ticket AT-029),
   because a published name cannot be changed. Every `wikiViewer.*` id, the
   `extendMarkdownIt` hook and the value Refresh returns stay as they are; new commands and views are named
   `aiTransformation.*`. The display name is "AI Transformation" since 0.4.1; it was "Wiki Viewer". Either changes only
   with a migration note in the README. With a copy under the old name installed, the new one does not start, so that two
   copies of the Markdown plugin never load.
3. **New code is TypeScript, beside the old.**
   - The three JavaScript files stay as they are.
   - New extension code goes in `src/studio/` and `src/design/`, in TypeScript; webviews go in `webview/`, in
     React.
   - `tsc` only type-checks. esbuild bundles into `dist/`, which is built and not committed.
   - `src/extension.js` loads the Studio bundle inside a guard. If the bundle is missing or fails, the Wiki
     Viewer still works and the error is logged.
4. **Few dependencies, locked.** The only ones are `typescript`, `esbuild`, `react`, `react-dom` and their type
   packages.
   - They are locked in `package-lock.json` and installed with install scripts turned off (`.npmrc`).
   - Webviews load only bundled files, under a strict content security policy with a per-load nonce.
   - Any further dependency needs a stated reason and the product owner's yes.
5. **Tests.**
   - `npm test` runs every unit test, JavaScript and TypeScript, with Node's own test runner, and needs no
     build. Node strips the types itself, so tested logic lives in `.mts` files with erasable syntax only; the
     `.mts` extension makes them ES modules without changing how the JavaScript files load. Webview components
     are `.tsx`, bundled by esbuild.
   - `npm run test:host` runs the extension in the real editor.
   - `npm run check` type-checks.
6. **Nothing private in this public repository.**
   - Fixtures and demo data are made up.
   - No client names, deployment brand, tenant addresses, identities, keys or signing material.
   - The product's own brand is public: the working name "AI Transformation", and the Causality Tools name and mark
     (amended 15 December 2026, ticket AT-021). The Apache-2.0 licence does not cover the name and mark, and the
     README says so. Any other deployment's brand will be configuration, kept elsewhere.
7. **Grow the layout only when needed.** The proposed split into `apps/` and `packages/` waits until a second
   deliverable, such as a launcher, needs it.

**Consequences.**
- Studio features need `npm run build` before they run, and packaging must build first.
- The Wiki Viewer keeps running from source with no build.
- From 0.10.0 installs update in place. Earlier ones are replaced by hand, once.
- The look reaches only as far as the public API does. The logo VS Code draws in an empty window is part of the
  application and has no setting, so Home fills the window instead.

## ADR 0002: A project is described by one plain file

**Status:** accepted, 15 December 2026 (ticket AT-006); amended 20 December 2026, tickets AT-052 and AT-053: a backlog can be
a GitHub repository's issues, and the extension may change which backlog the file names (point 8); and 25 December 2026, ticket
AT-056: a backlog can be in one of the file's wikis.

**Context.** Setting up a workspace and fetching live data both need to know what a project is made of. That
description will be passed between people, so it has to be safe to open when someone else wrote it.

**Decision.**

1. **One JSON file, ending `.ai-project.json`**, with a version number. An unknown field or version is refused, so a
   mistake is never passed over in silence.
2. **It says what, never how.** No command, hook, environment variable or secret has a field. Signing in is each
   person's own.
3. **Two hosts over `https://`**: Azure DevOps in the cloud and GitHub, and only the organisation the file names. SSH and
   Azure DevOps Server wait until someone needs them.
4. **The rules are written once** and serve both VS Code and the extension. No schema library was added: the extension
   reads the few keywords it uses, and the host tests compare it with VS Code's own checker.
5. **Every file has a confidentiality label** from the start, because a field made compulsory later would break files.
   `restricted` turns off what gives the project to Claude.
6. **Nothing is included before something uses it.** Role profiles and AI settings wait for their tickets.
7. **Real project files stay out of the public repository**, which ignores them. Only made-up ones are committed.
8. **The extension writes one field, after a yes.** Choosing a backlog changes `backlog` and, for an Azure DevOps project
   the file lacks, adds one provider. It never removes a provider, checks the result before writing, and edits the file
   in VS Code, so the rest stays as the person wrote it.

**Consequences.**
- A good file is well formed and safe to plan from. It does not show that a repository exists or that a person may
  read it.
- A field added later must be optional, or come with a new version number.
- An older extension refuses a file that uses a newer field. A newer version number also gets the advice to update.
  `backlog.repository` came under version 1, so a 0.15 build refuses a whole file whose backlog is on GitHub. So did `backlog.wiki`: 0.17.0 as released refuses it.

## ADR 0003: Live data is read-only, dated and fetched as the person

**Status:** accepted, 15 December 2026 (tickets AT-022, AT-009 and AT-010); points 1, 3,
4 and 7 extended (AT-011, AT-025 and AT-026) and point 5 amended (AT-007), 16 December 2026; point 4 extended (AT-053),
20 December 2026; point 8 added (AT-056), 25 December 2026.

**Context.** The Overview showed only wikis on disk. A project's repositories and backlog are live, belong to an
organisation, and can be out of date, refused or unreachable. Showing them wrongly is worse than not showing them.

**Decision.**

1. **One shape for every source.** A provider gives plain facts or one of six named failures. The card adds where the
   figures came from and when they were read. One card can read from more than one
   place.
2. **Old is shown as old; lost access shows nothing.** After a failed refresh the last reading stays, marked out of date.
   When the person signs out, loses access, or changes project or account, what was read is dropped at once.
3. **The person's own sign-in, held by VS Code.** The extension asks VS Code's Microsoft or GitHub sign-in for access at each
   call. It never asks for a token to be pasted, never stores or logs one, and needs no other tool. Nothing is contacted
   until the person presses **Connect** for that Azure DevOps organisation or for GitHub, or **Sign In** while making a project,
   but the public skills library, read with no sign-in ([ADR 0007](#adr-0007-skills-are-switched-per-person-and-claude-writes-them-on-request)). One sign-in serves every card that
   reads from it.
4. **Read-only by construction.** Each reader can call one host and follows no redirect. Azure DevOps' only `POST`s are
   the two it uses to ask for lists. GitHub's are questions whose text is fixed in the code: only a repository's name, a
   number and a branch are filled in, and a test refuses anything that could change something.
5. **Git through VS Code.** Repositories come from the built-in Git extension's public API. The extension runs no Git,
   fetches nothing and changes nothing by itself. It asks that extension to clone what a person has ticked
   ([ADR 0005](#adr-0005-the-project-file-sets-up-the-folder-and-claude)).
6. **The webview gets text.** No address, folder, token or HTML reaches it. Items are asked for by number, and only one in
   the list can be opened.
7. **A part that fails is named, and the rest shown.** A repository or pipeline that cannot be read is listed with the reason.
   A figure never quietly leaves something out.
8. **A wiki's backlog is read from disk, and nobody types a status.** It needs no sign-in, and only the pages named Backlog are read,
   never through a link inside the wiki. Where a story stands is worked out from the facts on its line, in one written form
   ([Wiki Backlog](Wiki-Backlog)). A backlog in another form is turned into this one, rather than the reader learning each. If a
   client needs to see it on a board, it is published one way: with two copies to change, neither can be trusted.

**Consequences.**

- The access asked for is the usual Azure DevOps access, wider than reading. `assumption`: a narrower one would need an
  app registration of our own or a scope not yet tried.
- GitHub's is wider still: `repo`, which can read and change every repository the person can. GitHub's sign-in has no read-only
  choice for private ones. What keeps it to reading is point 4, and the card says so before the person connects. `assumption`:
  an app of our own could ask for reading alone, which each organisation would then have to install.
- An organisation, on either, may have to approve VS Code's sign-in, and the extension cannot do that for it.
- Each reading asks again: nothing is kept on disk, so the Overview cannot show a backlog offline after a restart.

## ADR 0004: Claude Code writes team reports, and the person sends the request

**Status:** accepted, 15 December 2026 (tickets AT-023 and AT-024).

**Context.** A team wants to see who built what and how well. That takes reading the work itself, which a model can do and a
count cannot. It also means rating named people on partial evidence, and giving repositories' content to a model.

**Decision.**

1. **Use the Claude Code the person already has**, through its documented link, `vscode://anthropic.claude-code/open`. No API
   key, package or model call of our own. The link fills in the prompt box and cannot send it, so a person reads every request.
2. **Instructions in a file.** The whole brief is a Markdown file beside the report, so the person can read what was asked, and
   Claude Code can be sent back to it.
3. **Two outputs.** A page for people, opened in the browser and never inside VS Code, and data in a fixed form. The Studio
   shows only the data, checked like any untrusted file and drawn as text.
4. **Rate the work, with evidence.** Ratings without evidence are left out, not guessed. No rating comes from a count.
5. **Private by default.** Reports stay in a folder Git ignores. The Overview shows no names. A `restricted` project is never
   offered to Claude Code.
6. **Unchecked until a person says otherwise**, and not for pay, hiring or performance decisions. Every screen says so.

**Consequences.**

- The model can still be wrong or unfair, and the form cannot catch that. The evidence is there so that a person can check.
- The safeguards are advice and defaults, not enforcement: anyone with the files can use them otherwise.
- The same pattern (a brief, a link, a checked file) can serve other reports later.

## ADR 0005: The project file sets up the folder and Claude

**Status:** accepted, 16 December 2026 (tickets AT-007, AT-027 and AT-028).

**Context.** The product is built around Claude Code, which is only as useful as what it can find. Setting it up by hand takes a
folder of clones, a connection, rules and a map of where things are, and every person on a project would have to do it. The
project file already says all of that.

**Decision.**

1. **One folder holds the project**, with each clone inside it, so that the person and Claude look in the same place.
2. **Claude's files are made from the project file**, so the two cannot disagree. The map is ours and is replaced. Every other file is
   the person's: it is only added to, and only after they have seen the change. A file that cannot be added to safely is left alone.
3. **Claude may change Azure DevOps, and must ask each time.** The rule is in Claude Code's own settings, where it holds in every mode.
   What to ask about is whatever the connector marks as able to change something.
4. **Microsoft's connector, run on the person's computer, at a fixed version.** A new version is taken by us, after the list in point 3
   has been compared again.
5. **No token, for Azure DevOps or GitHub.** GitHub's connector needs one pasted in, so Claude reads GitHub from the clones for now.
6. **Text from the project file cannot instruct Claude.** Names go into the map as plain code, so that none can bring in another file.
7. **Cloning adds and never alters.** VS Code's Git does it, into a temporary folder first. No reset, stash, pull or overwrite.
8. **Nothing for `restricted` projects.**

**Consequences.**

- The connector needs Node.js and is downloaded when it first runs.
- The person can edit the ask rules, and Claude Code's own settings decide what they mean. They are a guard against mistakes, not a wall.
- Someone who clones a project's folders elsewhere has to clone them again for this.

## ADR 0006: Wiki pages are edited in VS Code's own Markdown editor

**Status:** accepted, 16 December 2026 (ticket AT-030); amended 20 December 2026 (ticket AT-055).

**Context.** People want to edit a wiki page as it looks, not as Markdown. A wiki is kept in Git, so an editor that rewrites the
whole file would bury each change. VS Code now has such an editor, under the MIT licence, which Microsoft still calls
experimental.

**Decision.**

1. **Use VS Code's editor and bundle none.** It changes only the text typed over, and Microsoft maintains it.
2. **Reading stays in the Markdown preview**, where our plugin puts Azure DevOps links, images and contents right. **Edit** and
   **Done** swap one tab between the two, and **Done** saves.
3. **Source text where there is no such editor.** The lowest VS Code version stays as it is.
4. **Saving is all it does.** Committing and publishing stay with the person.
5. **More only when people ask.** A bundled editor would draw Azure DevOps pages better, and cost a package, size and upkeep.
6. **Claude's instructions and memories are edited the same way.** The Claude page opens each in VS Code's own editor. Deleting
   one asks first and goes to the Trash, unless VS Code's own `files.enableTrash` is off; a memory's line in `MEMORY.md` goes
   with it. The extension writes nothing else there.

**Consequences.**

- Our plugin does not load in that editor, so some Azure DevOps markup shows there as written.
- It can change under us with any VS Code release. The host tests open a page in it.
- `assumption`: it stays in VS Code. If it goes, **Edit** falls back to the source text.

## ADR 0007: Skills are switched per person, and Claude writes them on request

**Status:** accepted, 19 December 2026 (tickets AT-032 to AT-042); amended 20 December 2026, tickets AT-045 and AT-046: the skills
library is a GitHub repository, and the team folder is parked; amended 20 December 2026, ticket AT-047: the library is public,
so it is read with no sign-in; amended 20 December 2026, tickets AT-049 and AT-050: a switch for a whole category, and AI
Transformation's own skills move into the library; amended 25 December 2026, ticket AT-060: a project is told of newer versions
of the skills it has.

**Context.** People want to see a project's Claude Code skills in one place, turn some off without deleting them, and have Claude
improve them or write new ones. A project's folder is shared by everyone on it, but which skills one person wants is theirs. A
skills library offers dozens more, and every skill that is on costs Claude Code room at the start of each session.

**Decision.**

1. **One switch on every skill, written with Claude Code's own setting**, `skillOverrides`, in the project folder's
   `.claude/settings.local.json`: the file its `/skills` menu writes. Nothing of ours to keep in step, and the person can undo
   it in Claude Code.
2. **Per person, per project.** The shared `.claude/settings.json` is not written: one person's switch never changes a teammate's.
3. **Never delete to switch off.** A skill switched off stays where it is.
4. **Improving and writing go through the person**, as in [ADR 0004](#adr-0004-claude-code-writes-team-reports-and-the-person-sends-the-request):
   a request filled in, that Claude Code cannot send by itself, asking Claude to ask before it changes anything.
5. **Switching on an offered skill copies it into the project**, as Set Up Claude copies, and replaces nothing. The person is
   asked once for each project. Offered skills start off. **A whole category has one switch too**: on copies in what the
   project lacks after a yes each time, naming them; off switches each one off. Skills installed directly are never switched
   by a category. **AI Transformation's own skills are in the library**, in a category of that name shown first; the extension
   ships none.
6. **A copy keeps a note of where it came from**, with a fingerprint and no path. An unchanged copy can be brought up to date
   after a yes; a changed one is never written over, and is compared through Claude Code instead. **A project that has copies
   is looked at when it opens**, asking only about those, and the person is told once of each newer version. One yes updates them
   all. The extension does not search the project for pages that name a changed command: Claude Code does, asked by the
   person, as it follows the project's rules on what may be opened.
7. **The skills library is a GitHub repository**: the `skills` folder of `Causality-Tools/Agentic-Skills-Library` on
   `main`. It is public, so it is read with no sign-in, from GitHub's API and where GitHub serves files; through the
   person's own GitHub sign-in, read only, only when GitHub will not answer without one. It is offered, never copied whole:
   switching a skill on fetches its text files at the commit that was read. The copy's note names the repository, the
   commit and Git's name for the skill's folder, which tells when the library has a newer one.
   **No team level**: everything is the workspace's own. The team folder, whose briefing and skills Set Up Claude copied
   into each project, is parked: in the code, switched off, and a setting that names one is ignored.
8. **Not Claude Code plugins.** `skillOverrides` does not reach a skill inside a plugin, which is on or off as a whole.
9. **Off for `restricted` projects.**

**Consequences.**

- What the setting can do is Claude Code's to change. The table shows its other values as they are, rather than guessing.
- A skill switched off for everybody has to be switched off in `.claude/settings.json` by hand, and reviewed like any change.
- A copied skill is in the shared folder, so a teammate has it on until they switch it off: adding is the team's, switching
  is the person's.
- The library is read with no sign-in as soon as the Studio shows a project, or a project that has copies opens (a setting
  stops the second): GitHub answers 60 questions an hour from a
  computer that way, and a read takes two. A new skill appears once it is on `main`. A file in a skill that is not text, such
  as a picture, is not copied.

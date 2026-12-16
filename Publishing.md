How a version reaches people: the public Visual Studio Marketplace, which VS Code's Extensions view shows, or a `.vsix` file
handed over (ticket AT-029). Either way it is the same file.

| | |
|---|---|
| Publisher | `causality-tools` |
| Extension | `ai-transformation`, so its ID is `causality-tools.ai-transformation` |
| Shown as | AI Transformation, marked as a preview |

## Make the file

1. Raise `version` in `package.json` and `package-lock.json`. A version number can be used once only, even if it is deleted later.
2. Run `npm ci`, then `npm run package`. It type-checks, tests and builds, then packs `ai-transformation-<version>.vsix` with Microsoft's
   own tool, `@vscode/vsce`.
3. Read the list of files it prints. `.vscodeignore` names what goes in, and everything else stays out.
4. Install that file in a spare profile and try it.

## The first time

1. Open the Marketplace in a browser, choose **Publish extensions** and sign in with the Microsoft account that will own the extension, and
   create the publisher `causality-tools`. **Its ID can never be changed.** Add a second owner, so that it does not depend on one person.
2. Choose **New extension**, then **Visual Studio Code**, and give it the `.vsix` file.
3. Microsoft scans it. When the page says it is verified, find **AI Transformation** in VS Code's Extensions view and install it.

## Each later version

On the publisher page, choose **Update** beside the extension and give it the new file. VS Code then updates everyone who installed it from
the Marketplace.

No token is made or kept. `assumption`: publishing from GitHub Actions without a token, which Microsoft now offers, can replace the upload
when versions come often.

## Handing over the file instead

**Extensions: Install from VSIX…** in the Command Palette installs it. `assumption`: it then updates by itself once the Marketplace has a
newer version. Until that is seen, send each new version.

## Coming from 0.9.0 or earlier

Those were `causality-tools.wiki-viewer`. VS Code takes the new ID for another extension, so nothing updates by itself. With both installed,
the new one steps aside, says so and offers **Remove It and Reload**, which reloads the window. What Undo Setup would put back is remembered by the old copy alone, so
anyone who wants it runs **Undo Setup** first.

## Before making it public

- Nothing private goes in: the privacy scan passes on the repository, and the example project is made up.
- A name that has been published and then removed cannot be used again.
- The Marketplace page is the repository's README.

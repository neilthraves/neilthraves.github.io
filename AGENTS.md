# Repository Guidelines

## Project Structure & Module Organization

This is a minimal static website in a GitHub Pages repository. `index.html` is the root page and currently contains only a document type declaration and page title. `CNAME` holds the custom domain configuration. There are no source subdirectories, asset directories, automated tests, or build configuration yet.

Keep simple page changes in `index.html`. If the site grows, place shared styles, scripts, and images in clearly named directories such as `assets/css/`, `assets/js/`, and `assets/images/`. Avoid adding a framework or build pipeline unless the change requires one.

## Build, Test, and Development Commands

No dependency installation or build step is required. Serve the repository directly:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` to inspect the site; stop the server with Ctrl+C. Python is a convenient local server, not a project dependency.

Before submitting changes, run:

```sh
git diff --check
git diff -- index.html CNAME AGENTS.md
```

These commands check whitespace errors and let you review the relevant edits.

## Coding Style & Naming Conventions

No formatter or linter is configured. For expanded HTML, use two-space indentation, lowercase element and attribute names, and semantic elements. Keep markup readable rather than compressing an entire page onto one line. Use descriptive, lowercase, hyphen-separated filenames, such as `about-me.html`. Follow these conventions for new files; avoid unrelated formatting changes.

## Testing Guidelines

There is no test framework or coverage requirement. Verify changes in a browser using the local server. Check the page title, visible content, links, and any added assets. For layout changes, inspect both narrow and wide viewport sizes and check the browser console for errors. Document the checks performed in the pull request.

## Commit & Pull Request Guidelines

Existing history uses short, plain commit subjects such as `Update blues.html` and `Delete resolutions.html`; no formal commit convention is established. Use a concise, imperative subject describing the actual change.

Pull requests should explain the purpose, summarize affected pages, and include verification steps. Link an issue when applicable and include screenshots for visible changes.

## Domain Configuration

Preserve `CNAME` unless the task explicitly changes the site's custom domain. Never commit credentials or local environment files.

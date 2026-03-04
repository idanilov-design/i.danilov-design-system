# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only** design system specification repository. It contains no application code, no package manager, no build system, and no automated tests.

### Repository structure

- `README.md` — project description
- `foundation/values.md` — primitive token definitions (raw numeric values)
- `foundation/alias/spacing.md` — spacing alias tokens referencing primitives
- `LICENSE` — MIT

### Linting

Markdown files can be linted with `markdownlint` (installed globally):

```
markdownlint '**/*.md' --ignore node_modules
```

Pre-existing style warnings (line-length, blank lines around headings) are expected.

### Previewing docs

Use `grip` (installed globally via pip) to render GitHub-flavored Markdown locally:

```
grip 0.0.0.0:6419
```

Then open `http://localhost:6419/` in a browser. Sub-paths map to file paths (e.g. `/foundation/values.md`).

### Notes

- There are no build steps, no tests to run, and no services to start beyond the optional grip preview server.
- `grip` uses the GitHub API for rendering; without a `GITHUB_TOKEN` it is rate-limited to 60 requests/hour, which is sufficient for local previewing.

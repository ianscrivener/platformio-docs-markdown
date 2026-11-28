# CI

Workflow: `.github/workflows/build-markdown.yml`.

- It checks out `platformio/platformio-docs` (default branch).
- It builds Markdown with Sphinx and `sphinx-markdown-builder`.
- It copies the result to the repository root and commits it.
- `.upstream-sha` holds the upstream commit of the last build.

Triggers: hourly schedule, manual run, and `repository_dispatch` of type `upstream-docs-changed`.
GitHub Actions cannot watch another repository, so the hourly check finds upstream changes.

Each build also makes a GitHub release. The release has a zip of the Markdown docs. The tag is `docs-YYYYMMDD-<upstream sha>`.

# platformio-docs-markdown

The latest PlatformIO docs in Markdown.

The repository root holds the Markdown files. A GitHub Action builds them from the upstream docs, [platformio/platformio-docs](https://github.com/platformio/platformio-docs). Do not edit the root files by hand. The next build overwrites your changes.

## How it works

PlatformIO docs use Sphinx and reStructuredText. Sphinx does not make Markdown by default, so the build adds the [sphinx-markdown-builder](https://pypi.org/project/sphinx-markdown-builder/) plugin.

The workflow `.github/workflows/build-markdown.yml` does these steps:

1. Check out this repository and the upstream docs.
2. Compare the upstream commit with `.upstream-sha`. On a scheduled run, stop if they are the same.
3. Install `platformio`, Sphinx and the plugins.
4. Run `sphinx-build -b markdown`. The build replaces the HTML-only extensions in `conf.py` with `sphinx_markdown_builder`.
5. Copy the output to the repository root and delete files that no longer exist upstream.
6. Write the upstream commit to `.upstream-sha`. Commit and push if anything changed.
7. Zip the output and publish it as a GitHub release (tag `docs-YYYYMMDD-<upstream sha>`).

## Triggers

| Trigger | Use |
| --- | --- |
| Hourly schedule | Finds upstream changes. A GitHub Action cannot watch another repository. |
| `workflow_dispatch` | Manual run from the Actions tab. A manual run always builds. Set `force` to replace the zip of an existing release. |
| `repository_dispatch` (`upstream-docs-changed`) | Immediate build, for example from an upstream webhook. |

## Build locally

```bash
git clone --depth 1 https://github.com/platformio/platformio-docs.git
cd platformio-docs
python3 -m venv .venv && . .venv/bin/activate
pip install platformio sphinx sphinx_rtd_theme sphinx-notfound-page \
  sphinx-copybutton sphinxcontrib-googleanalytics sphinx-markdown-builder
sphinx-build -b markdown -D extensions=redirects,sphinx_markdown_builder . ../out
```

The output is about 1,800 `.md` files. A normal build gives a few warnings.

## Files that the build keeps

The build never deletes these paths:

- `.git/`, `.github/`, `.gitignore`
- `_platformio-docs-markdown/` (project files: this README, `CI-README.md`, `LICENSE`)
- `.upstream-sha`

## Known issues

- The upstream page `core/history` has no title. Sphinx leaves it out of the index.
- The `release_notes_6` label is undefined upstream. Two links in `core/migration` do not resolve.

## License

See [LICENSE](LICENSE). The PlatformIO docs belong to their authors. See the upstream repository for their license.

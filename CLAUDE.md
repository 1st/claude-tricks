# Project rules

- **All changes go through pull requests.** Never commit or push directly to `main`. Create a branch, push it, and open a PR so the author can review the rendered result before merging.
- Never merge PRs unless the author explicitly asks; the author reviews first.
- Each how-to is one page in `guides/`; `README.md` is the index linking to all of them. Screenshots live in `images/`.
- The GitHub Pages site is built from the `main` branch; `README.md` is its home page (see `_config.yml`).
- Issue forms live in `.github/ISSUE_TEMPLATE/` (`problem-report.yml`, `idea.yml`, `config.yml`). When adding a guide, also add it to the dropdown in `problem-report.yml`. Always quote each option: an unquoted `: ` turns it into a YAML key/value pair and the form shows `{...}`.
- The website uses the Cayman theme with custom colors in `assets/css/style.scss`; change colors there, not the theme. The banner always shows the site title, with a GitHub icon in its top-right corner (`_layouts/default.html`, based on Cayman's layout); each page's `#` heading is its title in the body and in the browser tab.
- Every guide follows the same layout: `# Claude Code: …` title, one-line summary, `[← All tricks](../README.md)`, `## The problem`, `## The solution`, then the shared footer (feedback link and author line).
- Image names start with the product (`claude-cli-…`, `macos-…`) and describe what is shown.

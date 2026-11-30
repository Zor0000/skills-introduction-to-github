# Contributing to skills-introduction-to-github

Thanks for taking the time to contribute! 🎉

The following is a set of guidelines for contributing to this repository. These are
guidelines, not rules — use your best judgment and feel free to propose changes to
this document in a pull request.

## Table of contents

- [Code of Conduct](#code-of-conduct)
- [Reporting a bug](#reporting-a-bug)
- [Suggesting an enhancement](#suggesting-an-enhancement)
- [Your first contribution](#your-first-contribution)
- [Submitting a pull request](#submitting-a-pull-request)
- [Style guidelines](#style-guidelines)

## Code of Conduct

This project follows the
[Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md).
By participating, you are expected to uphold this code. Please report unacceptable
behavior by opening an issue.

## Reporting a bug

Before opening a new issue:

1. Search the [existing issues](https://github.com/Zor0000/skills-introduction-to-github/issues)
   to avoid duplicates.
2. If none exists, open a new issue using the **Bug report** template and fill in
   every section. Screenshots and steps to reproduce help a lot.

## Suggesting an enhancement

Use the **Feature request** template and clearly describe:

- The problem your suggestion solves.
- What you would like to happen.
- Any alternatives you considered.

## Your first contribution

Good first contributions for this repository include:

- Fixing typos or broken links in `README.md` or `PROFILE.md`.
- Improving documentation clarity.
- Improving the community health files (this one, templates, and workflows).

Tip: if you are new to open source, read
[How to Contribute to Open Source](https://opensource.guide/how-to-contribute/).

## Submitting a pull request

1. **Fork** the repository and clone your fork:

   ```bash
   git clone https://github.com/<your-username>/skills-introduction-to-github.git
   cd skills-introduction-to-github
   ```

2. **Create a branch** for your change:

   ```bash
   git checkout -b feature/short-description
   ```

   Branch naming conventions:

   | Type        | Prefix        | Example                          |
   |-------------|---------------|----------------------------------|
   | New feature | `feature/`    | `feature/add-contributing-guide` |
   | Bug fix     | `fix/`        | `fix/broken-link`                |
   | Docs only   | `docs/`       | `docs/typo-readme`               |

3. **Make your changes** and test them (for Markdown, check the rendered preview).

4. **Commit** with a clear message:

   ```bash
   git add .
   git commit -m "Add: short description of the change"
   ```

   Use the imperative mood in the subject line (e.g. "Add", "Fix", "Update").

5. **Push** to your fork:

   ```bash
   git push origin feature/short-description
   ```

6. **Open a pull request** against `Zor0000/skills-introduction-to-github:main`.
   Fill in the PR template, link any related issues, and describe *why* the change
   is needed.

### After you submit

- Respond to review feedback. To update the PR, commit to the same branch and push
  again — the pull request updates automatically.
- Keep the pull request focused: one change per PR. Unrelated changes should go into
  a separate PR.

## Style guidelines

### Markdown

- Use one heading per level and do not skip levels (e.g. `##` followed by `####`).
- Keep lines reasonably short and use blank lines between sections.
- Write descriptive alt text for images and links.
- Prefer relative links for files inside this repository.

### Commits

- Keep commits small and logically grouped.
- Write a concise subject line describing what the change does.
